# Implementation

## System architecture

The Milestone 1 crawler is split into eight Python modules under `Project/src/`, isolating network transport, archive parsing, rate limiting, checkpoint management, and runtime telemetry. Each component exposes a narrow contract so unit tests can mock external HTTP boundaries cleanly.

| Module | Lines | Core Entry Points | Responsibility |
| :--- | ---: | :--- | :--- |
| `src/crawler.py` | 1,265 | `run_sequential_pipeline`, `run_parallel_pipeline`, `crawl_single_paper`, `parse_arguments` | CLI parsing, ID range generation, two-tier checkpointing, sequential and 3-stage concurrent orchestration. |
| `src/discovery.py` | 248 | `discover_papers_batch`, `discover_paper`, `parse_version_count`, `generate_version_list` | Queries the arXiv Atom API via `arxiv.py >= 4.0.0`, resolves revision counts (`v1..vN`), and writes `metadata.json` atomically. |
| `src/downloader.py` | 155 | `download_source`, `get_source_url` | Streams raw archives from `export.arxiv.org/src/{versioned_id}` in 64 KiB chunks with `.part` buffering and HTTP 206 Range resume. |
| `src/extractor.py` | 139 | `extract_tex_bib`, `_extract_tar`, `is_latex_source_file`, `ExtractionResult` | Inspects magic bytes and tarball members, blocks path traversal (Zip Slip), extracts only `.tex` and `.bib`, and classifies `PDF_ONLY`. |
| `src/references.py` | 290 | `get_references`, `fetch_s2_paper_data`, `parse_references`, `save_references` | Queries Semantic Scholar Graph API, coordinates thread-wide HTTP 429 cooldowns with jittered backoff, and preserves legacy arXiv IDs. |
| `src/utils.py` | 213 | `RateLimiter`, `retry_with_backoff`, `setup_logger` | Monotonic thread-safe pacing (`arxiv_rate_limiter`, `s2_rate_limiter`), retry decorator for HTTP and stream errors, structured logging. |
| `src/profiler.py` | 281 | `CrawlerProfiler` (`start`, `stop`, `time_phase`, `record_paper`, `export_json`) | Samples process tree RSS memory and CPU utilization via `psutil` every 1.0 second, records per-phase timings, and exports JSON telemetry. |
| `src/aggregate.py` | 317 | `collect_paper_dirs`, `aggregate_dataset`, `export_tables` | Merges member folders without duplicates, builds `papers` and `references` tables, and emits summary statistics. |

## Pipeline architecture and execution flow

The crawler supports two execution modes from the same CLI: a single-threaded sequential mode (`--baseline`) used for controlled measurements, and a 3-stage Producer-Consumer pipeline (`--parallel` or `--n-workers > 1`) used for production crawling.

```mermaid
flowchart TB
    subgraph S1["Stage 1: Discovery Producer (1 thread)"]
        D1["Filter pending IDs lacking metadata.json"]
        D2["Batch query arXiv API (batch_size=100, chunk=50)"]
        D3["Build PaperDownloadJob(arxiv_id, metadata)"]
        D1 --> D2 --> D3
    end

    Q1[("download_queue\nBounded Queue (maxsize=20)")]

    subgraph S2["Stage 2: Download Workers Pool (N threads)"]
        W1["Dedicated requests.Session per thread"]
        W2["Acquire shared arxiv_rate_limiter.wait()"]
        W3["Stream export.arxiv.org/src/{vN} (.part + Range 206)"]
        W4["Build PaperProcessJob(archives, timings)"]
        W1 --> W2 --> W3 --> W4
    end

    Q2[("extract_s2_queue\nBounded Queue (maxsize=10)")]

    subgraph S3["Stage 3: Extract + S2 Workers Pool (M threads)"]
        E1["extract_tex_bib() -> v1/..vN/ + .complete stamp"]
        E2["Unlink temporary archive immediately"]
        E3["get_references() via Semantic Scholar API"]
        E4["Check success and no error -> append checkpoint.txt"]
        E1 --> E2 --> E3 --> E4
    end

    D3 --> Q1 --> W1
    W4 --> Q2 --> E1
```

