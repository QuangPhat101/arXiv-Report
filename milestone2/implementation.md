# Cài đặt hệ thống

## Tổ chức bốn module của Milestone 2

Phần tách cấu trúc và xuất bảng của Milestone 2 gọn trong bốn module Python thuộc `arXiv-Project/src/`. Công việc được chia độc lập theo từng thư mục bài báo để toàn bộ các phiên bản của cùng một bài nằm gọn trong một tiến trình worker, thuận tiện cho việc đối chiếu và khử trùng lặp trước khi ghi ra Parquet.

| Module | Số dòng | Điểm vào chính | Trách nhiệm |
| :--- | ---: | :--- | :--- |
| `src/parser.py` | 258 | `find_main_tex`, `expand_inputs`, `clean_text`, `normalize_math`, `canonical_cites`, `split_sentences`, `make_id`, `parse_version` | Tìm tệp `.tex` chính, bung lệnh chèn tệp an toàn, làm sạch định dạng thừa, dựng cây phần tử và sinh mã băm nội dung. |
| `src/bibtex_parser.py` | 450 | `parse_bib_file`, `parse_bibitems`, `parse_version_bibtex`, `reference_identity`, `reference_match_score`, `build_cross_version_citation_map` | Đọc thư mục tài liệu từ `.bib`, `\bibitem` và `.bbl`; đồng bộ khóa giữa các phiên bản; điền bù trường còn thiếu và ghi nhật ký sự cố. |
| `src/run_m2_pipeline.py` | 261 | `process_single_paper`, `run_pipeline` | Điều phối luồng hai lượt cho từng bài (đồng bộ BibTeX trước, dựng cây với khóa `\cite` chuẩn sau) trên `ProcessPoolExecutor`. |
| `src/export_hf_tables.py` | 151 | `append_paper`, `export_tables`, `main` | Kiểm tra khóa ngoại và ép chuẩn Arrow schema, ghi nguyên tử từng shard 250 bài nén Zstd, đồng thời tạo `audit.json` và `citation_key_changes.parquet`. |

## Vì sao mỗi bài báo phải chạy qua hai lượt

Khóa trích dẫn xuyên phiên bản cần được thống nhất trước khi tách thân bài sang bảng `elements`. Giả sử `v1` viết `\cite{vaswani2017}` còn `v2` đổi cùng tài liệu đó thành `\cite{attention17}`. Nếu đưa cả hai về chung một khóa chuẩn trước khi gọi `make_id`, câu văn ở hai phiên bản sẽ băm ra cùng một `element_id` và tự động gộp làm một dòng thay vì lưu dư bản sao.

```mermaid
flowchart TB
    IN["Thư mục bài báo (metadata.json, references.json, v1/..vN/)"]

    subgraph P1["Lượt 1: Trích xuất và đồng bộ thư mục tài liệu"]
        B1["load_version_tex(vN): find_main_tex + expand_inputs"]
        B2["parse_version_bibtex(): .bib khai báo + thebibliography + .bbl"]
        B3["build_cross_version_citation_map(): chấm điểm khớp và gộp khóa"]
        B4["fill_reference_fields(): điền bù trường thiếu vào bảng bibtex duy nhất"]
        B1 --> B2 --> B3 --> B4
    end

    subgraph P2["Lượt 2: Dựng cây chuẩn hóa và khử trùng lặp"]
        T1["extract_body() + gỡ khối bibliography + canonical_cites(cite_map)"]
        T2["Ngăn xếp đề mục (chapter/section/subsection/subsubsection)"]
        T3["Tách hình/bảng (figure/table), danh sách (itemize/item), công thức (equation), câu văn (sentence)"]
        T4["make_id(arxiv_id, kind, content) sinh elements duy nhất và hierarchy theo phiên bản"]
        T1 --> T2 --> T3 --> T4
    end

    subgraph P3["Lượt 3: Kiểm định và xuất Parquet phân mảnh"]
        E1["append_paper(): đối chiếu mọi cạnh hierarchy có mặt trong elements"]
        E2["Gom lô 250 bài thành PyArrow Table (mã hóa từ điển + Zstd)"]
        E3["Đọc kiểm lại schema Parquet rồi đổi tên nguyên tử + xuất audit.json"]
        E1 --> E2 --> E3
    end

    IN --> B1
    B4 --> T1
    T4 --> E1
```

## Tách cấu trúc LaTeX và dựng cây (`parser.py`)

### Xác định tệp chính và bung lệnh chèn tệp an toàn

