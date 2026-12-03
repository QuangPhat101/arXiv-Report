# Milestone 2: Phân tích cú pháp và chuẩn hóa

## Tổng quan

Milestone 2 chuyển toàn bộ thư mục mã nguồn LaTeX thô thu được ở Milestone 1 thành bộ bảng Parquet chuẩn hóa, đã khử trùng lặp và đọc trực tiếp theo luồng (streaming). Trên đủ 20,000 bài báo arXiv (32,910 phiên bản), pipeline tự tìm tệp `.tex` chính của từng phiên bản, bung đệ quy mọi lệnh `\input`/`\include`/`\subfile`, tách nội dung thành cây tài liệu nhất quán, hợp nhất thư mục tài liệu tham khảo xuyên phiên bản rồi xuất năm bảng Parquet phân mảnh sẵn sàng cho Milestone 3 và phát hành trên Hugging Face.

## Năm nhiệm vụ cốt lõi

1. Dựng cây cấu trúc tài liệu: tách từng phiên bản LaTeX thành cây có nút gốc `document`, lồng các cấp đề mục (`chapter`, `section`, `subsection`, `subsubsection`), khối hình và bảng (`figure`, `table`), danh sách (`itemize`, `item`), công thức toán khối (`equation`) và câu văn xuôi (`sentence`).
2. Chuẩn hóa văn bản và công thức: gỡ các lệnh định dạng thuần hình thức (`\textbf`, `\emph`, macro giãn khoảng trắng), đưa công thức toán hiển thị về dạng chuẩn không kèm nhãn hay khoảng trắng dư, đồng thời bảo vệ toán nội dòng, URL, tham chiếu chéo và từ viết tắt học thuật lúc tách câu.
3. Trích xuất và hợp nhất BibTeX: đọc cả tệp `.bib` rời (kèm bung định nghĩa `@string`) lẫn các mục `\bibitem` trong `\begin{thebibliography}` hoặc tệp `.bbl`, gộp những tài liệu trùng nhau giữa các phiên bản của cùng một bài rồi viết lại lệnh `\cite` về một `citation_key` chuẩn duy nhất.
4. Khử trùng lặp nội dung xuyên phiên bản: gán mã phần tử dựa trên nội dung đã làm sạch (`{arxiv_id}#{sha1[:12]}`) sau khi đồng bộ khóa trích dẫn. Nhờ đó, câu văn hay công thức giữ nguyên từ `v1` sang `v2..vN` chỉ lưu đúng một dòng trong `elements`, còn mỗi phiên bản chỉ cần lưu các cạnh cha con tương ứng trong `hierarchy`.
5. Xuất Parquet phân mảnh có kiểm định: đóng gói cả năm bảng của Milestone 1 và 2 (`papers`, `references`, `elements`, `hierarchy`, `bibtex`) thành 80 shard (250 bài mỗi shard), nén Zstd, dùng mã hóa từ điển Arrow và kiểm tra khóa ngoại trước khi chốt từng shard.

## Kết quả trên toàn kho 20,000 bài báo

| Chỉ số | Kết quả thực đo |
| :--- | ---: |
| Số bài báo đầu vào đã xử lý | 20,000 |
| Phiên bản LaTeX tách cây thành công | 30,675 / 30,695 (99.93%) |
| Phiên bản rỗng (chỉ có PDF cộng 20 bản TeX không tách được) | 2,235 (6.79% trên 32,910) |
| Lỗi làm dừng xử lý (`audit.json`) | 0 |
| Tổng cạnh phân cấp trên tất cả phiên bản đã tách | 12,860,547 |
| Số phần tử duy nhất sau khử trùng lặp | 8,628,421 (giảm 32.91% toàn kho) |
| Mức giảm khử trùng ở nhóm bài đa phiên bản (8,135 bài) | 46.70% (từ 9,017,953 cạnh xuống 4,806,223 phần tử) |
| Số mục BibTeX sau khử trùng lặp | 812,394 trên 15,606 bài |
| Số dòng ánh xạ khóa trích dẫn xuyên phiên bản | 41,873 dòng trên 4,210 bài (25,393 dòng đổi khóa, gồm 15,229 khóa gắn hậu tố `__vN`) |
| Tổng dung lượng 5 bảng Parquet M1 và M2 (Zstd) | 766.01 MB (nén từ 2,535.15 MB dữ liệu cột chưa nén) |

## Lược đồ ba bảng mới ở Milestone 2

