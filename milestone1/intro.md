# Milestone 1: Data Crawling

## Project overview

This chapter documents the data acquisition pipeline built for the Introduction to Data Science course at VNUHCM-US (HCMUS). The full project spans three connected milestones:

1. Milestone 1 (Data Crawling): Collect submission metadata, native LaTeX source files for every available revision, and citation metadata from Semantic Scholar across 20,000 assigned arXiv papers.
2. Milestone 2 (Parsing and Standardization): Parse every LaTeX revision into a hierarchical document tree, normalize text and display formulas, extract and deduplicate bibliography entries into BibTeX, and export sharded Parquet tables.
3. Milestone 3 (Reference Matching): Construct a pairwise citation matching dataset from the `bibtex` and `references` tables, train ranking models evaluated by MRR@5, and publish predictions.

Collecting native LaTeX source archives avoids lossy PDF text extraction. Source files preserve section nesting, equation boundaries, list structures, figure environments, and citation keys directly as authors wrote them, which gives the Milestone 2 parser exact structural markup to work with.

## Objectives and deliverables

For each assigned base arXiv identifier, the crawler executes four core operations:

1. Resolve submission metadata (title, authors, initial submission date, revision timestamp, optional journal venue) and determine the complete list of revisions from `v1` through the latest `vN`.
2. Fetch the raw source archive for every version from `https://export.arxiv.org/src/{versioned_id}`, unpack it safely, and retain only `.tex` and `.bib` files. Figure binaries (`.png`, `.jpg`, `.pdf`, `.eps`), style classes, and compiled artifacts are discarded on extraction while leaving `\includegraphics` commands and `figure` environments intact inside the `.tex` files.
3. Query the Semantic Scholar Graph API at `https://api.semanticscholar.org/graph/v1/paper/arXiv:{arxiv_id}` to retrieve each paper's reference list, including titles, authors, publication dates, venues, Semantic Scholar IDs, and external arXiv identifiers.
4. Aggregate and deduplicate all collected folders into two canonical tables (`papers` and `references`) ready for downstream parsing and Parquet publication.

The deliverables for Milestone 1 consist of:

- The modular Python crawler and unit test suite in `arXiv-Project/src/` and `arXiv-Project/tests/`.
- This Jupyter Book chapter hosted on GitHub Pages, with all tables and plots generated automatically during book compilation.
- The local working corpus and aggregated `papers` and `references` tables covering all 20,000 papers.

## Acquisition method selection

Three standard interfaces exist for accessing arXiv metadata and sources. Choosing among them depends on whether the task requires repository-wide harvesting or targeted lookup over fixed ID ranges.

| Method | Interface | Scope in This Project | Reason for Choice or Exclusion |
| :--- | :--- | :--- | :--- |
| arXiv Atom API (`arxiv.py >= 4.0.0`) | HTTP XML endpoint (`id_list` batches) | Selected for metadata and version discovery | Direct lookup of assigned base IDs in chunks of 50 to 100 returns the latest version suffix (`vN`) in a few minutes without downloading repository-wide dumps. |
| OAI-PMH (`oaipmh.arxiv.org/oai`) | Bulk XML harvesting protocol | Not used | Optimized for date-window sweeps across all of arXiv; resumption tokens expire daily and cannot filter directly by arbitrary ID intervals. |
| Kaggle arXiv snapshot | Static JSON Lines file | Not used | Static mirror that can lag behind recent March through June 2025 revisions and omits native LaTeX source files. |
| `export.arxiv.org/src/{versioned_id}` | Direct HTTP archive endpoint | Selected for full-text LaTeX download | Supports fetching individual revisions (`v1`, `v2`, ...) directly on the dedicated export mirror, avoiding robot blocks on `arxiv.org`. |
| Amazon S3 / GCS bulk tarballs | Monthly multi-paper `.tar` bundles | Not used | Requester-pays S3 storage requires downloading multi-gigabyte monthly chunks containing thousands of unassigned papers. |
| Semantic Scholar Graph API | REST JSON endpoint | Selected for citation metadata | Supplies structured reference lists with `externalIds.ArXiv` mappings (including pre-2007 identifiers like `hep-th/9901001`) without parsing PDFs. |

## Workload allocation and assigned ID ranges

Each of the four team members collected 5,000 consecutive arXiv papers, totaling 20,000 papers across four months of 2025 submissions.

| Full Name | Student ID (MSSV) | Primary Modules | Assigned Month | Start ID | End ID | Volume | Range Type |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Nguyễn Đức Anh Khôi | 24120076 | `utils.py`, `downloader.py`, `performance.ipynb` | 2025-06 | `2506.05788` | `2506.10787` | 5,000 | Single month |
| Nguyễn Quang Phát | 24120117 | `crawler.py`, `implementation.md`, architecture | 2025-05 | `2505.10666` | `2505.15665` | 5,000 | Single month |
| Đoàn Ngọc Bảo | 24120168 | `discovery.py`, `references.py`, `aggregate.py` | 2025-03 to 2025-04 | `2503.21914` | `2504.02522` | 5,000 | Cross-month boundary |
| Trần Nguyễn Quốc Khánh | 24120192 | `extractor.py`, `statistics.ipynb`, CI/CD | 2025-03 | `2503.01914` | `2503.06913` | 5,000 | Single month |

