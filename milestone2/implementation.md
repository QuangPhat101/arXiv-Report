# Implementation

## System architecture

The Milestone 2 parsing and export layer consists of four Python modules under `Project/src/`. Parsing runs independently per paper directory so all revisions of a publication are reconciled together inside one worker process before writing to sharded Parquet files.

| Module | Lines | Core Entry Points | Responsibility |
| :--- | ---: | :--- | :--- |
| `src/parser.py` | 258 | `find_main_tex`, `expand_inputs`, `clean_text`, `normalize_math`, `canonical_cites`, `split_sentences`, `make_id`, `parse_version` | Locates the main TeX entry point, expands includes safely, strips non-semantic markup, builds the element tree, and computes deterministic content IDs. |
| `src/bibtex_parser.py` | 450 | `parse_bib_file`, `parse_bibitems`, `parse_version_bibtex`, `reference_identity`, `reference_match_score`, `build_cross_version_citation_map` | Extracts citations from `.bib`, `\bibitem`, and `.bbl` files; aligns keys across revisions; merges incomplete fields; logs bibliography issues. |
| `src/run_m2_pipeline.py` | 261 | `process_single_paper`, `run_pipeline` | Runs the two-pass per-paper workflow (bibliography alignment first, then tree parsing with rewritten `\cite` keys) across a `ProcessPoolExecutor`. |
| `src/export_hf_tables.py` | 151 | `append_paper`, `export_tables`, `main` | Enforces strict Arrow schemas and foreign-key invariants, writes 250-paper Zstd Parquet shards atomically, and generates `audit.json` and `citation_key_changes.parquet`. |

## Two-pass per-paper execution flow

Cross-version citation keys must be resolved **before** parsing document text into `elements`. If `v1` writes `\cite{vaswani2017}` and `v2` renames the same reference to `\cite{attention17}`, rewriting both to a single canonical key before computing `make_id` ensures the sentence hashes to the exact same `element_id` and deduplicates cleanly across revisions.

```mermaid
flowchart TB
    IN["Paper folder (metadata.json, references.json, v1/..vN/)"]

    subgraph P1["Pass 1: Bibliography Extraction & Alignment"]
        B1["load_version_tex(vN): find_main_tex + expand_inputs"]
        B2["parse_version_bibtex(): declared .bib + thebibliography + .bbl"]
        B3["build_cross_version_citation_map(): identity scoring & key merge"]
        B4["fill_reference_fields(): union fields into deduplicated bibtex rows"]
        B1 --> B2 --> B3 --> B4
    end

    subgraph P2["Pass 2: Normalized Tree Parsing & Deduplication"]
        T1["extract_body() + strip bibliography blocks + canonical_cites(cite_map)"]
        T2["Section stack (chapter/section/subsection/subsubsection)"]
        T3["Extract floats (figure/table), lists (itemize/item), math (equation), prose (sentence)"]
        T4["make_id(arxiv_id, kind, content) -> deduplicated elements + versioned hierarchy"]
        T1 --> T2 --> T3 --> T4
    end

    subgraph P3["Pass 3: Validation & Sharded Parquet Export"]
        E1["append_paper(): verify every hierarchy edge exists in elements"]
        E2["Batch 250 papers -> PyArrow Table (dictionary + Zstd)"]
        E3["Verify written Parquet schema -> atomic rename + audit.json"]
        E1 --> E2 --> E3
    end

    IN --> B1
    B4 --> T1
    T4 --> E1
```

## LaTeX source resolution and tree parsing (`parser.py`)

### Entry-point detection and safe include expansion

arXiv source folders frequently contain multiple `.tex` files: supplementary material, journal templates, response letters, or split chapter files. `find_main_tex(vdir)` resolves the true manuscript without relying on filename guesses like `main.tex`:

1. It iterates recursively over `sorted(vdir.rglob("*.tex"))`, verifying `p.resolve().is_relative_to(vdir)` to block symlink escapes.
2. Each candidate is read with `read_source_text` (trying `utf-8-sig` first, then falling back to `cp1252` with `errors="replace"` so legacy accented characters never crash parsing) and stripped of comments via `strip_comments` (`r"((?:^|[^\\\r\n])(?:\\\\)*)%[^\r\n]*"`, which preserves escaped `\%` signs and `\\` line breaks).
3. Any file mentioning `\documentclass`, `\begin{document}`, or `\end{document}` is expanded via `expand_inputs`. The file whose expanded text contains the longest `\begin{document}...\end{document}` body (`BODY_RE`) wins.

