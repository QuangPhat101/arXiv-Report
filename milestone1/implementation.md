# Cài đặt hệ thống

## Tổ chức mã nguồn theo module

Bộ thu thập dữ liệu Milestone 1 chia thành tám module Python trong `arXiv-Project/src/`. Mỗi tệp đảm nhận một ranh giới rõ ràng (truyền tải mạng, giải nén gói nén, điều tiết tốc độ, checkpoint, đo đạc hiệu năng) để các bài kiểm thử đơn vị dễ dàng giả lập lớp HTTP mà không phụ thuộc kết nối ngoài.

| Module | Số dòng | Điểm vào chính | Trách nhiệm |
| :--- | ---: | :--- | :--- |
| `src/crawler.py` | 1,265 | `run_sequential_pipeline`, `run_parallel_pipeline`, `crawl_single_paper`, `parse_arguments` | Xử lý tham số CLI, sinh dải ID, checkpoint hai tầng, điều phối luồng tuần tự và pipeline song song 3 giai đoạn. |
| `src/discovery.py` | 248 | `discover_papers_batch`, `discover_paper`, `parse_version_count`, `generate_version_list` | Truy vấn arXiv Atom API qua `arxiv.py >= 4.0.0`, xác định số phiên bản (`v1..vN`) và ghi nguyên tử `metadata.json`. |
| `src/downloader.py` | 155 | `download_source`, `get_source_url` | Tải luồng gói nguồn từ `export.arxiv.org/src/{versioned_id}` theo khối 64 KiB, ghi đệm ra `.part` và nối tải bằng HTTP 206 Range. |
| `src/extractor.py` | 139 | `extract_tex_bib`, `_extract_tar`, `is_latex_source_file`, `ExtractionResult` | Kiểm tra magic bytes và thành phần tarball, chặn vượt thư mục (Zip Slip), lọc lấy `.tex`/`.bib`, phân loại `PDF_ONLY`. |
| `src/references.py` | 290 | `get_references`, `fetch_s2_paper_data`, `parse_references`, `save_references` | Gọi Semantic Scholar Graph API, đồng bộ khoảng nghỉ HTTP 429 giữa các luồng với backoff kèm jitter và giữ nguyên mã arXiv dạng cũ. |
| `src/utils.py` | 213 | `RateLimiter`, `retry_with_backoff`, `setup_logger` | Điều tiết tốc độ an toàn đa luồng theo đồng hồ đơn điệu (`arxiv_rate_limiter`, `s2_rate_limiter`), decorator thử lại lỗi mạng và ghi log có cấu trúc. |
| `src/profiler.py` | 281 | `CrawlerProfiler` (`start`, `stop`, `time_phase`, `record_paper`, `export_json`) | Lấy mẫu RAM RSS toàn cây tiến trình và mức dùng CPU mỗi 1.0 giây qua `psutil`, cộng dồn thời gian từng pha và xuất telemetry JSON. |
| `src/aggregate.py` | 317 | `collect_paper_dirs`, `aggregate_dataset`, `export_tables` | Gộp thư mục dữ liệu của bốn thành viên không trùng lặp, dựng bảng `papers` và `references` kèm thống kê tổng hợp. |

## Kiến trúc pipeline và luồng thực thi

Cùng một dòng lệnh CLI hỗ trợ hai chế độ chạy: chế độ tuần tự một luồng (`--baseline`) làm mốc đối chứng và pipeline Producer-Consumer 3 giai đoạn (`--parallel` hoặc `--n-workers > 1`) dùng khi chạy thu thập thật.

```mermaid
flowchart TB
    subgraph S1["Giai đoạn 1: Discovery Producer (1 luồng)"]
        D1["Lọc các ID chưa có metadata.json hợp lệ"]
        D2["Truy vấn lô arXiv API (batch_size=100, chunk=50)"]
        D3["Đẩy PaperDownloadJob(arxiv_id, metadata)"]
        D1 --> D2 --> D3
    end

    Q1[("download_queue\nHàng đợi hữu hạn (maxsize=20)")]

    subgraph S2["Giai đoạn 2: Nhóm luồng tải nguồn (N luồng)"]
        W1["Mỗi luồng giữ riêng một requests.Session"]
        W2["Chờ lượt qua arxiv_rate_limiter.wait() dùng chung"]
        W3["Tải luồng export.arxiv.org/src/{vN} (.part + Range 206)"]
        W4["Đẩy PaperProcessJob(archives, timings)"]
        W1 --> W2 --> W3 --> W4
    end

    Q2[("extract_s2_queue\nHàng đợi hữu hạn (maxsize=10)")]

    subgraph S3["Giai đoạn 3: Giải nén & Semantic Scholar (M luồng)"]
        E1["extract_tex_bib() xuất ra v1/..vN/ và ghi .complete"]
        E2["Xóa ngay tệp nén tạm sau giải nén"]
        E3["Gọi get_references() lấy trích dẫn S2"]
        E4["Không lỗi thì ghi nối vào checkpoint.txt"]
        E1 --> E2 --> E3 --> E4
    end

    D3 --> Q1 --> W1
    W4 --> Q2 --> E1
```

