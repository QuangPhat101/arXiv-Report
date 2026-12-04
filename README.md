# Báo cáo đồ án Khoa học Dữ liệu arXiv

Tài liệu Jupyter Book cho đồ án môn Nhập môn Khoa học Dữ liệu tại Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM (HCMUS), trình bày toàn bộ phần thu thập dữ liệu (Milestone 1) và tách cấu trúc, chuẩn hóa dữ liệu (Milestone 2).

## Biên dịch và xem thử cục bộ

```bash
pip install "jupyter-book>=2" ipykernel pandas numpy matplotlib plotly psutil tabulate
jupyter-book build --html --execute
```

Kết quả HTML tĩnh được xuất vào thư mục `_build/html`. Muốn mở máy chủ xem trực tiếp tại `http://localhost:3000`, chạy thêm:

```bash
jupyter-book start
```

## Xuất bản tự động

Mỗi lần đẩy commit lên nhánh `main`, GitHub Actions (`.github/workflows/deploy.yml`) sẽ chạy lại toàn bộ notebook dựa trên các tệp tổng hợp trong `milestone1/data/` và `milestone2/data/`, sau đó tự động cập nhật trang GitHub Pages từ `_build/html`.