Tiếp nối `papers` và `references` từ Milestone 1, Milestone 2 bổ sung ba bảng Parquet phẳng định nghĩa trong `src/export_hf_tables.py`.

### Bảng `elements`

Lưu toàn bộ các đơn vị nội dung duy nhất đã chuẩn hóa của từng bài báo (`8,628,421` dòng trên 80 shard, dung lượng đĩa `553.41 MB`).

| Cột | Kiểu Arrow | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `element_id` | `string` | Không null, Khóa chính | Mã băm theo nội dung `{arxiv_id}#{sha1(kind\|content)[:12]}` |
| `arxiv_id` | `string` | Không null, Khóa ngoại | Mã arXiv cơ sở trỏ tới `papers.arxiv_id` |
| `kind` | `dictionary<int32, string>` | Phân loại | Loại phần tử (`document`, `chapter`, `section`, `subsection`, `subsubsection`, `sentence`, `equation`, `figure`, `table`, `itemize`, `item`) |
| `content` | `string` | Văn bản | Câu văn đã làm sạch, công thức khối dạng chuẩn, hoặc nguyên khối môi trường hình/bảng |

### Bảng `hierarchy`

Lưu các cạnh cha con cho từng phiên bản (`12,860,547` dòng trên 80 shard, dung lượng đĩa `87.55 MB`). Trước khi ghi từng shard, bộ xuất kiểm tra mọi `element_id` và mọi `parent_id` khác gốc đều tồn tại trong `elements`.

| Cột | Kiểu Arrow | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `arxiv_id` | `string` | Không null, Khóa ngoại | Mã arXiv cơ sở |
| `version` | `int32` | Số nguyên dương | Chỉ số phiên bản (`1`, `2`, ...) khớp thư mục `v1/`, `v2/`, ... |
| `element_id` | `string` | Không null, Khóa ngoại | Mã nút con có mặt trong `elements.element_id` |
| `parent_id` | `string` | Không null | Mã nút cha trong `elements.element_id` (bằng `arxiv_id` với nút gốc `document`) |

### Bảng `bibtex`

Lưu các mục tài liệu tham khảo đã khử trùng lặp cho từng bài (`812,394` dòng trên 80 shard, dung lượng đĩa `73.38 MB`), khóa duy nhất theo cặp `(arxiv_id, citation_key)`.

| Cột | Kiểu Arrow | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `arxiv_id` | `string` | Không null, Khóa ngoại | Mã arXiv cơ sở của bài báo đi trích dẫn |
| `citation_key` | `string` | Không null | Khóa trích dẫn chuẩn đã đồng bộ trên mọi phiên bản của bài |
| `entry_type` | `dictionary<int32, string>` | Phân loại | Loại mục BibTeX viết thường (`article`, `misc`, `inproceedings`, `book`, ...) |
| `title` | `string` | Văn bản | Tiêu đề tài liệu tham khảo đã làm sạch (`99.73%` có dữ liệu) |
| `authors` | `list<string>` | Mảng | Danh sách tác giả đã chuẩn hóa thứ tự `Tên Họ` (`90.27%` có dữ liệu) |
| `year` | `int32` | Cho phép null | Năm xuất bản bốn chữ số (`98.77%` có dữ liệu) |
| `doi` | `string` | Cho phép null | Mã định danh DOI trích xuất được (`31.46%` có dữ liệu) |
| `journal` | `string` | Cho phép null | Tên tạp chí, kỷ yếu hội nghị hoặc nơi công bố (`67.23%` có dữ liệu) |
| `url` | `string` | Cho phép null | Đường dẫn HTTP/HTTPS của tài liệu tham khảo (`21.57%` có dữ liệu) |

## Nội dung các phần tiếp theo

1. [Cài đặt hệ thống](implementation.md): bung đệ quy LaTeX, chuẩn hóa văn bản và công thức, dựng cây phân cấp, đối chiếu BibTeX xuyên phiên bản và xuất Parquet phân mảnh có kiểm định.
2. [Thống kê cấu trúc và thư mục tài liệu](statistics.ipynb): số liệu tỷ lệ tách cây, thành phần nút tài liệu, mức tiết kiệm khử trùng lặp theo số lần chỉnh sửa, chất lượng BibTeX và chẩn đoán thiếu nguồn thư mục.
3. [Phân tích hiệu năng và lưu trữ](performance.ipynb): hiệu quả nén Zstd Parquet, độ cân bằng trên 80 shard, mức giảm dung lượng xuyên suốt từ 141.40 GB xuống 766.01 MB và tốc độ chạy thực tế trên Google Colab CPU.