### Cách vận hành từng giai đoạn

1. Giai đoạn 1 (Discovery, 1 luồng): khi bật `--resume` (mặc định), luồng này quét đĩa trước để bỏ qua các bài đã có `metadata.json` hợp lệ. Những ID còn thiếu được gom theo lô (`--batch-size`, mặc định 100 trong `crawler.py`, chia tiếp thành từng khúc 50 ID trong `discover_papers_batch` với `arxiv.Client(page_size=100, delay_seconds=3.5, num_retries=3)`). Hỏi theo lô kéo thời gian tra cứu metadata cho 5,000 bài từ hơn 4 giờ xuống chỉ còn khoảng 6 phút. Lấy xong metadata bài nào, producer đẩy ngay một `PaperDownloadJob` vào `download_queue` (`maxsize=20`), đến cuối danh sách mới thả tín hiệu `None` cho từng luồng tải dừng sạch.
2. Giai đoạn 2 (Nhóm tải nguồn, mặc định 3 luồng khi bật `--parallel`, chỉnh qua `--n-workers` hoặc `--download-workers`): mỗi luồng dùng riêng một `requests.Session` để tái sử dụng kết nối TCP. Trước mỗi yêu cầu mới, luồng đi qua `arxiv_rate_limiter.wait()` để giữ đúng giãn cách khởi tạo dù nhiều socket đang tải song song các gói nén lớn. Gói tải về lưu tạm dưới thư mục con `arxiv_src_*` trong thư mục đầu ra với `timeout=60.0` và `allow_resume=True`. Gom xong các phiên bản còn thiếu của một bài (hoặc gặp lỗi dừng bài đó), luồng đẩy `PaperProcessJob` sang `extract_s2_queue` (`maxsize=10`).
3. Giai đoạn 3 (Nhóm giải nén và Semantic Scholar, mặc định `min(download_workers, 4)`, chỉnh qua `--s2-workers`): các luồng bóc `.tex` và `.bib` vào `v1/`, `v2/`, ... rồi xóa lập tức gói nén tạm trong khối `finally` để ổ đĩa không phình to. Mỗi phiên bản xong nhận một tệp đánh dấu `.complete` ghi nguyên tử theo khuôn `status|raw_bytes:<n>|extracted_bytes:<m>` (hoặc `PDF_ONLY|raw_bytes:0|extracted_bytes:0` nếu gặp HTTP 404). Sau bước giải nén, luồng gọi `get_references` với `max_retries=10` và `use_jitter=True`. Chỉ khi bài không phát sinh lỗi (`success and not error`), ID mới được ghi nối vào `checkpoint.txt` dưới khóa `state_lock`; song song đó, telemetry đồng bộ qua `profiler_lock` và log màn hình đi qua `print_lock`.

Hai hàng đợi có trần kích thước (`20` và `10`) tạo cơ chế hãm ngược (backpressure) tự nhiên. Hễ Semantic Scholar bị bóp tốc độ khiến Giai đoạn 3 chậm lại, `extract_s2_queue` đầy lên và tự kìm nhóm luồng tải nguồn lại, không để tệp tarball tạm chất đống trên đĩa hay làm tăng RAM.

### Checkpoint hai tầng và cơ chế chạy tiếp an toàn

Máy ảo đám mây miễn phí như Google Colab thường ngắt phiên sau 12 giờ, nên bộ thu thập cần tiếp nối đúng chỗ dừng mà không tải trùng những gì đã xong. Trạng thái hoàn thành được theo dõi ở hai lớp:

1. Lớp phiên bản (`vN/.complete`): `mark_version_completed` ghi trạng thái ra tệp `.complete.tmp` rồi đổi tên nguyên tử qua `os.replace`. Ở lượt chạy tiếp theo, `is_version_completed` coi phiên bản đã xong nếu có `.complete` (cả `SUCCESS` lẫn `PDF_ONLY`) hoặc đã tồn tại tệp `.tex`/`.bib`. Nhờ vậy, bài báo bị đứt ở `v4` trên 6 phiên bản sẽ bỏ qua ngay `v1` đến `v3`.
2. Lớp bài báo (`checkpoint.txt`): ở chế độ tuần tự, `crawl_single_paper` gọi `is_paper_complete(paper_dir)` trước khi ghi vào `checkpoint.txt`, kiểm tra đủ ba điều kiện: `metadata.json` là dictionary hợp lệ có mảng `versions` khác rỗng, `references.json` là danh sách JSON hợp lệ, và mọi phiên bản trong `versions` đều qua `is_version_completed`. Ở chế độ song song, Giai đoạn 3 chỉ ghi `checkpoint.txt` khi bài kết thúc không lỗi; lúc khởi động lại, cả `run_sequential_pipeline` lẫn `run_parallel_pipeline` đều đối chiếu `pending_ids` với cả `checkpoint.txt` lẫn `is_paper_complete`, tự động bắt lại các thư mục bị ngắt dở từ lần trước.

## Chi tiết kỹ thuật từng module

### Dò phiên bản và lưu metadata (`discovery.py`)

arXiv Atom API trả về mã của phiên bản mới nhất (chẳng hạn `2505.10666v4`) cho mỗi ID trong `id_list`. Hàm `parse_version_count` trích số phiên bản ở cuối chuỗi bằng biểu thức `r"v(\d+)$"` (mặc định `1` nếu không có hậu tố), sau đó `generate_version_list` bung ra danh sách `["2505.10666v1", ..., "2505.10666v4"]`. Bản ghi metadata của từng bài được ghi ra `metadata.json.tmp` rồi đổi tên nguyên tử qua `os.replace` trong `save_metadata`.

Nếu một khúc truy vấn dính HTTP 429 hoặc thông báo `Rate exceeded`, `discover_papers_batch` tự thử lại tối đa 4 lần với độ trễ khởi đầu 15.0 giây và nhân đôi sau mỗi lượt (nhân 1.5 với nhóm lỗi máy chủ 5xx), đồng thời chèn thêm 25.0 giây nghỉ trước khúc tiếp theo nếu API vẫn đang bóp tốc độ.

### Tải luồng và nối tải HTTP Range (`downloader.py`)

Mọi lượt tải đều gọi về `https://export.arxiv.org/src/{versioned_id}` với User-Agent định danh rõ ràng (`ArxivCrawler/1.0 (HCMUS Data Science Project; mailto:contact@hcmus.edu.vn)`). Cả lệnh HTTP `GET` lẫn vòng lặp ghi đĩa `resp.iter_content(chunk_size=65536)` đều nằm trọn trong hàm `_fetch_and_stream()` bọc bởi `@retry_with_backoff(max_retries=5, initial_delay=3.0, backoff_factor=2.0)`. Đặt decorator bao ngoài cả vòng đọc luồng giúp bắt gọn các lỗi đứt giữa chừng (`ChunkedEncodingError`, `IncompleteRead`, `Connection broken`) để tự động thử lại.

Gói tải về được ghi đệm ra `{dest}.part`. Khi `allow_resume=True` (chế độ song song) và kết nối gãy ngang lúc đang kéo tarball nặng, tệp `.part` vẫn nằm nguyên trên đĩa. Sang lượt thử kế tiếp, `download_source` đo kích thước hiện có (`existing_bytes`) rồi gửi kèm header `Range: bytes={existing_bytes}-`. Nếu máy chủ trả HTTP 206 Partial Content, tệp mở theo chế độ ghi nối `"ab"`; nếu trả HTTP 200, chương trình ghi lại từ đầu ở chế độ `"wb"`. Tải trọn gói xong, `tmp_dest.replace(dest)` đổi tên nguyên tử. Ở chế độ `--baseline` (`allow_resume=False`), tệp `.part` dở dang bị xóa để tải lại từ byte 0.

