# Chương 1: Milestone 1 — Thu thập Dữ liệu (Data Crawling)

## Thành viên thực hiện

- **Nguyễn Đức Anh Khôi** (`2506.05788` – `2506.10787`)
- **Nguyễn Quang Phát** (`2505.10666` – `2505.15665`)
- **Đoàn Ngọc Bảo** (`2503.21914` – `2504.02522`)
- **Trần Nguyễn Quốc Khánh** (`2503.01914` – `2503.06913`)

## Tổng quan đồ án

Đồ án thuộc môn **Nhập môn Khoa học Dữ liệu** tại Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM (HCMUS), xây dựng đường ống xử lý dữ liệu bài báo khoa học khép kín qua 3 giai đoạn:

1. **Milestone 1 (Thu thập dữ liệu):** Thu thập metadata bài báo, toàn bộ lịch sử phiên bản mã nguồn LaTeX (`v1..vN`) và metadata tài liệu tham khảo từ Semantic Scholar cho **20,000 bài báo arXiv**.
2. **Milestone 2 (Phân tích cú pháp và chuẩn hóa):** Chuyển đổi mã nguồn LaTeX đa tệp thành cây phân cấp phần tử (`elements`, `hierarchy`), chuẩn hóa công thức toán học và khử trùng lặp xuyên phiên bản cùng thư mục BibTeX (`bibtex`).
3. **Milestone 3 (Đối sánh trích dẫn):** Chuẩn hóa nhãn, trích xuất đặc trưng và huấn luyện mô hình học máy đối sánh các mục BibTeX với ID arXiv mục tiêu, đánh giá bằng `MRR@5` (trình bày chi tiết tại `README.md` của kho mã nguồn `arXiv-Project` và Poster cuối kỳ).

## Mục tiêu và sản phẩm đầu ra Milestone 1

Với mỗi `arxiv_id` trong 20,000 bài báo được giao, hệ thống thực hiện 4 bước:

- Truy vấn arXiv API để thu thập metadata (`title`, `authors`, `submission_date`, `revised_dates`, `venue`) và toàn bộ danh sách phiên bản hợp lệ từ `v1` đến phiên bản mới nhất.
- Tải gói mã nguồn `.tar.gz` / `.gz` cho từng phiên bản từ `export.arxiv.org`, hỗ trợ nối tiếp tải dở (`HTTP Range 206`).
- Giải nén chọn lọc chỉ giữ lại các tệp `.tex` và `.bib`, chống lỗ hổng Zip Slip và loại bỏ tệp ảnh/PDF/binary để tiết kiệm hơn **92%** dung lượng đĩa.
- Truy vấn Semantic Scholar Academic Graph API để lấy danh sách tham chiếu cho mỗi bài báo và ghi nhận minh bạch các trường hợp biên (`PDF_ONLY`, `HTTP 404` chưa index).
