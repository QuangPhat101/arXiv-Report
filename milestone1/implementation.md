# Kiến trúc Triển khai Scraper (Milestone 1)

## Thiết kế mô-đun hệ thống

Mã nguồn thu thập dữ liệu trong `arXiv-Project/src/` được phân tách rõ trách nhiệm giữa khám phá metadata, tải mã nguồn, giải nén an toàn, thu thập trích dẫn và đo lường tài nguyên:

- `src/crawler.py`: Điều phối toàn bộ quy trình thu thập, hỗ trợ cả hai chế độ chạy tuần tự (`run_sequential_pipeline`) để làm baseline đối chứng và đường ống song song 3 giai đoạn *Producer-Consumer* (`run_parallel_pipeline`) với hàng đợi giới hạn kích thước và checkpoint 2 cấp.
- `src/discovery.py`: Giao tiếp với arXiv Atom API qua `arxiv` (`>= 4.0.0`) theo lô (`discover_papers_batch`) để thu thập metadata và phát hiện đủ danh sách phiên bản `v1..vN`.
- `src/downloader.py`: Tải gói mã nguồn từ `https://export.arxiv.org/src/{versioned_id}` theo luồng chunk, ghi tệp tạm `.part` và hỗ trợ nối tiếp từ byte dở (`Range: bytes={offset}-`, HTTP 206).
- `src/extractor.py`: Kiểm tra magic bytes của tệp tải về, chặn lỗ hổng path traversal (Zip Slip) và chỉ giải nén `.tex`, `.bib` vào thư mục phiên bản; phân loại chính xác các bài `PDF_ONLY` (`%PDF-`, `%!PS`, hoặc tarball không chứa LaTeX) bằng thư mục rỗng hợp lệ.
- `src/references.py`: Truy vấn Semantic Scholar Graph API (`references.title,authors,year,publicationDate,venue,externalIds`), phân biệt rõ HTTP 200, HTTP 404 (bài chưa index $\rightarrow$ lưu `[]` hợp lệ) và HTTP 429/5xx (retry với exponential backoff + random jitter), đồng thời giữ nguyên toàn bộ tham chiếu thô vào `references.json` trước khi lọc `ref_arxiv_id` ở bước đóng gói Parquet.
- `src/utils.py`: Cung cấp `RateLimiter` đồng bộ đa luồng bằng đồng hồ đơn điệu (`time.monotonic()`) và decorator `retry_with_backoff`.
- `src/profiler.py`: Theo dõi bộ nhớ RSS của tiến trình qua `psutil`, thời gian từng pha (`discovery`, `download`, `extract`, `s2_references`) và xuất telemetry JSON phục vụ notebook benchmark.
- `tests/test_parallel_crawler.py`, `tests/test_downloader.py`, `tests/test_extractor.py`, `tests/test_utils.py`: Bộ kiểm thử đơn vị bảo đảm tính đúng đắn của đồng bộ đa luồng, giải nén an toàn và xử lý lỗi biên.