```mermaid
sequenceDiagram
    participant W as Luồng tải nguồn
    participant RL as arxiv_rate_limiter (3.5s)
    participant AX as export.arxiv.org/src
    participant FS as Đĩa cục bộ (.part)

    W->>RL: wait()
    RL-->>W: cấp lượt tải
    W->>AX: GET /src/2506.06072v1
    AX-->>W: HTTP 200 (truyền khối 64 KiB)
    W->>FS: ghi khối vào 2506.06072v1.archive.part
    AX--xW: IncompleteRead tại 22.4 MB
    Note over W,FS: allow_resume=True giữ lại 22.4 MB đã tải
    W->>W: nghỉ backoff (3.0s)
    W->>RL: wait()
    RL-->>W: cấp lượt tải
    W->>AX: GET /src/2506.06072v1 (Range: bytes=23488102-)
    AX-->>W: HTTP 206 Partial Content
    W->>FS: ghi nối phần còn lại (chế độ "ab")
    W->>FS: đổi tên nguyên tử (.part thành .archive)
```

### Giải nén chọn lọc và bảo vệ ổ đĩa (`extractor.py`)

Đầu ra từ `/src/` của arXiv có thể là tarball, tệp gzip đơn hoặc PDF trần. Hàm `extract_tex_bib` phân loại từng tệp theo đúng bốn nhánh ưu tiên:

1. Không có gói nguồn (`archive_path is None` sau HTTP 404): tạo thư mục phiên bản rỗng và trả về `ExtractionResult.PDF_ONLY`.
2. Gói tarball nhiều tệp (`tarfile.is_tarfile(archive)`): nhánh này kiểm tra trước gzip đơn vì `.tar.gz` cũng mở đầu bằng magic bytes của gzip. `_extract_tar` duyệt từng mục bằng `tarfile.open(archive, "r:*")`, chỉ nhận tệp thường (`member.isfile()`) có đuôi chữ thường thuộc `LATEX_EXTENSIONS = {".tex", ".bib"}`. Mọi symlink, hardlink và device node bị bỏ qua. Trước khi ghi, kiểm tra `(target / member.name).resolve().is_relative_to(root)` ngăn đường dẫn thoát khỏi thư mục đích (lỗ hổng Zip Slip). Cây thư mục con bên trong tarball được giữ nguyên để các lệnh `\input{sections/intro}` không bị gãy ở Milestone 2. Nếu mở hết tarball mà không có tệp `.tex`/`.bib` nào (chẳng hạn chỉ chứa PDF và ảnh), hàm trả `ExtractionResult.PDF_ONLY`.
3. Tệp gzip đơn (`magic.startswith(b"\x1f\x8b")`): bung nén qua `gzip.open`. Nội dung mở đầu bằng `%PDF-` hoặc `%!PS` được xếp vào `PDF_ONLY`; ngược lại, toàn bộ mảng byte gốc được ghi thẳng ra `main.tex` mà không decode/encode lại, giữ trọn bảng mã và lệnh LaTeX ban đầu.
4. PDF hoặc PostScript trần (`b"%PDF-"` hoặc `b"%!PS"`): trả ngay `PDF_ONLY`. Các trường hợp tệp hỏng hoặc định dạng lạ đều trả `ExtractionResult.FAILED` để giữ bài lại cho lượt thử sau.

### Điều tiết tốc độ và đồng bộ khoảng nghỉ Semantic Scholar (`utils.py`, `references.py`)

Cả arXiv lẫn Semantic Scholar đều giới hạn tần suất khá chặt, nên toàn bộ các luồng phối hợp qua những bộ đồng bộ dùng chung.

Trong `src/utils.py`, lớp `RateLimiter` khóa `last_request_time` bằng `threading.Lock` và đo khoảng cách bằng `time.monotonic()` để không bị lệch nếu giờ hệ thống thay đổi. Khi gọi `wait()`, luồng chỉ ngủ đúng phần thiếu `min_interval - elapsed` rồi cập nhật mốc thời gian trước lúc nhả khóa. Hai đối tượng cấp module giữ nhịp toàn hệ thống: `arxiv_rate_limiter` đặt `min_interval = 3.5` giây (nới thêm 0.5 giây so với ngưỡng 3 giây của arXiv) dùng chung cho cả `discovery.py` và `downloader.py`; `s2_rate_limiter` khởi tạo ở `3.0` giây, sau đó `run_parallel_pipeline` hạ xuống `1.0` giây khi có `--s2-api-key` hoặc `2.5` giây nếu không dùng khóa API.