Một gói nguồn arXiv thường có khá nhiều tệp `.tex` đi kèm như phụ lục, mẫu tạp chí, thư phản hồi phản biện hay các chương tách lẻ. Thay vì đoán theo tên `main.tex`, hàm `find_main_tex(vdir)` chọn bản thảo chính qua ba bước:

1. Quét đệ quy theo thứ tự trên `sorted(vdir.rglob("*.tex"))`, lọc qua `p.resolve().is_relative_to(vdir)` để chặn đường dẫn thoát ra ngoài thư mục phiên bản qua symlink.
2. Đọc từng tệp bằng `read_source_text` (ưu tiên `utf-8-sig`, lỗi mới chuyển sang `cp1252` với `errors="replace"` để ký tự cũ không làm gãy quá trình đọc). Tiếp theo, `strip_comments` xóa các dòng chú thích bằng mẫu `r"((?:^|[^\\\r\n])(?:\\\\)*)%[^\r\n]*"`, vẫn giữ nguyên ký hiệu phần trăm `\%` và ngắt dòng `\\`.
3. Mọi tệp chứa `\documentclass`, `\begin{document}` hoặc `\end{document}` đều được bung nội dung qua `expand_inputs`. Tệp có phần thân `\begin{document}...\end{document}` (`BODY_RE`) dài nhất sau khi bung được chọn làm bản thảo chính.

Hàm `expand_inputs(path, root, seen, source_root)` thay thế đệ quy `\input`, `\include` và `\subfile` (`INPUT_RE`, thêm negative lookahead `(?![a-zA-Z])` để không chạm nhầm `\includegraphics` hay `\inputencoding`). Tập `seen` theo dõi các tệp đang mở trên nhánh hiện tại nhằm ngắt vòng lặp include xoay vòng, rồi gỡ tệp ra khi quay lui để tệp macro hợp lệ vẫn chèn được ở các mục anh em. Đường dẫn tuyệt đối (`Path(name).anchor`) và đường dẫn trỏ ra ngoài `source_root` bị bỏ qua. Với `\subfile{...}`, phần preamble riêng bị lược bỏ bằng `extract_body`; riêng lệnh `\input{*.bbl}` được giữ nguyên (`BIB_INPUT_RE`) để bộ đọc thư mục ghi nhận chẩn đoán ở bước sau.

### Làm sạch định dạng, chuẩn hóa công thức và tách câu

Để hai bản sửa khác nhau chỉ ở dấu nhấn mạnh hay khoảng trắng vẫn gộp được về chung một phần tử, `parser.py` chuẩn hóa lớp hình thức trước khi băm:

- `clean_text` bóc các lệnh kiểu chữ (`\textbf`, `\textit`, `\textsl`, `\textsc`, `\textrm`, `\textsf`, `\textnormal`, `\emph`, `\underline` và cú pháp cũ `{\bf ...}`, `{\em ...}`) trong vòng `while` tới khi ổn định, gỡ gọn cả các lệnh lồng nhau như `\textbf{\emph{x}}`. Các lệnh căn chỉnh bố cục (`\noindent`, `\centering`, `\smallskip`, `\vspace{...}`, `\\[...]`) và khoảng trắng không ngắt dòng (`~`) đều gộp về một khoảng trắng đơn.
- `normalize_math` nhận diện các môi trường toán hiển thị quen thuộc (`equation`, `align`, `gather`, `multline`, `eqnarray`, `displaymath` có hoặc không có dấu sao, cùng `\[...\]` và `$$...$$`, trong đó `(?<!\\)\\\[` giúp không bắt nhầm lệnh xuống dòng kèm khoảng cách `\\[2pt]` trong bảng). Bên trong công thức, `\label{...}`, `\nonumber` và `\notag` bị bỏ đi; khoảng trắng cũng bị loại hết trừ một dấu cách cần thiết mà TeX đòi hỏi giữa lệnh và chữ cái đi ngay sau (như `\alpha x`). Nhờ vậy, `\[x=y\]` ở `v1` và `\begin{equation} x = y \label{eq:1} \end{equation}` ở `v2` cùng quy về `x=y` và băm ra chung một nút `equation`.
- `split_sentences` và `is_prose` tạm che toán nội dòng/hiển thị, `\url{...}`, đường dẫn HTTP, lệnh `\ref`/`\eqref`/`\label` và `\cite*` bằng mã giữ chỗ `\x00{index}\x00` qua `PROTECT_RE` trước khi cắt câu theo biên `(?<=[.!?])\s+(?=[A-Z\\\x00])`. Các cụm viết tắt học thuật phổ biến (`Fig.`, `Figs.`, `Eq.`, `Eqs.`, `Sec.`, `Tab.`, `et al.`, `i.e.`, `e.g.`, `vs.`, `etc.`, `cf.`, `resp.`, `Ref.`) được che dấu chấm bằng `\x01`. Sau khi tách câu và trả lại chuỗi gốc, `is_prose` bỏ qua các lệnh LaTeX còn sót (`CMD_RE`) và đòi hỏi tối thiểu ba từ chữ cái dài từ 2 ký tự trở lên nhằm lọc sạch dấu câu rời, macro đứng lẻ và rác bố cục.

