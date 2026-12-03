# Milestone 1: Thu thập dữ liệu

## Bài toán và động lực chọn mã nguồn LaTeX

Milestone 1 giải quyết bài toán đầu vào cho toàn bộ đồ án môn Nhập môn Khoa học Dữ liệu (HCMUS): thu thập sạch, đủ và có khả năng chạy tiếp cho 20,000 bài báo arXiv thuộc bốn tháng đầu năm 2025.

Toàn đồ án gồm ba chặng liên kết chặt với nhau:

1. Milestone 1 (Thu thập dữ liệu): lấy metadata nộp bài, tải mã nguồn LaTeX của từng phiên bản hiện có và gom danh sách tài liệu tham khảo từ Semantic Scholar cho đủ 20,000 bài báo.
2. Milestone 2 (Phân tích cú pháp và chuẩn hóa): tách từng phiên bản LaTeX thành cây tài liệu phân cấp, chuẩn hóa câu văn cùng công thức toán, trích xuất và khử trùng lặp BibTeX, sau đó đóng gói thành các bảng Parquet phân mảnh.
3. Milestone 3 (Đối sánh tài liệu tham khảo): dựng tập ghép cặp giữa bảng `bibtex` và `references`, huấn luyện mô hình xếp hạng theo thước đo MRR@5 và xuất bảng kết quả dự đoán.

Đi thẳng vào gói mã nguồn LaTeX thay vì đọc PDF giúp giữ nguyên cấu trúc mà tác giả đã viết: thứ bậc đề mục, ranh giới công thức toán, danh sách gạch đầu dòng, môi trường hình vẽ và khóa trích dẫn đều hiện diện rõ ràng trong tệp văn bản thuần, giúp bộ tách cấu trúc ở Milestone 2 hoạt động chính xác hơn hẳn so với trích chữ từ PDF.

## Các tác vụ thu thập và đầu ra bàn giao

Với mỗi mã bài báo arXiv cơ sở trong danh sách phân công, bộ thu thập thực hiện bốn việc:

1. Truy vấn metadata nộp bài (tiêu đề, tác giả, ngày nộp đầu tiên, các mốc chỉnh sửa, nơi công bố nếu có) và xác định trọn bộ phiên bản từ `v1` tới bản mới nhất `vN`.
2. Tải gói nguồn từng phiên bản từ `https://export.arxiv.org/src/{versioned_id}`, giải nén an toàn rồi chỉ giữ lại tệp `.tex` và `.bib`. Ảnh nhị phân (`.png`, `.jpg`, `.pdf`, `.eps`), tệp style và tệp biên dịch trung gian bị bỏ qua ngay lúc giải nén, trong khi các dòng `\includegraphics` và khối `figure` bên trong tệp `.tex` vẫn còn nguyên vẹn.
3. Gọi Semantic Scholar Graph API tại `https://api.semanticscholar.org/graph/v1/paper/arXiv:{arxiv_id}` để lấy danh sách tham chiếu kèm tiêu đề, tác giả, năm/ngày xuất bản, nơi đăng, mã Semantic Scholar và mã arXiv ngoài nếu bài được trích có mặt trên arXiv.
4. Tổng hợp và khử trùng lặp thư mục thu thập được thành hai bảng chuẩn (`papers` và `references`) sẵn sàng nối sang Milestone 2.

Sản phẩm hoàn thiện của Milestone 1 bao gồm:

- Bộ thu thập Python chia module kèm kiểm thử đơn vị trong `arXiv-Project/src/` và `arXiv-Project/tests/`.
- Báo cáo kỹ thuật dạng Jupyter Book trên GitHub Pages với toàn bộ bảng số liệu và đồ thị chạy lại tự động khi biên dịch.
- Thư mục dữ liệu làm việc cùng hai bảng `papers` và `references` phủ đủ 20,000 bài báo.

## So sánh và lựa chọn nguồn truy xuất

arXiv và hệ sinh thái xung quanh cung cấp nhiều giao diện khác nhau. Nhóm đối chiếu từng kênh theo đúng nhu cầu tra cứu trên các dải ID cố định trước khi chốt kiến trúc:

| Nguồn / Giao diện | Hình thức truy cập | Quyết định | Lý do thực tế |
| :--- | :--- | :--- | :--- |
| arXiv Atom API (`arxiv.py >= 4.0.0`) | HTTP XML theo danh sách `id_list` | Chọn cho metadata và dò phiên bản | Cho phép hỏi thẳng từng lô 50 đến 100 mã bài báo, biết ngay hậu tố phiên bản mới nhất (`vN`) trong vài phút mà không cần tải toàn kho. |
| OAI-PMH (`oaipmh.arxiv.org/oai`) | Thu hoạch XML hàng loạt | Loại | Thiết kế để quét theo ngày trên toàn arXiv; resumption token hết hạn theo ngày và không hỗ trợ lọc trực tiếp theo khoảng ID. |
| Kaggle arXiv snapshot | Tệp JSON Lines tĩnh | Loại | Dữ liệu tĩnh dễ trễ nhịp so với các bản cập nhật tháng 3 đến tháng 6 năm 2025 và không chứa mã nguồn LaTeX. |
| `export.arxiv.org/src/{versioned_id}` | Tải trực tiếp gói nguồn HTTP | Chọn để tải LaTeX | Hỗ trợ tải đích danh từng phiên bản (`v1`, `v2`, ...) qua mirror xuất dữ liệu chính thức, tránh cơ chế chặn bot trên tên miền `arxiv.org`. |
| Amazon S3 / GCS bulk tarballs | Gói `.tar` gộp theo tháng | Loại | Kho S3 tính phí cho người tải (requester-pays) và ép tải hàng chục gigabyte chứa hàng nghìn bài nằm ngoài danh sách giao. |
| Semantic Scholar Graph API | REST JSON | Chọn cho dữ liệu trích dẫn | Trả thẳng danh sách tài liệu tham khảo có cấu trúc kèm `externalIds.ArXiv` (giữ được cả mã cũ trước 2007 như `hep-th/9901001`) mà không phải tự phân tích PDF. |

## Phân chia dải ID giữa các thành viên

Mỗi thành viên nhận một dải 5,000 bài báo liên tiếp, ghép lại thành 20,000 bài trải dài từ tháng 3 đến tháng 6 năm 2025.

| Họ và tên | MSSV | Module chính | Giai đoạn | ID bắt đầu | ID kết thúc | Số bài | Kiểu dải |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Nguyễn Đức Anh Khôi | 24120076 | `utils.py`, `downloader.py`, `performance.ipynb` | 2025-06 | `2506.05788` | `2506.10787` | 5,000 | Trong tháng |
| Nguyễn Quang Phát | 24120117 | `crawler.py`, `implementation.md`, kiến trúc | 2025-05 | `2505.10666` | `2505.15665` | 5,000 | Trong tháng |
| Đoàn Ngọc Bảo | 24120168 | `discovery.py`, `references.py`, `aggregate.py` | 2025-03 đến 2025-04 | `2503.21914` | `2504.02522` | 5,000 | Giao hai tháng |
| Trần Nguyễn Quốc Khánh | 24120192 | `extractor.py`, `statistics.ipynb`, CI/CD | 2025-03 | `2503.01914` | `2503.06913` | 5,000 | Trong tháng |

Riêng dải giao hai tháng (`2503.21914` đến `2504.02522`) cần xử lý biên cẩn thận. Mã số thứ tự của arXiv trong tháng 3 năm 2025 chỉ dừng ở `2503.24391`, thấp hơn rất xa ngưỡng 5 chữ số `99999`. Nếu sinh dải số đơn thuần từ `2503.21914` tới `2503.99999`, bộ thu thập sẽ tạo ra hơn 75,000 mã ảo và mất nhiều giờ nhận HTTP 404. Vì thế, hàm `generate_cross_month_ids` trong `src/crawler.py` bắt buộc truyền `--start-month-max` để ngắt đúng ở bài cuối cùng của tháng 3 trước khi nối sang `2504.00001` đến `2504.02522`.

## Cách tổ chức thư mục dữ liệu cục bộ

Trên đĩa làm việc, mỗi bài báo nằm gọn trong một thư mục mang tên mã arXiv cơ sở, đi kèm tệp `checkpoint.txt` ghi danh sách các bài đã hoàn tất ở cấp chiến dịch:

```text
data/
├── checkpoint.txt              # Mỗi dòng là một base arxiv_id đã hoàn tất (ghi nối nguyên tử)
├── 2505.10666/
│   ├── metadata.json           # Metadata bài báo và danh sách phiên bản ["2505.10666v1", ...]
│   ├── references.json         # Toàn bộ danh sách tham chiếu Semantic Scholar (giữ đủ 100% cục bộ)
│   ├── v1/
│   │   ├── .complete           # Tệp đánh dấu "SUCCESS|raw_bytes:<n>|extracted_bytes:<m>" hoặc "PDF_ONLY|raw_bytes:0|extracted_bytes:0"
│   │   ├── main.tex            # Tệp mã nguồn LaTeX nguyên bản (giữ nguyên cây thư mục con)
│   │   └── references.bib
│   └── v2/
│       ├── .complete
│       └── main.tex
└── ...
```

