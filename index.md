# Đồ án Khoa học Dữ liệu arXiv

## Bối cảnh và phạm vi

Trong đồ án môn Nhập môn Khoa học Dữ liệu tại Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM (HCMUS), nhóm xây dựng hệ thống xử lý dữ liệu học thuật trọn vòng cho 20,000 bài báo nộp trên arXiv từ tháng 3 đến tháng 6 năm 2025. Thay vì trích xuất văn bản từ PDF vốn dễ vỡ bố cục, hệ thống làm việc trực tiếp trên mã nguồn LaTeX gốc: thu thập đầy đủ mọi phiên bản nộp bài, tách cây cấu trúc tài liệu, chuẩn hóa danh mục tài liệu tham khảo và đóng gói thành các bảng Parquet phục vụ bài toán đối sánh trích dẫn ở giai đoạn cuối.

Dữ liệu đi qua ba chặng nối tiếp nhau:

```mermaid
flowchart LR
    A["arXiv API & export.arxiv.org/src"] --> B["Milestone 1: Thu thập dữ liệu"]
    S["Semantic Scholar Graph API"] --> B
    B --> C["Mã nguồn LaTeX (.tex/.bib) + metadata JSON"]
    C --> D["Milestone 2: Tách cấu trúc & chuẩn hóa BibTeX"]
    D --> E["5 bảng Parquet phân mảnh (250 bài/shard)"]
    E --> F["Milestone 3: Đối sánh tài liệu tham khảo"]
```

1. Milestone 1 (Thu thập dữ liệu): xây dựng bộ thu thập đa luồng xử lý 20,000 bài báo (32,910 phiên bản), lọc bỏ ảnh nhị phân ngay lúc giải nén để giữ nguyên mã nguồn LaTeX, truy xuất danh sách tham chiếu từ Semantic Scholar, phân tích đặc trưng tập dữ liệu và đo đạc hiệu năng thực tế trên Google Colab CPU.
2. Milestone 2 (Phân tích cú pháp và chuẩn hóa): bung đệ quy toàn bộ tệp `.tex` lồng nhau, dựng cây cấu trúc tài liệu cho từng phiên bản, khử trùng lặp nội dung giữa các bản sửa, hợp nhất khóa trích dẫn BibTeX và xuất 5 bảng Parquet nén Zstd kèm kiểm định toàn vẹn.
3. Milestone 3 (Đối sánh tài liệu tham khảo): chuẩn hóa nhãn trên 2,018 bài báo (20 bài gán nhãn thủ công và 1,998 bài gán nhãn tự động), trích xuất 8 đặc trưng không dùng mã định danh, huấn luyện mô hình xếp hạng XGBoost chấm theo MRR@5 và xuất bảng `predictions` lên các kho Hugging Face của thành viên.

## Các con số chính của toàn bộ tập dữ liệu

Năm bảng cốt lõi của Milestone 1 và Milestone 2 đều lưu ở định dạng Parquet phẳng, đọc trực tiếp theo luồng (80 shard mỗi bảng, mỗi shard gồm 250 bài báo), nén bằng Zstd và mã hóa từ điển cho các cột phân loại; kết hợp cùng bảng thứ 6 `predictions` của Milestone 3 trên các kho Hugging Face thành viên.