### Cây phân cấp và mã định danh theo nội dung

Hàm `parse_version` gỡ khối thư mục tài liệu (`BIB_RE`), chạy `canonical_cites(body, cite_map)` để thay khóa trích dẫn chuẩn rồi tạo nút gốc `('document', arxiv_id, arxiv_id)`. Thân bài được cắt theo `SEC_RE` (`\chapter`, `\section`, `\subsection`, `\subsubsection`) kết hợp ngăn xếp độ sâu (`LEVEL = {'chapter': 1, 'section': 2, 'subsection': 3, 'subsubsection': 4}`) để từng đề mục gắn vào nút cha gần nhất có cấp lớn hơn. Các mục mang tên `References`, `Reference` hoặc `Bibliography` (`BIB_TITLES`) cùng mục con bên dưới bị loại ra để danh mục tham khảo không trộn vào văn xuôi, trong khi phần Acknowledgments và phụ lục vẫn giữ đầy đủ.

Trong từng mục, `add_text` tách nội dung qua bốn bước theo thứ tự:

1. Môi trường hình và bảng khớp `FLOAT_RE` (`figure`, `table` có hoặc không dấu sao) được giữ nguyên văn thành nút `figure` hoặc `table` gắn thẳng dưới nút cha hiện tại.
2. Các danh sách cấp ngoài cùng (`itemize`, `enumerate`, `description`) được tách bằng bộ đếm độ sâu thẻ đóng mở (`split_lists`, `split_items`). Mỗi danh sách sinh một nút `itemize` chứa các nút con `item`, rồi mỗi `item` lại gọi đệ quy `add_text` để câu văn hay công thức bên trong gạch đầu dòng gắn đúng dưới `item` đó. Nếu danh sách thiếu thẻ đóng, văn bản được hạ về đoạn văn thường để không rơi mất chữ.
3. Các khối toán hiển thị được thay bằng ký hiệu giữ chỗ tách đoạn văn xung quanh (giữ đúng nhịp ngắt đoạn như khi đọc PDF) và sinh các nút `equation`.
4. Phần văn bản còn lại đi qua bước làm sạch, tách câu và lưu thành các nút `sentence`.

Mọi nút đều nhận mã băm tất định từ `make_id`:

```python
def make_id(arxiv_id, kind, content):
    return f"{arxiv_id}#{hashlib.sha1(f'{kind}|{content}'.encode()).hexdigest()[:12]}"
```

Vì `elements` lấy `element_id` làm khóa trên toàn bộ các phiên bản của một bài báo, mọi câu văn, công thức, đề mục, hình vẽ hay mục danh sách không đổi giữa các lần chỉnh sửa chỉ lưu đúng một dòng trong `elements`. Phiên bản nào chứa phần tử đó chỉ việc ghi thêm một dòng cạnh `(arxiv_id, version, element_id, parent_id)` rất nhẹ vào bảng `hierarchy`.

## Đọc BibTeX và đồng bộ khóa trích dẫn (`bibtex_parser.py`)

### Khai thác đa nguồn và chỉ giữ khóa được trích dẫn

Tác giả nộp bài lên arXiv thường lưu tài liệu tham khảo theo ba kiểu: tệp `.bib` rời, khối `\begin{thebibliography}` nhúng thẳng trong `.tex`, hoặc tệp `.bbl` đã biên dịch sẵn. `parse_version_bibtex` đọc cả ba nguồn nhưng lọc bỏ các mục dư thừa trong kho `.bib` cá nhân mà bài không hề trích tới:

1. Thu thập tập khóa được trích (`wanted`): quét thân bài bằng `CITE_RE` (nhận diện `\cite`, `\citet`, `\citep`, `\citeauthor`, `\autocite`, `\parencite`, `\textcite`, `\footcite`, `\nocite` cùng tham số ngoặc vuông). Khi gặp `\nocite{*}`, cờ `wildcard = True` bật chế độ giữ toàn bộ mục trong các tệp `.bib` đã khai báo.
2. Đọc tài nguyên `.bib` khai báo: lấy tên tệp từ `\bibliography{...}` và `\addbibresource{...}` (thay `\jobname` bằng `main.stem`, tìm trong cả `main.parent` lẫn `vdir`). Hàm `parse_bib_file` bung các định nghĩa viết tắt `@string{...}` / `@string(...)`, bỏ qua `@comment`/`@preamble`, tách danh sách `author` theo từ `and` (đảo `Họ, Tên` sang `Tên Họ` và bỏ `others`), đồng thời rút trích `title`, `year`, `doi`, `journal`/`booktitle`/`venue`, `url`/`howpublished` cùng hai khóa phụ nội bộ là `_arxiv_id` (từ `ARXIV_LINK` hoặc `eprint`) và `_locator = (journal, volume, pages)`.
3. Đọc `\bibitem` nội tuyến và `<main>.bbl`: `parse_bibitems` tách khối `\begin{thebibliography}` theo từng lệnh `\bibitem`, tìm DOI, URL, năm xuất bản (xóa trước mã arXiv và DOI để dãy số trong mã không bị nhầm thành năm, kèm phương án dự phòng lấy `2000 + YY` từ `arXiv:YYMM.NNNNN`), tiêu đề (ưu tiên chuỗi trong `\emph`/`\textit`, ngoặc kép LaTeX rồi mới chia theo dấu chấm) và tác giả. Dữ liệu từ `\bibitem` chỉ dùng điền bù các ô còn trống của bản ghi `.bib` qua `fill_reference_fields`, không ghi đè lên trường đầy đủ hơn từ `.bib`.
4. Quét dự phòng `.bib` chưa khai báo và ghi chẩn đoán: nếu vẫn còn khóa trong `wanted` chưa khớp, `parse_version_bibtex` rà tiếp các tệp `.bib` còn lại trong `vdir` cho đúng những khóa thiếu đó, đồng thời ghi các nhãn chẩn đoán vào sổ kiểm toán (`missing_bib_resources`, `unresolved_citation_keys`, `missing_bbl_inputs`, `citation_keys_from_undeclared_bib`, `wildcard_without_resolved_bib`, `no_recognized_citation_keys`, `no_main_tex`).

### Gộp bản ghi xuyên phiên bản và tách đụng độ khóa

Giữa các lần sửa bài, tác giả rất hay đổi tên khóa trích dẫn (như đánh số lại `ref16` ở `v1` thành `ref5` ở `v2`) hoặc dùng lại tên khóa cũ cho một công trình hoàn toàn khác. Hàm `build_cross_version_citation_map` duyệt theo thứ tự phiên bản tăng dần, thu hẹp ứng viên bằng chỉ mục chữ ký (`key`, `doi`, `arxiv`, `title`, `locator`) rồi chấm điểm qua `reference_match_score(left, right, same_key)`:

- Điểm 0 (loại cứng): lệch DOI, lệch mã arXiv, lệch tiêu đề hoặc URL, lệch cặp định vị `(journal, volume, pages)` trong cùng tạp chí, tập tác giả không bao hàm nhau, hoặc lệch năm xuất bản (duy nhất một ngoại lệ có chủ đích là `preprint_revision`: giữ nguyên khóa, trùng khớp tiêu đề và tác giả khi bài chuyển từ bản nháp arXiv sang bản đăng tạp chí chính thức).
- Điểm 2 (khớp mạnh): trùng DOI, trùng mã arXiv, hoặc trùng bộ `(journal, volume, pages)` đi kèm khớp đúng tiêu đề chuẩn hóa.
- Điểm 1 (khớp chuẩn): trùng khóa trích dẫn và không xung đột trường nào, hoặc khớp đúng tiêu đề chuẩn hóa kèm tập tác giả tương thích hay trùng URL.

Khi tìm được đúng một ứng viên chuẩn cao điểm nhất (`len(best) == 1`), khóa ở phiên bản sau được ánh xạ về khóa chuẩn đó và điền bù các trường còn thiếu qua `fill_reference_fields`. Ngược lại, nếu một phiên bản dùng lại tên khóa sẵn có cho tài liệu xung đột, hàm tự sinh khóa mới `{key}__v{version}` (gắn tiếp `_2`, `_3`, ... nếu vẫn trùng) để hai công trình không bao giờ bị gộp nhầm. Trên toàn kho 20,000 bài, tệp `citation_key_changes.parquet` ghi lại 41,873 dòng ánh xạ khóa thuộc 4,210 bài: 25,393 dòng đổi khóa (10,164 khóa quy về khóa chuẩn đã có và 15,229 khóa đụng độ gắn hậu tố `__vN`) cùng 16,480 dòng giữ nguyên ở phiên bản gốc của chính những khóa đó.

## Xuất Parquet phân mảnh và kiểm định toàn vẹn (`run_m2_pipeline.py`, `export_hf_tables.py`)