Cách lưu này giữ lại hai ưu điểm thực tế. Trước hết, `references.json` lưu trọn bộ danh sách tham chiếu mà Semantic Scholar trả về, kể cả bài tạp chí hay sách ngoài arXiv; bước lọc giữ các dòng có `ref_arxiv_id` chỉ thực hiện khi xuất bảng trong `src/aggregate.py` và `src/export_hf_tables.py`. Tiếp đó, những phiên bản chỉ có PDF vẫn được tạo thư mục rỗng kèm tệp đánh dấu `.complete` ghi `PDF_ONLY`, giúp lần chạy lại không tốn công tải lại mà cũng không bị nhầm với lỗi rớt mạng.

## Lược đồ hai bảng đầu ra

Milestone 1 chốt lược đồ cho hai bảng chuẩn nằm trong bộ dữ liệu phát hành trên Hugging Face.

### Bảng `papers`

Lưu metadata và lịch sử nộp, chỉnh sửa cho toàn bộ 20,000 bài báo:

| Cột | Kiểu Arrow / Logic | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `arxiv_id` | `string` | Không null, Khóa chính | Mã định danh cơ sở bỏ hậu tố phiên bản (ví dụ `2505.10666`) |
| `title` | `string` | Văn bản | Tiêu đề bài báo đã gộp ký tự xuống dòng thành khoảng trắng đơn |
| `authors` | `list<string>` | Mảng | Danh sách tên tác giả đúng thứ tự từ arXiv Atom feed |
| `submission_date` | `string` | Chuỗi ISO 8601 | Thời điểm nộp bản `v1` (`paper.published.isoformat()`) |
| `revised_dates` | `list<string>` | Mảng | Danh sách mốc chỉnh sửa (`paper.updated.isoformat()` khi khác ngày nộp đầu) |
| `venue` | `string` | Cho phép null | Tên tạp chí hoặc hội nghị (`journal_ref`) nếu tác giả khai báo |

### Bảng `references`

Lưu các cặp trích dẫn mà tài liệu được trích mang mã arXiv hợp lệ (`ref_arxiv_id` khác null). Sau khi khử trùng lặp theo cặp `(arxiv_id, ref_arxiv_id)`, bảng thu được 411,724 liên kết trích dẫn duy nhất trên toàn tập 20,000 bài.

| Cột | Kiểu Arrow / Logic | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `arxiv_id` | `string` | Không null, Khóa ngoại | Mã arXiv cơ sở của bài đi trích dẫn |
| `ref_arxiv_id` | `string` | Không null | Mã arXiv của bài được trích (dạng mới `YYMM.NNNNN` hoặc dạng cũ `archive/YYMMNNN`) |
| `ref_title` | `string` | Văn bản | Tiêu đề bài được trích lấy từ Semantic Scholar |
| `ref_authors` | `list<string>` | Mảng | Danh sách tên tác giả của bài được trích |
| `ref_submission_date` | `string` | Văn bản, cho phép null | Ngày xuất bản (`publicationDate`) hoặc chuỗi năm 4 chữ số dự phòng |
| `ref_s2_id` | `string` | Văn bản, cho phép null | Mã băm `paperId` của Semantic Scholar |

## Nội dung các phần tiếp theo

1. [Cài đặt hệ thống](implementation.md): kiến trúc 8 module, pipeline Producer-Consumer 3 giai đoạn, cơ chế điều tiết tốc độ, nối tải HTTP Range, an toàn giải nén và cách xử lý các ca biên.
2. [Thống kê tập dữ liệu](statistics.ipynb): phân tích toàn bộ 20,000 bài báo theo tỷ lệ trích xuất, phân bố phiên bản, tác giả, dung lượng trước và sau khi lọc ảnh, độ đồng đều giữa bốn phân vùng và mức độ phủ trích dẫn.
3. [Đánh giá hiệu năng](performance.ipynb): đối chứng A/B giữa chế độ tuần tự và song song trên Google Colab CPU, phân bố độ trễ từng bài, mức tiêu thụ RAM và ổ đĩa, đối chiếu cùng chiến dịch thu thập phân tán 20,000 bài.