| Chỉ số | Kết quả thực đo | Ghi chú phạm vi |
| :--- | ---: | :--- |
| Số bài báo arXiv mục tiêu | 20,000 | Chia đều cho 4 thành viên (5,000 bài mỗi dải ID) |
| Tổng số phiên bản thu được | 32,910 | Trung bình 1.65 phiên bản/bài, nhiều nhất 26 phiên bản |
| Phiên bản có mã nguồn LaTeX (M1) | 30,695 (93.3%) | 2,215 phiên bản còn lại (6.7%) chỉ có PDF |
| Dung lượng tiết kiệm khi lọc ảnh (M1) | 92.3% | Rút từ 141.40 GB gói tải thô xuống 10.89 GB `.tex`/`.bib` (30,695 bản LaTeX) |
| Tỷ lệ bài có dữ liệu trích dẫn S2 | 94.4% | 853,363 tham chiếu thô; 411,724 liên kết arXiv duy nhất |
| Phiên bản LaTeX tách cây thành công (M2) | 30,675 (99.93%) | 0 lỗi làm dừng luồng trên đủ 20,000 bài |
| Tổng số cạnh cây trước khử trùng lặp | 12,860,547 | Tổng nút cấu trúc tính trên tất cả phiên bản đã tách |
| Số phần tử duy nhất sau khử trùng lặp | 8,628,421 | Giảm 32.91% toàn kho; giảm 46.70% ở nhóm bài đa phiên bản |
| Số mục BibTeX sau khử trùng lặp | 812,394 | Trích từ 15,606 bài báo (99.73% có tiêu đề) |
| Tổng dung lượng 5 bảng Parquet M1 và M2 | 766.01 MB | 22,733,086 dòng nén từ 2,535.15 MB dữ liệu cột chưa nén |
| Bảng dự đoán Milestone 3 (predictions) | 105,620 dòng (4.12 MB) | 4 shard (1 shard mỗi thành viên) trên 2,018 bài báo gán nhãn |
| Tổng quy mô 6 bảng phát hành Hugging Face | 770.13 MB | 22,838,706 dòng Parquet phẳng nén Zstd trên 4 kho thành viên |

## Mã nguồn và dữ liệu công khai

Mã nguồn Python của cả nhóm đặt chung trong một kho lưu trữ, tách riêng với kho báo cáo Jupyter Book tự động xuất bản qua GitHub Actions (`jupyter-book build --html --execute`). Ngoài ra, mỗi thành viên cũng phát hành dải 5,000 bài báo phụ trách lên Hugging Face.

- Mã nguồn xử lý: [QuangPhat101/arXiv-Project](https://github.com/QuangPhat101/arXiv-Project)
- Trang báo cáo trực tuyến: [quangphat101.github.io/arXiv-Report](https://quangphat101.github.io/arXiv-Report/)
- Kho lưu trữ báo cáo: [QuangPhat101/arXiv-Report](https://github.com/QuangPhat101/arXiv-Report)

## Phân công thành viên

| Họ và tên | MSSV | Dải ID phụ trách (5,000 bài) | Phần việc chính | Bộ dữ liệu Hugging Face |
| :--- | :--- | :--- | :--- | :--- |
| Nguyễn Đức Anh Khôi | 24120076 | `2506.05788` đến `2506.10787` | `utils.py`, `downloader.py`, `performance.ipynb` | [domi301205/arxiv-citation-matching-khoi](https://huggingface.co/datasets/domi301205/arxiv-citation-matching-khoi) |
| Nguyễn Quang Phát | 24120117 | `2505.10666` đến `2505.15665` | `crawler.py`, `implementation.md`, kiến trúc | [QuangPhat101/24120117](https://huggingface.co/datasets/QuangPhat101/24120117) |
| Đoàn Ngọc Bảo | 24120168 | `2503.21914` đến `2504.02522` | `discovery.py`, `references.py`, `bibtex_parser.py`, `run_m2_pipeline.py` | [doanbao3003/arxiv-citation-matching-bao](https://huggingface.co/datasets/doanbao3003/arxiv-citation-matching-bao) |
| Trần Nguyễn Quốc Khánh | 24120192 | `2503.01914` đến `2503.06913` | `extractor.py`, `parser.py`, `statistics.ipynb`, CI/CD | [KhanhTran1307/24120192](https://huggingface.co/datasets/KhanhTran1307/24120192) |

## Khả năng tái lập và kiểm định

Toàn bộ biểu đồ và bảng số liệu trong báo cáo được tính lại tự động lúc biên dịch từ các tệp CSV và JSON lưu sẵn trong `milestone1/data/` và `milestone2/data/`. Phía mã nguồn, các module trong `arXiv-Project/src/` đi kèm bộ kiểm thử đơn vị và nghiệm thu tại `arXiv-Project/tests/`, kiểm tra từ giãn cách rate limiter đa luồng, tải tệp có retry và xử lý HTTP 404, chặn Zip Slip và symlink, cho tới tách cây LaTeX, hợp nhất và xử lý đụng độ khóa BibTeX xuyên phiên bản. Trước khi chốt từng shard Parquet, `src/export_hf_tables.py` buộc kiểm tra toàn vẹn khóa ngoại của `hierarchy` và đối chiếu khớp tuyệt đối Arrow schema.