Handling the cross-month slice (`2503.21914` through `2504.02522`) required special ID generation logic. Monthly sequence numbers on arXiv do not run up to `99999`; March 2025 ended well below `25000`. Naive numeric iteration from `2503.21914` to `2503.99999` would generate over 75,000 nonexistent identifiers and waste hours on HTTP 404 lookups. In `src/crawler.py`, `generate_cross_month_ids` requires an explicit `--start-month-max` boundary so generation stops cleanly at the last valid March ID before continuing from `2504.00001` through `2504.02522`.

## Local working directory organization

During crawling, each paper is stored in an isolated folder named by its base arXiv ID, while a single campaign-level checkpoint tracks finished publications:

```text
data/
├── checkpoint.txt              # One completed base arxiv_id per line (appended atomically)
├── 2505.10666/
│   ├── metadata.json           # Paper metadata and full versions list ["2505.10666v1", ...]
│   ├── references.json         # Complete Semantic Scholar reference list (100% retained locally)
│   ├── v1/
│   │   ├── .complete           # Stamp recording "SUCCESS|raw_bytes:<n>|extracted_bytes:<m>" or "PDF_ONLY|raw_bytes:0|extracted_bytes:0"
│   │   ├── main.tex            # Unmodified LaTeX source files (including subfolders)
│   │   └── references.bib
│   └── v2/
│       ├── .complete
│       └── main.tex
└── ...
```

Two storage conventions keep local collection clean and reproducible. First, `references.json` stores 100% of the references returned by Semantic Scholar, including non-arXiv journal articles and books; filtering down to rows with a non-null `ref_arxiv_id` happens later during table export in `src/aggregate.py` and `src/export_hf_tables.py`. Second, PDF-only versions still receive an empty version folder containing a `.complete` stamp marked `PDF_ONLY`, which prevents repeated re-downloads on resume and separates genuine source-less submissions from network failures.

## Dataset specifications

The Milestone 1 pipeline defines two canonical output tables that become part of the published six-table Hugging Face dataset.

### The `papers` table

Stores publication-level metadata and revision timestamps for all 20,000 papers:

| Field | Arrow / Logical Type | Constraint | Description |
| :--- | :--- | :--- | :--- |
| `arxiv_id` | `string` | Non-null, Primary Key | Base identifier without version suffix (e.g., `2505.10666`) |
| `title` | `string` | Text | Publication title with line breaks collapsed to single spaces |
| `authors` | `list<string>` | Array | Ordered list of author names from the arXiv Atom feed |
| `submission_date` | `string` | ISO 8601 Timestamp | Initial submission timestamp of `v1` (`paper.published.isoformat()`) |
| `revised_dates` | `list<string>` | Array | Revision timestamp list (`paper.updated.isoformat()` when distinct from initial submission) |
| `venue` | `string` | Nullable | Optional journal or conference reference (`journal_ref`) |

### The `references` table

Stores citation pairs where the cited publication carries a known arXiv identifier (`ref_arxiv_id` is non-null). Rows are deduplicated on `(arxiv_id, ref_arxiv_id)`, yielding 411,724 unique citation links across the 20,000-paper corpus.

| Field | Arrow / Logical Type | Constraint | Description |
| :--- | :--- | :--- | :--- |
| `arxiv_id` | `string` | Non-null, Foreign Key | Base arXiv ID of the citing paper |
| `ref_arxiv_id` | `string` | Non-null | arXiv ID of the cited paper (modern `YYMM.NNNNN` or legacy `archive/YYMMNNN` format) |
| `ref_title` | `string` | Text | Title of the cited paper from Semantic Scholar |
| `ref_authors` | `list<string>` | Array | Author names of the cited paper |
| `ref_submission_date` | `string` | Nullable Text | Publication date (`publicationDate`) or four-digit year string fallback |
| `ref_s2_id` | `string` | Nullable Text | Semantic Scholar `paperId` hash |

## Report structure

The remaining pages in this chapter cover the engineering design, dataset measurements, and runtime behavior:

1. [System Implementation](implementation.md): Module design, 3-stage Producer-Consumer concurrency, rate limiting, HTTP Range resumption, archive security, and edge-case recovery.
2. [Dataset Statistics](statistics.ipynb): Executable analysis of all 20,000 papers across extraction rates, version counts, author distributions, storage savings per version and per paper, cross-range comparisons, and citation coverage.
3. [Performance Benchmark](performance.ipynb): Controlled sequential versus parallel A/B benchmarking on Google Colab CPU, per-paper latency distributions, disk and memory profiles, and comparison against the distributed 20,000-paper crawl campaign.