Tệp `export_hf_tables.py` gom dữ liệu từ các thư mục thành viên thành bộ phát hành Hugging Face qua bốn bước:

1. Gom thư mục bài báo duy nhất: `collect_paper_dirs` quét các thư mục đầu vào và ánh xạ mỗi `arxiv_id` có `metadata.json` hợp lệ về đúng một đường dẫn.
2. Xử lý song song theo lô 250 bài: danh sách bài được cắt theo kích thước `PAPERS_PER_SHARD = 250` đưa qua `ProcessPoolExecutor` (`--workers`, mặc định `min(8, os.cpu_count())`), nhờ đó mức RAM đỉnh chỉ phụ thuộc một shard thay vì phải ôm trọn 20,000 bài trong bộ nhớ.
3. Kiểm tra ràng buộc trước khi ghép shard (`append_paper`): trước khi nạp bài vào bộ đệm shard, hàm kiểm tra `metadata` tồn tại và khớp `arxiv_id`, khử trùng `references` theo `ref_arxiv_id`, xác nhận mọi cạnh `(arxiv_id, version, element_id, parent_id)` trong `hierarchy` đều trỏ tới nút có mặt trong `elements` (với `parent_id` bằng `arxiv_id` hoặc nằm trong `elements`), và kiểm tra mọi `citation_key` trong `bibtex` đều khác rỗng, duy nhất trong phạm vi bài báo. Bất kỳ vi phạm nào đều ném `ValueError` dừng quá trình xuất.
4. Ghi Arrow nén Zstd và chốt nguyên tử: từng shard 250 bài chuyển sang `pyarrow.Table` có schema cố định, dùng `pa.dictionary(pa.int32(), pa.string())` cho `elements.kind` và `bibtex.entry_type`, nén `compression="zstd"`. Ghi xong tệp nào, `pq.read_schema(shard).equals(schema)` kiểm tra ngay độ khớp kiểu dữ liệu. Toàn bộ shard, `citation_key_changes.parquet` và `audit.json` đều ghi trong một `TemporaryDirectory` cạnh thư mục đích và chỉ đổi tên chốt qua `staging.rename(output_dir)` khi mọi kiểm tra đều đạt.

## Kiểm thử đơn vị và nghiệm thu

Ba bộ kiểm thử tự động trong `arXiv-Project/tests/` xác minh hành vi của Milestone 2 trên các ca thực tế và ca biên:

- `tests/test_parser.py`: kiểm tra tách câu có bảo vệ (viết tắt, số thập phân, toán nội dòng, URL), bộ lọc văn xuôi `is_prose`, bung `\input` (có ngoặc và không ngoặc) cùng `\subfile`, hàm `find_main_tex` chọn thân bài dài nhất và bỏ qua macro chứa `\end{document}`, cây danh sách lồng nhau `enumerate`/`itemize`/`item`, lược bỏ mục `References` nhưng giữ `\appendix`, đổi khóa `\cite` qua `cite_map` và trả cây rỗng cho phiên bản chỉ có PDF.
- `tests/test_bibtex_parser.py`: kiểm tra `clean_latex_markup`, bung `@String`, chuẩn hóa tên tác giả dạng `Họ, Tên` (loại `others`), phân tích `\bibitem` có lọc năm tách khỏi mã arXiv và DOI, cùng `build_cross_version_citation_map` (ghép theo tiêu đề và tác giả, ghép theo URL/DOI arXiv, không gộp khi chỉ trùng mỗi tiêu đề, cho phép bản đăng tạp chí cập nhật bản preprint cùng khóa, dùng volume/pages vượt qua lỗi chính tả tên tác giả và chấp nhận tên tạp chí viết tắt).
- `tests/m2_acceptance.py`: kiểm thử tích hợp đầu cuối kiểm chứng bỏ bibliography nhưng giữ Acknowledgments, lồng cấp `itemize`/`item`/`sentence`, băm ra cùng mã cho `\textbf` và `\[...\]` so với `\begin{equation}`, gộp trường BibTeX xuyên phiên bản, viết lại `\cite` về khóa chuẩn, tách bạch hai bài khác nhau có tiêu đề giống nhau (Sora và Open-Sora, Dubins-Spanier và Stromquist), chỉ giữ mục BibTeX trong tài nguyên khai báo và `\nocite{*}`, đọc tệp `.bbl` kèm chẩn đoán (`missing_bib_resources`, `missing_bbl_inputs`, `unresolved_citation_keys`), tách đụng độ khóa (`__v2_2`), báo lỗi có cấu trúc và ghi nhận đủ phiên bản rỗng.