`expand_inputs(path, root, seen, source_root)` recursively replaces `\input`, `\include`, and `\subfile` directives (`INPUT_RE`, using a negative lookahead `(?![a-zA-Z])` so commands like `\includegraphics` or `\inputencoding` stay untouched). Circular includes are broken by tracking active files in a `seen` set (removed on return so shared legitimate macros can still be included in sibling sections). Absolute paths (`Path(name).anchor`) and directory escapes outside `source_root` are rejected silently. For `\subfile{...}` inclusions, the standalone preamble is stripped with `extract_body`, while `\input{*.bbl}` commands stay intact (`BIB_INPUT_RE`) for downstream bibliography diagnostics.

### Text cleaning, math canonicalization, and sentence splitting

To raise cross-version deduplication without distorting technical meaning, `parser.py` normalizes surface formatting before hashing:

- `clean_text` unwraps styling wrappers (`\textbf`, `\textit`, `\textsl`, `\textsc`, `\textrm`, `\textsf`, `\textnormal`, `\emph`, `\underline`, and legacy `{\bf ...}` / `{\em ...}` blocks) in a `while` loop until convergence, handling nested formatting like `\textbf{\emph{x}}`. Layout-only spacing commands (`\noindent`, `\centering`, `\smallskip`, `\vspace{...}`, `\\[...]`) and non-breaking spaces (`~`) collapse to single spaces.
- `normalize_math` recognizes standard display math environments (`equation`, `align`, `gather`, `multline`, `eqnarray`, `displaymath`, starred or unstarred, plus `\[...\]` and `$$...$$`, while `(?<!\\)\\\[` avoids matching `\\[2pt]` table spacing). Inside each formula body, `\label{...}`, `\nonumber`, and `\notag` are removed, and whitespace is stripped except for the single space TeX requires between a control word and an immediately following letter (such as `\alpha x`). Because `\[x=y\]` in `v1` and `\begin{equation} x = y \label{eq:1} \end{equation}` in `v2` both normalize to `x=y`, they hash to the exact same `equation` element.
- `split_sentences` and `is_prose` protect structured spans before splitting on sentence boundaries (`(?<=[.!?])\s+(?=[A-Z\\\x00])`). `PROTECT_RE` temporarily replaces inline/display math, `\url{...}`, HTTP URLs, `\ref`/`\eqref`/`\label` macros, and `\cite*` commands with `\x00{index}\x00` sentinels, while common academic abbreviations (`Fig.`, `Figs.`, `Eq.`, `Eqs.`, `Sec.`, `Tab.`, `et al.`, `i.e.`, `e.g.`, `vs.`, `etc.`, `cf.`, `resp.`, `Ref.`) have their periods masked with `\x01`. After splitting and restoring tokens, `is_prose` strips remaining LaTeX commands (`CMD_RE`) and requires at least three alphabetic words of length >= 2, filtering out stray punctuation, orphan macros, and layout noise.

### Hierarchical structure and content-addressed IDs

`parse_version` strips bibliography commands (`BIB_RE`), applies `canonical_cites(body, cite_map)`, and creates a root node `('document', arxiv_id, arxiv_id)`. It splits the document body on `SEC_RE` (`\chapter`, `\section`, `\subsection`, `\subsubsection`) and maintains a monotonic depth stack (`LEVEL = {'chapter': 1, 'section': 2, 'subsection': 3, 'subsubsection': 4}`) so each heading attaches to the nearest enclosing higher-level node. Sections titled `References`, `Reference`, or `Bibliography` (`BIB_TITLES`) and any nested subsections under them are skipped so reference lists do not pollute prose elements (while Acknowledgments and appendices remain intact).

Inside each section body, `add_text` extracts elements in four ordered steps:

1. Floats matching `FLOAT_RE` (`figure`, `table`, starred or unstarred) are stored verbatim as `figure` or `table` nodes attached to the current parent.
2. Top-level lists (`itemize`, `enumerate`, `description`) are parsed with a balanced nesting counter (`split_lists`, `split_items`). Each list becomes an `itemize` node with child `item` nodes, and each item recurses through `add_text` so sentences or equations inside bullet points stay nested under their `item`. Unclosed list blocks fall back to plain text instead of being dropped.
3. Display math blocks become placeholder tokens splitting surrounding prose into paragraphs (matching visual PDF breaks) and emit `equation` nodes.
4. Remaining paragraphs are cleaned, segmented into prose sentences, and emitted as `sentence` nodes.

Every node receives a deterministic ID via `make_id`:

```python
def make_id(arxiv_id, kind, content):
    return f"{arxiv_id}#{hashlib.sha1(f'{kind}|{content}'.encode()).hexdigest()[:12]}"
```

Because `elements` is keyed by `element_id` across all versions of a paper, any unchanged sentence, equation, heading, float, or list item is stored once in `elements` while every version that contains it records a lightweight `(arxiv_id, version, element_id, parent_id)` row in `hierarchy`.

## Bibliography extraction and cross-version alignment (`bibtex_parser.py`)

### Dual-source parsing and cited-key scoping

Academic LaTeX submissions store bibliographies in three ways: standalone `.bib` files, inline `\begin{thebibliography}` blocks inside `.tex`, or compiled `.bbl` files. `parse_version_bibtex` handles all three while skipping uncited entries from large personal `.bib` libraries:

1. Collect cited keys: scans the document body with `CITE_RE` (supporting `\cite`, `\citet`, `\citep`, `\citeauthor`, `\autocite`, `\parencite`, `\textcite`, `\footcite`, `\nocite`, and optional bracket arguments) to build the `wanted` set. If `\nocite{*}` is present, `wildcard = True` unlocks all entries in declared `.bib` resources.
2. Resolve declared `.bib` resources: parses `\bibliography{...}` and `\addbibresource{...}` paths (expanding `\jobname` to `main.stem` and checking both `main.parent` and `vdir`). `parse_bib_file` expands `@string{...}` / `@string(...)` abbreviations, ignores `@comment`/`@preamble`, parses `author` strings split on `and` (reordering `Last, First` to `First Last` and dropping `others`), and extracts `title`, `year`, `doi`, `journal`/`booktitle`/`venue`, `url`/`howpublished`, plus internal matching helpers `_arxiv_id` (from `ARXIV_LINK` or `eprint`) and `_locator = (journal, volume, pages)`.
3. Parse inline `\bibitem` and `<main>.bbl`: `parse_bibitems` splits `\begin{thebibliography}` blocks on `\bibitem`, extracting DOIs, URLs, years (stripping arXiv IDs and DOIs first so digits inside identifiers are not misread as years, with fallback to `2000 + YY` from `arXiv:YYMM.NNNNN`), titles (`\emph`/`\textit`, LaTeX quotes, or period-delimited fallback), and authors. Fields from `\bibitem` supplement existing `.bib` records via `fill_reference_fields` without overwriting richer `.bib` metadata.
4. Undeclared `.bib` recovery and issue logging: if cited keys remain unresolved, `parse_version_bibtex` searches remaining `.bib` files in `vdir` only for those missing keys and logs structured diagnostics (`missing_bib_resources`, `unresolved_citation_keys`, `missing_bbl_inputs`, `citation_keys_from_undeclared_bib`, `wildcard_without_resolved_bib`, `no_recognized_citation_keys`, `no_main_tex`).

### Cross-version entity reconciliation and collision safety

Authors frequently rename citation keys between revisions (for example, renumbering `ref16` in `v1` to `ref5` in `v2`) or reuse an old key for a completely different citation. `build_cross_version_citation_map` resolves entries in ascending version order using inverted signature buckets (`key`, `doi`, `arxiv`, `title`, `locator`) and `reference_match_score(left, right, same_key)`:

- Score 0 (hard rejection): conflicting DOIs, conflicting arXiv IDs, conflicting titles or URLs, incompatible `(journal, volume, pages)` locators within the same journal, non-subset author sets, or differing years (with one deliberate exception: a `preprint_revision` keeping the same key, exact title, and exact authors when moving between arXiv preprint and published journal venue).
- Score 2 (strong match): identical DOI, identical arXiv ID, or identical `(journal, volume, pages)` locator combined with an exact normalized title match.
- Score 1 (standard match): same citation key with no conflicting fields, or exact normalized title combined with compatible author lists or matching URLs.