Semantic Scholar Graph API (`fields = references.title,references.authors,references.year,references.publicationDate,references.venue,references.externalIds`) rất nhạy với các yêu cầu dồn cục. Do đó, `fetch_s2_paper_data` duy trì một mốc `_s2_cooldown_until` dùng chung toàn tiến trình dưới `_s2_lock`. Hễ một luồng gặp HTTP 429, nó đọc header `Retry-After` rồi tính thời gian nghỉ:

- Chế độ song song (`use_jitter=True`, `max_retries=10`): `base_cooldown` lấy `2.0` giây khi có API key (`8.0` giây khi không khóa), tăng dần theo `min(30.0, base_cooldown * (1.3 ** (attempt - 1)) + random.uniform(-0.5, 0.5))` với mức tối thiểu `1.0` giây.
- Chế độ baseline (`use_jitter=False`, `max_retries=5`): giữ mức nghỉ dự phòng cố định `3.0` giây khi có API key hoặc `30.0` giây khi không khóa.
- Mốc chung cập nhật theo `max(_s2_cooldown_until, now + cooldown)` để các luồng khác vừa đi vào hàm cũng tự dừng chờ, tránh dội thêm yêu cầu vào endpoint đang bị siết.

Về xử lý bài không có tham chiếu, nguyên tắc rất rạch ròi: `fetch_s2_paper_data` chỉ trả `None` (ghi thành `[]` trong `references.json`) khi gặp đúng HTTP 404, nghĩa là bài mới nộp chưa được Semantic Scholar lập chỉ mục. Hết lượt thử do 429, 5xx hay timeout sẽ ném `RuntimeError` để `crawler.py` không đánh dấu bài hoàn thành và không bao giờ ghi đè mảng rỗng lên dữ liệu thật.

### Ghi nhận telemetry lúc chạy (`profiler.py`)

Khi truyền `--profile` hoặc `--stats-file`, `CrawlerProfiler` khởi chạy một luồng nền (`_monitor_loop`) lấy mẫu mỗi `1.0` giây, cộng tổng RAM RSS của tiến trình chính cùng toàn bộ tiến trình con (`psutil.Process.memory_info().rss`) và phần trăm CPU. Context manager `profiler.time_phase(name)` cộng dồn thời gian theo năm pha (`discovery`, `download`, `extract`, `s2_references`, `rate_limit_sleep`), còn `record_paper` lưu hồ sơ chi tiết của từng bài (`arxiv_id`, `duration_s`, `raw_bytes`, `extracted_bytes`, `status`, `ram_mb`, `phases_s`, `error`) dưới `_records_lock`. Lúc kết thúc phiên, `export_json` xuất thông số phần cứng máy đo, tổng hợp kết quả, chuỗi thời gian RAM/CPU đã giảm mẫu (khoảng 200 đến 300 điểm), tổng thời gian các pha, phân nhóm lỗi và đủ danh sách `paper_records`.

## Thư viện và công cụ nền tảng

| Thư viện | Mục đích sử dụng |
| :--- | :--- |
| `arxiv (>= 4.0.0)` | Truy vấn arXiv Atom API theo giao diện mới `arxiv.Client().results(search)` thay cho các hàm 2.x đã bỏ. |
| `requests` | Truyền tải HTTP với `requests.Session` riêng từng luồng, tải luồng `stream=True`, header `Range` và xác thực `x-api-key`. |
| `tarfile`, `gzip` | Thư viện chuẩn giúp nhận diện gói lưu trữ và bung nén nguyên từng byte cho `.tar.gz`, `.tar` và `.gz` đơn tệp. |
| `threading`, `queue` | Vận hành mô hình Producer-Consumer, tạo hàng đợi giới hạn sức chứa để hãm ngược và bảo vệ các tài nguyên dùng chung. |
| `psutil` | Đo định kỳ RAM RSS và CPU của toàn cây tiến trình trong quá trình chạy benchmark. |
| `pandas`, `pyarrow` | Gom bảng dữ liệu và xuất Parquet trong `src/aggregate.py` cùng các notebook thống kê. |
| `unittest` / `pytest` | Chạy bộ kiểm thử ngoại tuyến trong `arXiv-Project/tests/` với phản hồi HTTP giả lập. |

## Dòng lệnh thực thi và các cờ benchmark

CLI nhận cả hai kiểu khai báo khoảng ID: truyền tách `--month YYMM --start N --end M` hoặc viết liền mã arXiv đầy đủ `--start 2506.06001 --end 2506.06100`:

```bash
# Chạy thu thập song song thực tế (ví dụ dải tháng 5 năm 2025)
python -m src.crawler \
  --month 2505 --start 10666 --end 15665 \
  --output ./data --parallel --download-workers 3 --s2-workers 3 \
  --s2-api-key "$S2_API_KEY" --profile --stats-file stats_2505.json

# Chạy benchmark tuần tự đối chứng (cửa sổ 100 bài báo)
python -m src.crawler \
  --start 2506.06001 --end 2506.06100 \
  --output-dir data/benchmark_baseline --no-resume --baseline \
  --stats-file data/baseline_colab_stats.json
```

Ý nghĩa các cờ chính trong `parse_arguments`:

- `--parallel`: chạy `run_parallel_pipeline` với mặc định `n_workers = 3` luồng tải nguồn và `min(download_workers, 4)` luồng giải nén/S2.
- `--baseline`: ép chạy `run_sequential_pipeline` trên 1 luồng, timeout tải 30.0 giây, tắt nối tải HTTP Range (`allow_resume=False`), giới hạn 5 lượt retry S2 không jitter và nghỉ cố định 3.0 giây giữa hai bài.
- `--n-workers`, `--download-workers`, `--s2-workers`: chỉnh riêng số luồng từng tầng cho thử nghiệm A/B (như cấu hình `N=5` luồng tải và `4` luồng S2 trong notebook hiệu năng).
- `--end-month`, `--start-month-max`, `--end-month-start`: bật chế độ sinh dải ID giao hai tháng mà không sinh mã ảo.
- `--no-resume`: chạy sạch từ đầu trên khoảng chỉ định để phép đo benchmark công bằng.
- `--profile`, `--stats-file` (`--profile-output`): bật `CrawlerProfiler` và xuất telemetry JSON khi chạy xong.

### Kiểm thử đơn vị

Bốn tệp kiểm thử trong `arXiv-Project/tests/` chạy hoàn toàn ngoại tuyến nhờ giả lập lớp HTTP và thư mục tạm:

- `tests/test_utils.py`: kiểm tra `RateLimiter` cho qua ngay lượt đầu và giữ đúng khoảng ngủ đơn điệu, `retry_with_backoff` lọc đúng mã lỗi được phép thử lại, và `setup_logger` ghi log ra tệp.
- `tests/test_downloader.py`: kiểm tra `get_source_url`, tải luồng HTTP 200 ra đĩa, trả `None` khi gặp 404, hồi phục sau 429 và ném `RuntimeError` khi cạn lượt thử 503.
- `tests/test_extractor.py`: kiểm tra lọc tarball nhiều tệp (chỉ giữ `.tex`/`.bib` và giữ nguyên thư mục con), bung gzip đơn ra `main.tex`, xếp loại `PDF_ONLY` cho `%PDF-` trần, PDF nén gzip và tarball không có LaTeX, trả `FAILED` với tệp hỏng, đồng thời chặn Zip Slip (`../`, đường dẫn tuyệt đối) và symlink.
- `tests/test_parallel_crawler.py`: kiểm tra đọc tham số CLI dạng ID đầy đủ và `--parallel`, đo giãn cách `RateLimiter` khi nhiều luồng gọi đồng thời, chạy trọn pipeline 3 giai đoạn kèm profiler và `checkpoint.txt`, cũng như xác nhận lỗi của một bài không kéo sập các bài khác.

## Các ca biên gặp thực tế và cách xử lý

Trong 20,000 bài báo (32,910 phiên bản), dữ liệu thô từ arXiv và Semantic Scholar phát sinh đủ dạng bất thường. Bảng sau ghép từng tình huống với đoạn xử lý tương ứng trong mã nguồn và tần suất đo được (các số liệu chi tiết lấy từ tập kiểm tra 5,000 bài dải `2503` hoặc nhật ký chiến dịch 20,000 bài đều được ghi rõ phạm vi).

