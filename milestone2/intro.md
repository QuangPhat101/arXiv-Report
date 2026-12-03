# Chương 2: Milestone 2 — Phân tích Cú pháp Phân cấp & Chuẩn hóa

## Mục tiêu Milestone 2

Nếu Milestone 1 tập trung thu thập **147.97 GB** mã nguồn thô từ arXiv và chọn lọc xuống **10.93 GB** tệp `.tex`/`.bib` cho **20,000 bài báo** (**32,910 phiên bản**), thì Milestone 2 giải quyết bài toán biến đổi kho mã nguồn LaTeX phi cấu trúc thành dữ liệu bán cấu trúc sạch, chuẩn hóa và không dư thừa qua các phiên bản:

1. **Tái lập đường biên dịch (Compilation-Path Gathering):** Tự động tìm tệp gốc `\documentclass` và đi theo đúng cây `\input`/`\include` để loại bỏ các tệp nháp hoặc tệp phụ mồ côi không góp mặt trong bản PDF cuối.
2. **Xây dựng cây phân cấp tài liệu (`elements`, `hierarchy`):** Tổ chức nội dung từ gốc `document` qua các cấp `chapter`/`section`/`subsection`/`subsubsection`, môi trường danh sách `itemize`/`item` đến nút lá (`sentence`, `equation`, `figure`/`table`).
3. **Chuẩn hóa & Khử trùng lặp 2 tầng xuyên phiên bản:** Làm sạch lệnh định dạng thừa, đồng nhất cú pháp toán học, chuyển đổi `\bibitem` / `.bbl` / `.bib` thành bảng `bibtex` chuẩn hóa, hợp nhất các khóa trùng tên hoặc đổi tên giữa `v1..vN`, đồng thời hợp nhất nội dung các nút văn bản giống hệt nhau xuyên phiên bản vào một kho `elements` dùng chung.

Toàn bộ kết quả sau Milestone 2 được đóng gói thành các bảng Parquet phẳng (`elements`, `hierarchy`, `bibtex`) sẵn sàng làm đầu vào trực tiếp cho bài toán đối sánh trích dẫn ở Milestone 3.
