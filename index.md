# arXiv Data Science Project

## Overview

This report documents the Introduction to Data Science group project at VNUHCM University of Science (HCMUS). The project builds an end-to-end academic data pipeline over 20,000 arXiv publications from March through June 2025. Every paper goes through raw source collection, structural LaTeX parsing, citation standardization, and Parquet publication for downstream reference matching.

Each milestone feeds its outputs directly into the next stage:

```mermaid
flowchart LR
    A["arXiv API & export.arxiv.org/src"] --> B["Milestone 1: Crawler"]
    S["Semantic Scholar Graph API"] --> B
    B --> C["Raw LaTeX (.tex/.bib) + JSON metadata"]
    C --> D["Milestone 2: Parser & BibTeX Normalizer"]
    D --> E["5 Sharded Parquet Tables (250 papers/shard)"]
    E --> F["Milestone 3: Citation Matching Models"]
```

1. **Chapter 1: Milestone 1 (Data Crawling)** covers the multi-threaded acquisition pipeline across 20,000 papers (32,910 revisions), selective archive extraction that discards figure binaries while keeping native LaTeX untouched, Semantic Scholar citation crawling, corpus statistics, and runtime profiling on Google Colab CPU.
2. **Chapter 2: Milestone 2 (Parsing and Standardization)** covers recursive LaTeX source expansion, deterministic hierarchical document trees, cross-version content deduplication, bibliography extraction and canonical key alignment, sharded Parquet export with Zstd compression, and structural corpus analysis.

## Corpus and engineering summary

All five core tables produced across Milestones 1 and 2 are stored in flat, streaming-ready Parquet format (80 shards per table, 250 papers per shard) with Zstd compression and dictionary encoding on categorical columns.

| Metric | Measured Value | Scope |
| :--- | ---: | :--- |
| Target arXiv papers | 20,000 | Four member ranges (5,000 papers each) |
| Total paper versions crawled | 32,910 | Mean 1.65 versions per paper (max 26) |
| LaTeX versions extracted (M1) | 30,695 (93.3%) | Remaining 2,215 versions (6.7%) are PDF-only |
| Raw archive storage reduction (M1) | 92.3% | 141.40 GB raw archives down to 10.89 GB `.tex`/`.bib` (30,695 LaTeX versions) |
| Semantic Scholar citation coverage | 94.4% | 853,363 raw references; 411,724 unique arXiv references |
| LaTeX versions parsed into trees (M2) | 30,675 (99.93%) | Zero fatal parse exceptions across all 20,000 papers |
| Hierarchy edges before deduplication | 12,860,547 | Total structural nodes across all parsed versions |
| Unique elements after deduplication | 8,628,421 | 32.91% global reduction; 46.70% on multi-version papers |
| Deduplicated BibTeX entries | 812,394 | Extracted across 15,606 papers (99.73% with titles) |
| Combined M1 and M2 Parquet size | 766.01 MB | 22,733,086 rows compressed from 2,535.15 MB uncompressed |

## Project repositories and published datasets

The codebase lives in a single shared repository, while the documentation book is deployed automatically from its own repository via GitHub Actions (`jupyter-book build --html --execute`). Each team member also hosts their assigned 5,000-paper slice as a public Hugging Face dataset.

- Shared source code repository: [QuangPhat101/arXiv-Project](https://github.com/QuangPhat101/arXiv-Project)
- Live Jupyter Book site: [quangphat101.github.io/arXiv-Report](https://quangphat101.github.io/arXiv-Report/)
- Documentation repository: [QuangPhat101/arXiv-Report](https://github.com/QuangPhat101/arXiv-Report)

## Team members

| Full Name | Student ID (MSSV) | Assigned ID Range (5,000 papers) | Primary Modules | Published Hugging Face Dataset |
| :--- | :--- | :--- | :--- | :--- |
| Nguyễn Đức Anh Khôi | 24120076 | `2506.05788` to `2506.10787` | `utils.py`, `downloader.py`, `performance.ipynb` | [domi301205/arxiv-citation-matching-khoi](https://huggingface.co/datasets/domi301205/arxiv-citation-matching-khoi) |
| Nguyễn Quang Phát | 24120117 | `2505.10666` to `2505.15665` | `crawler.py`, `implementation.md`, architecture | [QuangPhat101/24120117](https://huggingface.co/datasets/QuangPhat101/24120117) |
| Đoàn Ngọc Bảo | 24120168 | `2503.21914` to `2504.02522` | `discovery.py`, `references.py`, `bibtex_parser.py`, `run_m2_pipeline.py` | [doanbao3003/arxiv-citation-matching-bao](https://huggingface.co/datasets/doanbao3003/arxiv-citation-matching-bao) |
| Trần Nguyễn Quốc Khánh | 24120192 | `2503.01914` to `2503.06913` | `extractor.py`, `parser.py`, `statistics.ipynb`, CI/CD | [KhanhTran1307/24120192](https://huggingface.co/datasets/KhanhTran1307/24120192) |

## Reproducibility and verification

Every chart and summary table in this book executes during compilation from checked-in CSV and JSON artifacts under `milestone1/data/` and `milestone2/data/`. The Python modules in `arXiv-Project/src/` are covered by unit and acceptance tests in `arXiv-Project/tests/` (rate-limiter spacing under concurrency, HTTP 404 and retry handling during downloads, Zip Slip and symlink filtering, LaTeX hierarchy parsing, cross-version BibTeX merging and collision disambiguation, and structured parse-error reporting). During Parquet export, `src/export_hf_tables.py` also enforces hierarchy foreign-key checks and exact Arrow schema validation before committing shards.