| Tình huống gặp phải | Cách xử lý trong mã nguồn | Tần suất thực tế |
| :--- | :--- | :--- |
| Bài chỉ có PDF (HTTP 404 tại `/src/` hoặc gói nén không có `.tex`/`.bib`) | `download_source` trả `None` khi gặp 404; `extract_tex_bib` trả `PDF_ONLY` với `%PDF-`/`%!PS` trần hoặc tarball thiếu `.tex`/`.bib`. Thư mục phiên bản rỗng được đánh dấu bằng `.complete`. | 2,215 phiên bản (6.7% trên 32,910); 1,517 bài toàn PDF trên 20,000 bài (cộng 182 bài hỗn hợp) |
| Gói gzip đơn (một tệp `.tex` lẻ, không đóng gói tar) | Nhận diện bằng magic bytes gzip (`\x1f\x8b`) sau khi `tarfile.is_tarfile` trả `False`; ghi thẳng byte giải nén vào `main.tex`. | 816 phiên bản trong tập kiểm định 5,000 bài dải `2503` (9.9% số phiên bản) |
| Zip Slip (`../`), symlink hoặc device node trong tarball | `_extract_tar` bỏ qua mọi mục không phải tệp thường (`not member.isfile()`) và kiểm tra `dest.resolve().is_relative_to(root)`. | 0 tệp thoát thư mục được ghi ra đĩa trên 32,910 phiên bản |
| Bài chỉnh sửa nhiều lần (`v1` đến `vN`) | `parse_version_count` lấy hậu tố mới nhất từ Atom metadata; từng phiên bản lưu tách vào `v1/`, `v2/`, ... | 8,597 bài đa phiên bản (43.0% trên 20,000); nhiều nhất 26 phiên bản (`2503.05136`) |
| Bài chưa có trên Semantic Scholar (HTTP 404) | `fetch_s2_paper_data` chỉ trả `None` với đúng HTTP 404; ghi `[]` vào `references.json` để bài hoàn tất hợp lệ. | 1,121 bài (5.6% trên 20,000) có 0 tham chiếu |
| Danh mục tham khảo trên 1,000 mục | Semantic Scholar chặn mức trả về tối đa 1,000 tham chiếu cho một truy vấn bài đơn; dữ liệu lưu nguyên theo phản hồi API. | 2 bài (`2503.05749` và `2504.01669`) chạm đúng trần 1,000 tham chiếu |
| Mã arXiv cũ trước 2007 (ví dụ `hep-th/9901001`) | `parse_references` giữ nguyên chuỗi `externalIds.ArXiv`, không ép kiểm tra theo định dạng số mới. | Lưu nguyên vẹn trong `references.json` và bảng `references` |
| Semantic Scholar trả HTTP 429 | Đồng bộ `_s2_cooldown_until` toàn tiến trình kèm exponential backoff có jitter (`max_retries=10` khi chạy song song); tuyệt đối không ghi `[]` nếu hết lượt thử. | 22,238 lượt 429 trong chiến dịch 4 VM 20k bài đều retry an toàn; 0 bài lỗi ở lần đo song song 100 bài |
| Rớt kết nối giữa lúc tải (`IncompleteRead`, `ChunkedEncodingError`) | Toàn bộ vòng lặp đọc luồng nằm trong `@retry_with_backoff`; chế độ song song giữ `.part` và gửi `Range: bytes={offset}-` để nối tải HTTP 206. | 466 lượt nối tải HTTP 206 Partial Content trong chiến dịch 4 VM 20k bài; 0 lỗi tải trong benchmark 100 bài |
| Khoảng trống mã số lúc chuyển tháng | `generate_cross_month_ids` yêu cầu truyền `--start-month-max` rồi mới nhảy sang `end_month_start=1`. | Áp dụng cho dải `2503.21914` đến `2504.02522` (đủ 5,000 bài hợp lệ) |
| Đứt phiên Google Colab hoặc dừng giữa chừng | Checkpoint hai tầng kiểm tra đồng thời `checkpoint.txt` và `is_paper_complete` (kèm `.complete` từng phiên bản). | Chạy tiếp trọn vẹn các phiên kéo dài mà không tải lại phần đã xong |

### Hiệu quả nén đĩa từ giải nén chọn lọc

Tính riêng 30,695 phiên bản có LaTeX trên kho 20,000 bài, tổng dung lượng gói nén thô tải về lên tới 141.40 GB (trung bình 4.61 MB mỗi phiên bản). Chỉ lọc giữ lại `.tex` và `.bib` rút gọn dung lượng xuống còn 10.89 GB (trung bình 0.355 MB mỗi phiên bản), tiết kiệm 92.3%. Mã nguồn LaTeX được chép nguyên từng byte, giữ nguyên dòng `\includegraphics` và môi trường `figure` để Milestone 2 vẫn dựng đủ vị trí hình vẽ và chú thích mà không phải gánh hàng trăm gigabyte tệp ảnh nhị phân.
