# Kiến trúc Phân tích Cú pháp & Chuẩn hóa (Milestone 2)

## 1. Thu thập đa tệp theo đường biên dịch (`src/parser.py`)

Mã nguồn LaTeX của một bài báo thường phân tán qua nhiều tệp `.tex` con hoặc chứa các tệp cũ bị tác giả bỏ quên trong thư mục nộp. Bộ phân tích thực hiện:

- **Tìm tệp gốc (`find_main_tex`):** Quét các tệp `.tex` trong từng thư mục phiên bản (`v1..vN`), lọc các tệp chứa khai báo `\documentclass` (ưu tiên `main.tex` / tệp có phần thân `\begin{document}...\end{document}` đầy đủ nhất nếu tồn tại nhiều bản mẫu).
- **Duyệt đệ quy `\input` và `\include` (`resolve_tex_tree`):** Loại bỏ phần chú thích sau ký tự `%` (trừ `\%`) trước khi phân giải đường dẫn, theo dõi danh sách tệp đã thăm để tránh vòng lặp vô hạn. Mọi tệp không nằm trên đường biên dịch từ gốc đều bị bỏ qua.

## 2. Xây dựng cây phân cấp & Tách câu an toàn (`src/parser.py`)

Cây phân cấp của mỗi phiên bản có cấu trúc thống nhất:
- **Nút gốc (`document`)** $\rightarrow$ **Đề mục (`chapter`, `section`, `subsection`, `subsubsection`, `paragraph`)** $\rightarrow$ **Danh sách (`itemize`/`enumerate` $\rightarrow$ `item`)** $\rightarrow$ **Nút lá (`sentence`, `equation`, `figure`, `table`)**.
- **Quy tắc bao gồm & loại trừ:** Các môi trường tài liệu tham khảo (`\begin{thebibliography}` hoặc mục `References`/`Bibliography`) bị loại khỏi cây văn bản để tránh nhiễu; ngược lại các mục không đánh số (`\section*{Acknowledgments}`, `\appendix`) vẫn được giữ nguyên.
- **Bộ tách câu bảo vệ ngữ cảnh (`split_sentences`):** Tách đoạn văn xuôi thành từng câu hoàn chỉnh theo dấu kết câu, nhưng **bảo vệ dấu chấm** bên trong biểu thức toán `$...$`, lệnh LaTeX, URL, số thập phân (`3.14`) và các cụm viết tắt học thuật phổ biến (`et al.`, `Fig. 1`, `Eq. 2`, `i.e.`, `e.g.`, `vs.`).

## 3. Làm sạch, Chuẩn hóa Toán học & Khử trùng lặp Xuyên Phiên bản

- **Làm sạch định dạng (`clean_latex_text`):** Loại bỏ các lệnh thuần trình bày không mang ngữ nghĩa như `\centering`, tùy chọn vị trí `[htpb]`, `\midrule`, `\toprule`, `\bottomrule`, `\vspace`, `\hspace`...
- **Chuẩn hóa toán học (`normalize_math`):** Đưa toàn bộ toán nội dòng (`\(...\)`) về dạng `$...$` và toàn bộ khối công thức (`$$...$$`, `\[...\]`, `align`, `gather`, `multline`, `eqnarray`) về dạng chuẩn `\begin{equation}...\end{equation}`.
- **Khử trùng lặp phần tử (`elements` & `hierarchy`):** Sau khi làm sạch, mỗi phần tử được gán định danh băm tất định theo nội dung chuẩn hóa (`{arxiv_id}#{hash12}`). Nếu một câu văn, công thức hoặc bảng không đổi giữa `v1` và `v2`, bảng `elements` chỉ lưu **đúng 1 dòng duy nhất**, còn bảng `hierarchy` ghi cạnh `(version, element_id, parent_id)` cho từng phiên bản — giúp giảm **32.91%** tổng số nút toàn tập và **46.70%** trên các bài đa phiên bản.

## 4. Trích xuất & Hợp nhất Thư mục Tài liệu (`src/bibtex_parser.py`)

- **Phạm vi trích dẫn thực tế (`is_cited`):** Thu thập toàn bộ khóa trích dẫn xuất hiện trong `\cite*` / `\nocite` trên cây biên dịch của mọi phiên bản.
- **Đa nguồn đầu vào (`.bib`, `\bibitem`, `.bbl`):** Đọc song song tệp `.bib` khai báo qua `\bibliography` / `\addbibresource`, các mục `\bibitem` nội tuyến và tệp `.bbl` khi bài thiếu nguồn `.bib`. *(Lưu ý thiết kế theo Q&A Trang 5 Câu 2: ở Milestone 1, extractor ưu tiên chỉ giữ `.tex` và `.bib` để đạt mức nén 92.61% dung lượng; khi gặp bài chỉ có `.tex` và `\bibitem` nội tuyến hoặc `.bbl` được nhúng/tồn tại, `bibtex_parser.py` phân tích và chuẩn hóa trực tiếp thành các dòng thuộc bảng `bibtex` mà không cần lưu tệp trung gian rời).*
- **Hợp nhất xuyên phiên bản & Đổi tên khóa `\cite{}`:** Các mục trùng khóa hoặc trùng thực thể (so khớp định danh `DOI` / `arXiv ID` hoặc tiêu đề chuẩn hóa + họ tác giả + năm) được **hợp nhất toàn bộ trường thông tin** (field unionization: ví dụ giữ `year` từ `v1` và bổ sung `doi` mới xuất hiện ở `v2`), chọn một `citation_key` chuẩn duy nhất và viết lại các lệnh `\cite{}` tương ứng trong nội dung đã chuẩn hóa.