### Stage-by-stage design

1. Stage 1 (Discovery producer, 1 thread): When `--resume` is active (the default), the producer scans disk first and keeps only IDs missing a valid `metadata.json`. Uncached papers are queried in batches (`--batch-size`, default 100 in `crawler.py`, subdivided into chunks of 50 IDs inside `discover_papers_batch` with `arxiv.Client(page_size=100, delay_seconds=3.5, num_retries=3)`). Batching shrinks discovery for 5,000 papers from over 4 hours of individual lookups down to roughly 6 minutes. For each resolved paper, the producer pushes a `PaperDownloadJob` into `download_queue` (bounded to 20 items). After queuing all pending targets, it pushes one `None` sentinel per download worker to trigger clean shutdown.
2. Stage 2 (Download workers pool, default 3 workers in `--parallel`, configurable via `--n-workers` or `--download-workers`): Each worker thread owns a persistent `requests.Session` for TCP connection reuse. Before every download, the thread calls `arxiv_rate_limiter.wait()` so request starts stay spaced even when multiple sockets are actively streaming large archives in parallel. Each revision streams into a temporary directory created under the output root (`arxiv_src_*`) with `timeout=60.0` and `allow_resume=True`. Once all missing versions of a paper finish (or an error aborts the paper), the worker pushes a `PaperProcessJob` into `extract_s2_queue` (bounded to 10 items).
3. Stage 3 (Extract and Semantic Scholar pool, default `min(download_workers, 4)`, configurable via `--s2-workers`): Workers pull `PaperProcessJob` items, extract `.tex` and `.bib` files directly into `v1/`, `v2/`, ..., and unlink each temporary archive inside a `finally` block so disk usage stays bounded. Each completed version receives an atomic `.complete` stamp recording `status|raw_bytes:<n>|extracted_bytes:<m>` (or `PDF_ONLY|raw_bytes:0|extracted_bytes:0` after HTTP 404). Once extraction finishes for every version, the worker queries `get_references` with `max_retries=10` and `use_jitter=True`. Under `state_lock`, papers that finish without error (`success and not error`) are appended to `checkpoint.txt`; telemetry is recorded under `profiler_lock`, and console status lines are synchronized via `print_lock`.

Bounding the two inter-stage queues (`maxsize=20` and `maxsize=10`) provides automatic backpressure. If Semantic Scholar slows down under rate limits, `extract_s2_queue` fills and pauses download workers before temporary tarballs can pile up in RAM or local disk.

### Two-tier checkpointing and idempotent resumption