When a unique highest-scoring canonical candidate exists (`len(best) == 1`), the new version's key maps to that canonical key and enriches any missing fields via `fill_reference_fields`. If a version reuses an existing key for a conflicting reference, `build_cross_version_citation_map` mints a collision-free key `{key}__v{version}` (appending `_2`, `_3`, ... if needed) so distinct citations never merge silently. Across the 20,000-paper corpus, `citation_key_changes.parquet` records 41,873 version-key rows across 4,210 papers: 25,393 rewritten entries (10,164 mapped to an existing canonical key and 15,229 colliding keys disambiguated with `__vN` suffixes) alongside 16,480 unchanged baseline-version rows for those same keys.

## Multi-process sharded export and integrity checks (`run_m2_pipeline.py`, `export_hf_tables.py`)

`export_hf_tables.py` orchestrates production dataset builds for Hugging Face across multiple member folders in four steps:

1. Deduplicated paper discovery: `collect_paper_dirs` scans input directories and maps each unique `arxiv_id` with a valid `metadata.json` to a single folder path.
2. Parallel per-paper processing: papers are dispatched in batches of `PAPERS_PER_SHARD = 250` across a `ProcessPoolExecutor` (`--workers`, default `min(8, os.cpu_count())`), keeping peak memory proportional to one 250-paper shard instead of holding all 20,000 papers in RAM simultaneously.
3. Strict pre-write validation (`append_paper`): before appending any paper to the current shard buffer, the exporter asserts that `metadata` exists and matches `arxiv_id`, deduplicates `references` on `ref_arxiv_id`, verifies that every `(arxiv_id, version, element_id, parent_id)` edge in `hierarchy` points to an `element_id` in `elements` (with `parent_id` either equal to `arxiv_id` or present in `elements`), and checks that every `citation_key` in `bibtex` is non-empty and unique within the paper. Any violation aborts the build with `ValueError`.
4. Compact Arrow serialization and atomic commit: each 250-paper shard is converted to a typed `pyarrow.Table` using `pa.dictionary(pa.int32(), pa.string())` for `elements.kind` and `bibtex.entry_type`, then written with `compression="zstd"`. Immediately after writing, `pq.read_schema(shard).equals(schema)` confirms zero schema drift. All shards, `citation_key_changes.parquet`, and `audit.json` are staged inside a `TemporaryDirectory` next to the target path and committed atomically via `staging.rename(output_dir)` only after every shard passes validation.

## Verification and acceptance tests

Milestone 2 behavior is covered by three automated test modules under `Project/tests/`:

- `tests/test_parser.py`: checks protected sentence splitting (abbreviations, decimals, inline math, URLs), `is_prose` filtering, braced and braceless `\input` plus `\subfile` expansion, longest-body `find_main_tex` ignoring macro `\end{document}`, nested `enumerate`/`itemize`/`item` trees, skipping `References` sections while keeping `\appendix`, `\cite` key rewriting via `cite_map`, and empty output for PDF-only versions.
- `tests/test_bibtex_parser.py`: checks `clean_latex_markup`, `@String` expansion, `Last, First` author parsing (`others` dropped), `\bibitem` extraction with arXiv and DOI year handling, and `build_cross_version_citation_map` (title and author join, arXiv URL/DOI join, title-only non-merge, preprint-to-published updates under the same key, volume/pages locators resolving author typos, and abbreviated journal names).
- `tests/m2_acceptance.py`: end-to-end tests verifying bibliography exclusion while keeping Acknowledgments, `itemize`/`item`/`sentence` nesting, identical hashing of `\textbf` and `\[...\]` versus `\begin{equation}`, cross-version BibTeX field unioning, `\cite` rewriting to canonical keys, separating distinct works with identical titles (Sora versus Open-Sora, Dubins-Spanier versus Stromquist), declared-bibliography cited-key scoping and `\nocite{*}`, generated `.bbl` parsing with issue logging (`missing_bib_resources`, `missing_bbl_inputs`, `unresolved_citation_keys`), collision disambiguation (`__v2_2`), structured parse-error reporting, and empty-version coverage records.
