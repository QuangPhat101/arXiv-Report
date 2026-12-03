# Milestone 2: Parsing and Standardization

## Overview

Milestone 2 converts the raw LaTeX source folders collected in Milestone 1 into a normalized, deduplicated, streaming-ready Parquet corpus. Across 20,000 arXiv papers (32,910 versions), the pipeline resolves each revision's entry `.tex` file, expands `\input`/`\include`/`\subfile` dependencies, parses document content into a deterministic tree of structural elements, extracts and reconciles bibliography entries across revisions, and exports five sharded Parquet tables ready for Milestone 3 citation matching and publication on Hugging Face.

## Objectives and scope

1. Hierarchical document parsing: parse every LaTeX revision into a tree rooted at `document`, nesting structural headings (`chapter`, `section`, `subsection`, `subsubsection`), floats (`figure`, `table`), lists (`itemize`, `item`), display equations (`equation`), and prose sentences (`sentence`).
2. Text and formula standardization: strip meaning-preserving formatting commands (`\textbf`, `\emph`, spacing macros), normalize display math into a canonical form without equation labels or redundant whitespace, and protect inline math, URLs, cross-references, and academic abbreviations during sentence segmentation.
3. Bibliography extraction and canonical key alignment: parse both standalone `.bib` files (with `@string` expansion) and inline `\begin{thebibliography}` / `.bbl` `\bibitem` entries, merge duplicate citations across versions of the same paper, and rewrite `\cite` commands to a single canonical `citation_key` per work.
4. Cross-version content deduplication: assign content-addressed element IDs (`{arxiv_id}#{sha1[:12]}`) after text normalization and citation key alignment so unchanged elements carried forward from `v1` to `v2..vN` share one row in `elements` while each revision retains its own tree edges in `hierarchy`.
5. Validated sharded Parquet export: package all five Milestone 1 and 2 tables (`papers`, `references`, `elements`, `hierarchy`, `bibtex`) in 80 shards of 250 papers each using Zstd compression, Arrow dictionary encoding, and strict foreign-key verification.

## Corpus outcomes across 20,000 papers

| Metric | Measured Result |
| :--- | ---: |
| Source papers processed | 20,000 |
| LaTeX versions parsed successfully | 30,675 / 30,695 (99.93%) |
| Empty versions (PDF-only + 20 unparseable TeX) | 2,235 (6.79% of 32,910) |
| Fatal parse exceptions (`audit.json`) | 0 |
| Total hierarchy edges across parsed versions | 12,860,547 |
| Unique elements after deduplication | 8,628,421 (32.91% global reduction) |
| Multi-version deduplication rate (8,135 papers) | 46.70% (9,017,953 edges down to 4,806,223 elements) |
| Deduplicated BibTeX entries | 812,394 across 15,606 papers |
| Cross-version citation key mappings recorded | 41,873 rows across 4,210 papers (25,393 rewritten entries, including 15,229 with `__vN` suffixes) |
| Total M1 + M2 Parquet size on disk (Zstd) | 766.01 MB (compressed from 2,535.15 MB uncompressed) |

## Milestone 2 table schemas

Alongside `papers` and `references` from Milestone 1, Milestone 2 adds three flat Parquet tables defined in `src/export_hf_tables.py`.

### The `elements` table

Stores every unique normalized content unit per paper (`8,628,421` rows across 80 shards, `553.41 MB` on disk).

| Column | Arrow Type | Constraint | Description |
| :--- | :--- | :--- | :--- |
| `element_id` | `string` | Non-null, Primary Key | Deterministic content hash `{arxiv_id}#{sha1(kind\|content)[:12]}` |
| `arxiv_id` | `string` | Non-null, Foreign Key | Base arXiv ID referencing `papers.arxiv_id` |
| `kind` | `dictionary<int32, string>` | Categorical | Element type (`document`, `chapter`, `section`, `subsection`, `subsubsection`, `sentence`, `equation`, `figure`, `table`, `itemize`, `item`) |
| `content` | `string` | Text | Normalized text, canonical display formula, or raw figure/table environment |

### The `hierarchy` table

Stores parent-child tree edges per version (`12,860,547` rows across 80 shards, `87.55 MB` on disk). Every `element_id` and non-root `parent_id` is verified against `elements` prior to writing each shard.

| Column | Arrow Type | Constraint | Description |
| :--- | :--- | :--- | :--- |
| `arxiv_id` | `string` | Non-null, Foreign Key | Base arXiv ID |
| `version` | `int32` | Positive integer | Revision index (`1`, `2`, ...) corresponding to `v1/`, `v2/`, ... |
| `element_id` | `string` | Non-null, Foreign Key | Child node ID present in `elements.element_id` |
| `parent_id` | `string` | Non-null | Parent node ID in `elements.element_id` (equals `arxiv_id` for the root `document` node) |

### The `bibtex` table

Stores deduplicated bibliography entries per paper (`812,394` rows across 80 shards, `73.38 MB` on disk), uniquely keyed by `(arxiv_id, citation_key)`.

| Column | Arrow Type | Constraint | Description |
| :--- | :--- | :--- | :--- |
| `arxiv_id` | `string` | Non-null, Foreign Key | Base arXiv ID of the citing paper |
| `citation_key` | `string` | Non-null | Canonical citation key aligned across all revisions of the paper |
| `entry_type` | `dictionary<int32, string>` | Categorical | Lowercase BibTeX type (`article`, `misc`, `inproceedings`, `book`, etc.) |
| `title` | `string` | Text | Cleaned reference title (`99.73%` populated) |
| `authors` | `list<string>` | Array | Cleaned author list in `First Last` order (`90.27%` populated) |
| `year` | `int32` | Nullable | Four-digit publication year (`98.77%` populated) |
| `doi` | `string` | Nullable | Extracted DOI identifier (`31.46%` populated) |
| `journal` | `string` | Nullable | Journal, booktitle, or venue string (`67.23%` populated) |
| `url` | `string` | Nullable | Extracted HTTP/HTTPS reference URL (`21.57%` populated) |

## Chapter structure

1. [System Implementation](implementation.md): Recursive LaTeX expansion, text and math normalization, hierarchical parsing, cross-version BibTeX reconciliation, and validated Parquet sharding.
2. [Structural and Bibliography Statistics](statistics.ipynb): Analysis of parsing coverage, element distributions, cross-version deduplication savings, BibTeX completeness, and audit diagnostics across all 20,000 papers.
3. [Performance and Storage Analysis](performance.ipynb): Zstd Parquet compression ratios, 80-shard balance, end-to-end storage funnel from 141.40 GB down to 766.01 MB, and Colab CPU parsing throughput.