Long-running crawls on ephemeral cloud VMs (such as Google Colab's 12-hour session limit) require crash recovery without redoing completed network requests. State persistence operates at two levels:

1. Version level (`vN/.complete`): `mark_version_completed` writes the status string to `.complete.tmp` and swaps it into place with `os.replace`. On restart, `is_version_completed` accepts either a `.complete` stamp (covering both `SUCCESS` and `PDF_ONLY`) or existing `.tex`/`.bib` files. A paper interrupted halfway through downloading `v4` of a 6-version submission skips `v1` through `v3` on the next run.
2. Paper level (`checkpoint.txt`): In sequential mode, `crawl_single_paper` returns `is_paper_complete(paper_dir)` before appending to `checkpoint.txt`, verifying three conditions: `metadata.json` parses as a dictionary with a non-empty `versions` list, `references.json` parses as a valid JSON list, and every version folder in `versions` passes `is_version_completed`. In parallel mode, Stage 3 appends to `checkpoint.txt` whenever a paper finishes without error, and on startup both `run_sequential_pipeline` and `run_parallel_pipeline` filter `pending_ids` by checking both `checkpoint.txt` membership and `is_paper_complete`, catching any partial or corrupted folder left behind by an earlier crash.

## Module-level implementation details

### Discovery and version resolution (`discovery.py`)

An `id_list` query to the arXiv Atom API returns the latest revision identifier (for example, `2505.10666v4`). `parse_version_count` extracts the trailing integer via `r"v(\d+)$"`, defaulting to `1` when no suffix is present, and `generate_version_list` expands it to `["2505.10666v1", ..., "2505.10666v4"]`. Each paper's metadata dictionary is written atomically through `save_metadata` (`metadata.json.tmp` followed by `os.replace`).

If a chunk encounters HTTP 429 or `Rate exceeded`, `discover_papers_batch` retries up to 4 times starting from a 15.0-second sleep that doubles on each attempt (1.5x multiplier for 5xx server errors), plus a 25.0-second cooldown before advancing to the next chunk if rate limiting persists.

### Streaming downloader and HTTP Range recovery (`downloader.py`)

All archive downloads target `https://export.arxiv.org/src/{versioned_id}` with a descriptive header (`ArxivCrawler/1.0 (HCMUS Data Science Project; mailto:contact@hcmus.edu.vn)`). Both the HTTP `GET` call and the `resp.iter_content(chunk_size=65536)` disk write loop live inside `_fetch_and_stream()`, which is decorated with `@retry_with_backoff(max_retries=5, initial_delay=3.0, backoff_factor=2.0)`. Wrapping the entire stream catches mid-transfer disconnects (`ChunkedEncodingError`, `IncompleteRead`, `Connection broken`) and retries them automatically.

Data streams first into `{dest}.part`. When `allow_resume=True` (parallel mode) and a stream breaks partway through a large tarball, the `.part` file stays on disk. On the next retry, `download_source` reads the partial size (`existing_bytes`) and sends `Range: bytes={existing_bytes}-`. If the server replies with HTTP 206 Partial Content, the file opens in append mode (`"ab"`); if the server replies with HTTP 200, it rewrites cleanly in `"wb"` mode. Once transfer finishes, `tmp_dest.replace(dest)` commits the file atomically. Under `--baseline` (`allow_resume=False`), interrupted `.part` files are deleted and restarted from byte 0.

```mermaid
sequenceDiagram
    participant W as Download Worker
    participant RL as arxiv_rate_limiter (3.5s)
    participant AX as export.arxiv.org/src
    participant FS as Local Disk (.part)

    W->>RL: wait()
    RL-->>W: slot granted
    W->>AX: GET /src/2506.06072v1
    AX-->>W: HTTP 200 (streaming 64 KiB chunks)
    W->>FS: write chunks -> 2506.06072v1.archive.part
    AX--xW: IncompleteRead at 22.4 MB
    Note over W,FS: allow_resume=True keeps partial file (22.4 MB)
    W->>W: backoff sleep (3.0s)
    W->>RL: wait()
    RL-->>W: slot granted
    W->>AX: GET /src/2506.06072v1 (Range: bytes=23488102-)
    AX-->>W: HTTP 206 Partial Content
    W->>FS: append remaining bytes (mode "ab")
    W->>FS: atomic replace(.part -> .archive)
```

### Selective archive extraction and security (`extractor.py`)

arXiv `/src/` responses arrive in several different formats. `extract_tex_bib` inspects each payload through four ordered checks:

1. Missing archive (`archive_path is None` after HTTP 404): creates an empty version folder and returns `ExtractionResult.PDF_ONLY`.
2. Multi-file tarball (`tarfile.is_tarfile(archive)`): checked before raw gzip because `.tar.gz` archives carry gzip magic bytes. `_extract_tar` iterates over every member with `tarfile.open(archive, "r:*")`, accepting only regular files (`member.isfile()`) whose lowercase suffix is in `LATEX_EXTENSIONS = {".tex", ".bib"}`. Symlinks, hardlinks, and device nodes are skipped unconditionally. Before writing any member, `(target / member.name).resolve().is_relative_to(root)` verifies that the destination cannot escape the target folder (preventing Zip Slip traversal). Subfolder paths inside the tarball are preserved so `\input{sections/intro}` references remain valid for Milestone 2. If a tarball contains zero `.tex` or `.bib` files (for example, only a compiled PDF and images), `_extract_tar` returns `ExtractionResult.PDF_ONLY`.
3. Single-file gzip (`magic.startswith(b"\x1f\x8b")`): decompresses via `gzip.open`. If the decompressed bytes begin with `%PDF-` or `%!PS`, it returns `PDF_ONLY`; otherwise it writes the raw bytes verbatim to `main.tex` without decoding or re-encoding, keeping every LaTeX command and original character encoding untouched.
4. Raw PDF or PostScript (`b"%PDF-"` or `b"%!PS"`): classified directly as `PDF_ONLY`. Any unrecognized or truncated archive returns `ExtractionResult.FAILED` so the paper stays pending for retry.

### Rate limiting, Semantic Scholar cooldowns, and concurrency control (`utils.py`, `references.py`)

Both external services enforce tight request quotas, so concurrency control centers on shared thread-safe primitives.

In `src/utils.py`, `RateLimiter` guards `last_request_time` with a `threading.Lock` and measures elapsed time using `time.monotonic()` (immune to wall-clock adjustments). When a thread calls `wait()`, it sleeps only for `min_interval - elapsed` if positive and updates the timestamp before releasing the lock. Two module-level singletons coordinate all threads: `arxiv_rate_limiter` starts at `min_interval = 3.5` seconds (giving a 0.5-second safety buffer above arXiv's 3-second guideline) and is shared across `discovery.py` and `downloader.py`; `s2_rate_limiter` starts at `min_interval = 3.0` seconds in `utils.py` and `crawler.py`, and `run_parallel_pipeline` adjusts it to `1.0` second when `--s2-api-key` is supplied or `2.5` seconds for unauthenticated traffic.

Semantic Scholar's Graph API (`fields = references.title,references.authors,references.year,references.publicationDate,references.venue,references.externalIds`) throttles aggressively under concurrent bursts. `fetch_s2_paper_data` maintains a process-wide `_s2_cooldown_until` timestamp protected by `_s2_lock`. Whenever any worker receives HTTP 429, it reads the `Retry-After` header and computes a backoff window:

- In parallel mode (`use_jitter=True`, `max_retries=10`), `base_cooldown` defaults to `2.0` seconds with an API key (`8.0` seconds without), scaled as `min(30.0, base_cooldown * (1.3 ** (attempt - 1)) + random.uniform(-0.5, 0.5))` with a `1.0`-second floor.
- In baseline mode (`use_jitter=False`, `max_retries=5`), fallback cooldown is fixed at `3.0` seconds with an API key or `30.0` seconds without.
- The shared `_s2_cooldown_until` advances via `max(_s2_cooldown_until, now + cooldown)` so sibling workers entering `fetch_s2_paper_data` pause automatically instead of hitting a throttled endpoint.

Error semantics for missing references stay strict: `fetch_s2_paper_data` returns `None` (saved as `[]` in `references.json`) strictly on HTTP 404, which indicates a genuinely unindexed recent paper. Exhausted 429, 5xx, or timeout retries raise `RuntimeError` so `crawler.py` leaves the paper out of `checkpoint.txt` for a later pass and never overwrites valid citations with an empty file.

### Runtime profiling (`profiler.py`)

`CrawlerProfiler` wraps the run when `--profile` or `--stats-file` is passed. A daemon thread (`_monitor_loop`) wakes every `1.0` second to sum RSS memory across the crawler process and any recursive child processes (`psutil.Process.memory_info().rss`) alongside CPU percentage. Context managers (`profiler.time_phase(name)`) accumulate thread-safe durations across five buckets (`discovery`, `download`, `extract`, `s2_references`, and `rate_limit_sleep`), while `record_paper` appends per-paper telemetry (`arxiv_id`, `duration_s`, `raw_bytes`, `extracted_bytes`, `status`, `ram_mb`, `phases_s`, and optional `error`) under `_records_lock`. On exit, `export_json` writes testbed hardware details, aggregate run counts, downsampled memory/CPU timelines (capped around 200 to 300 points), phase sums, categorized failure reasons, and the complete `paper_records` list.

## Tools and libraries

| Package | Role in Pipeline |
| :--- | :--- |
| `arxiv (>= 4.0.0)` | Communicates with the arXiv Atom API using the modern `arxiv.Client().results(search)` interface (replacing removed 2.x helpers). |
| `requests` | HTTP transport with per-thread `requests.Session` pooling, `stream=True` downloads, `Range` headers, and `x-api-key` authentication. |
| `tarfile`, `gzip` | Standard-library archive inspection and byte-exact selective decompression for `.tar.gz`, `.tar`, and single-file `.gz` payloads. |
| `threading`, `queue` | Producer-Consumer thread pools, bounded backpressure queues, and mutex synchronization across limiters, checkpoints, and telemetry. |
| `psutil` | Periodic RSS memory and CPU sampling for the process tree during benchmark runs. |
| `pandas`, `pyarrow` | Tabular aggregation and Parquet serialization in `src/aggregate.py` and analysis notebooks. |
| `unittest` / `pytest` | Automated verification suite in `Project/tests/` covering mocked pipelines, rate limiters, extractors, and downloaders. |

## Execution modes and benchmark instrumentation

The CLI accepts either `--month YYMM --start N --end M` or full dotted identifiers `--start 2506.06001 --end 2506.06100`:

```bash
# Production parallel crawl (example: May 2025 slice)
python -m src.crawler \
  --month 2505 --start 10666 --end 15665 \
  --output ./data --parallel --download-workers 3 --s2-workers 3 \
  --s2-api-key "$S2_API_KEY" --profile --stats-file stats_2505.json

# Controlled sequential baseline benchmark (100-paper evaluation window)
python -m src.crawler \
  --start 2506.06001 --end 2506.06100 \
  --output-dir data/benchmark_baseline --no-resume --baseline \
  --stats-file data/baseline_colab_stats.json
```

Primary CLI flags exposed in `parse_arguments`:

- `--parallel`: activates `run_parallel_pipeline` with default `n_workers = 3` download threads and `min(download_workers, 4)` S2/extraction threads.
- `--baseline`: forces `run_sequential_pipeline` with `n_workers = 1`, 30.0-second download timeout, disabled HTTP Range resumption (`allow_resume=False`), 5 Semantic Scholar retries without jitter, and an explicit 3.0-second inter-paper sleep.
- `--n-workers`, `--download-workers`, `--s2-workers`: configure stage thread counts independently for A/B experiments (such as `N=5` download workers and `4` S2 workers in the benchmark notebook).
- `--end-month`, `--start-month-max`, `--end-month-start`: enable cross-month ID generation without phantom IDs.
- `--no-resume`: forces a clean recrawl across the target window for repeatable benchmarking.
- `--profile`, `--stats-file` (`--profile-output`): activate `CrawlerProfiler` and serialize JSON metrics on exit.

### Automated test coverage

Unit tests in `Project/tests/` validate core crawler behavior offline using mocked HTTP responses and temporary directories:

- `tests/test_utils.py`: checks `RateLimiter` first-call pass-through and monotonic sleep spacing, `retry_with_backoff` status-code filtering and retry recovery or exhaustion, and `setup_logger` file output.
- `tests/test_downloader.py`: checks `get_source_url`, HTTP 200 streaming to disk, HTTP 404 returning `None`, HTTP 429 retry recovery, and HTTP 503 exhaustion raising `RuntimeError`.
- `tests/test_extractor.py`: checks multi-file tarball filtering (`.tex`/`.bib` only, preserving subfolders), single-file gzip writing to `main.tex`, raw and gzipped `%PDF-` payloads and tarballs without LaTeX returning `PDF_ONLY`, corrupt archives returning `FAILED`, and rejection of Zip Slip (`../`, absolute paths) and symlinks.
- `tests/test_parallel_crawler.py`: checks CLI parsing for dotted IDs and `--parallel`, multi-thread `RateLimiter` spacing under contention, end-to-end 3-stage pipeline execution with profiler and `checkpoint.txt` output, and per-paper failure isolation.

## Edge cases and failure recovery

Across all 20,000 papers (32,910 versions) collected across the four member slices, the crawler encountered several archive anomalies and API faults. The table below maps each condition to its code-level strategy and observed frequency across the corpus (with sample-specific figures noted where detailed logs came from the 5,000-paper `2503` audit or the 20,000-paper benchmark campaign).

| Edge Case | Handling Strategy in Code | Observed Frequency |
| :--- | :--- | :--- |
| PDF-only submission (HTTP 404 on `/src/` or no `.tex`/`.bib` in archive) | `download_source` returns `None` on HTTP 404; `extract_tex_bib` also returns `PDF_ONLY` for raw `%PDF-`/`%!PS` payloads and tarballs lacking `.tex`/`.bib`. Empty version directory gets a `.complete` stamp. | 2,215 versions (6.7% of 32,910); 1,517 whole papers across 20,000 (plus 182 mixed papers) |
| Single-file gzip archive (standalone `.tex`, not a tarball) | Detected via gzip magic bytes (`\x1f\x8b`) after `tarfile.is_tarfile` returns `False`; decompressed raw bytes written verbatim to `main.tex`. | 816 versions in the 5,000-paper `2503` validation slice (9.9% of versions) |
| Path traversal (Zip Slip), symlinks, or device nodes inside tarballs | `_extract_tar` skips non-regular members (`not member.isfile()`) and verifies `dest.resolve().is_relative_to(root)`. | 0 malicious escapes written across 32,910 versions |
| Heavily revised papers (`v1` through `vN`) | `parse_version_count` detects the latest suffix from Atom metadata; every revision is downloaded into separate `v1/`, `v2/`, ... folders. | 8,597 multi-version papers (43.0% of 20,000); maximum 26 versions (`2503.05136`) |
| Paper not yet indexed on Semantic Scholar (HTTP 404) | `fetch_s2_paper_data` returns `None` only on explicit HTTP 404; `references.json` stores `[]` so the paper completes normally. | 1,121 papers (5.6% of 20,000) have 0 references |
| Reference lists exceeding 1,000 citations | Semantic Scholar returns at most 1,000 references per single-paper query; stored cleanly as returned. | 2 papers (`2503.05749` and `2504.01669`) hit exactly 1,000 references |
| Pre-2007 legacy arXiv citation IDs (e.g., `hep-th/9901001`) | `parse_references` retains `externalIds.ArXiv` strings unmodified without enforcing modern numeric regexes. | Preserved verbatim in `references.json` and the `references` table |
| Semantic Scholar rate limiting (HTTP 429) | Shared `_s2_cooldown_until` lock plus exponential backoff with jitter (`max_retries=10` in parallel mode); never writes empty `[]` on exhaustion. | 22,238 HTTP 429 events across the 4-VM 20k benchmark campaign, all retried; 0 failures in parallel 100-paper run |
| Mid-stream network disconnects (`IncompleteRead`, `ChunkedEncodingError`) | Entire stream loop runs inside `@retry_with_backoff`; parallel mode keeps `.part` bytes and sends `Range: bytes={offset}-` for HTTP 206 resume. | 466 HTTP 206 Partial Content resumes across the 4-VM 20k campaign; 0 download failures in the 100-paper Colab benchmarks |
| Cross-month sequence gaps | `generate_cross_month_ids` enforces `--start-month-max` before rolling over to `end_month_start=1`. | Applied cleanly to `2503.21914` through `2504.02522` (5,000 valid papers) |
| Process or Colab session interruption | Two-tier resumption checks both `checkpoint.txt` and `is_paper_complete` (including per-version `.complete` stamps). | Recovered multi-session crawls without duplicate work |

### Storage savings from selective extraction

Across all 30,695 extracted LaTeX versions in the 20,000-paper corpus, raw source archives totaled 141.40 GB (mean 4.61 MB per version). Retaining only `.tex` and `.bib` files reduces extracted storage to 10.89 GB (mean 0.355 MB per version), a 92.3% reduction. Original LaTeX files are copied byte-for-byte with `\includegraphics` lines and `figure` blocks preserved so Milestone 2 can recover figure positions and captions without carrying image binaries.
