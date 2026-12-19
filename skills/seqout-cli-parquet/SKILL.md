---
name: seqout-cli-parquet
description: Use when someone wants to install or configure the local seqout CLI or Python/R clients, set up aria2c, normalize metadata locally with an LLM (--norm), script REST/Python/R workflows, or run offline whole-index DuckDB SQL queries over the seqout Parquet dump: "query all studies with >=10 samples in SQL", "install aria2c for faster GEO downloads", "normalize GSE123456 locally with ollama", "run seqout offline". Requires a local install of the seqout CLI or Python/R client.
author: Saket Lab
license: MIT
metadata:
  version: "0.1.0"
  category: bioinformatics
  tags: [seqout, cli, parquet, duckdb, sql, download, aria2c, offline]
---

# Use the seqout CLI, accelerated downloads and offline Parquet SQL

## Overview

Beyond the read-only MCP server, `seqout` provides a local Python CLI (`seqout`), Python library and R package that talk to two explicit backends: the live REST API (`https://seqout.org/api`, default) and a DuckDB Parquet dump (`https://seqout.org/data`). This skill covers choosing the right backend, installing and configuring the CLI and `aria2c`, running local LLM normalization (`--norm`), scripting Python/R helpers and running offline whole-index SQL queries. For exact function and CLI signatures, refer to `https://seqout.org/cli/llms.txt`.

## When to use

- Whole-index scans, custom aggregations or offline analysis via DuckDB SQL over Parquet (`unified_metadata` and archive tables).
- Installing the `seqout` CLI / Python / R clients, configuring `aria2c` or proxies, or running local LLM metadata normalization (`seqout --norm`).
- Exporting CLI tables or scripting multi-study workflows in Python or R (including `Dataset.sample_table`, REST-only helpers such as `search_facets()`, `tissue_microbes()` and `list_sample_values()`, and local post-processing such as `microbe_detections()`).

For interactive discovery without a local install, use the MCP skills starting with `seqout-find-datasets`. For sizing and planning raw downloads or sample sheets, use `seqout-download-prepare`. For reading counts matrices into AnnData or Seurat, use `seqout-load-counts`.

## Workflow

### 1. Pick the backend explicitly (never expect silent fallback)

Both Python (`connect(backend=...)`) and R (`SeqoutConnect(...)`) default to `api` (REST). Neither client switches backends silently because falling back to Parquet can turn a single lookup into a multi-GB scan.

| Need | Backend | Entry point |
|---|---|---|
| Live searches, `search_nl`, collections, Pentimento, `sample_search`, `search_facets`, ontology graph, `E-MTAB-*`/`E-GEAD-*` counts | `api` (REST, default) | `connect()`, `SeqoutConnect("api")`, `seqout ...` |
| Offline lookups, arbitrary SQL across the whole index, custom archive-overlap or multi-column aggregations | `parquet` (DuckDB) | `connect(backend="parquet")`, `SeqoutConnect("parquet")`, `seqout parquet ...`, or `--parquet [SRC]` on supported verbs |

REST-only methods raise an informative error on a Parquet client; `pq.tables()` / `Tables(con)` lists the tables available in the dump.

### 2. Run CLI discovery, table export and local normalization

Keep the exact CLI flag differences straight (see `https://seqout.org/cli/llms.txt` for every verb):

- **Search (REST-only, no `--parquet` flag):** `seqout search QUERY` supports `--nl`, `--single-cell`, `--long-read`, `--microbes found|none`, `--case-sensitive`, `--exact`/`--no-expand`, `--exclude-ontology`, `--assay`, `--assay-class` and `--sort`.
- **Verbs accepting `--parquet [SRC]`:** `show`, `pmid`, `author`, `download`, `convert` (requires `--to TARGET`) and the `x-to-y` shorthands (for example `srp-to-pmid`).
- **Save flags differ by verb:**
  - `metadata`, `enrichment` and `pentimento` write tables with `--save-to FILE` (`metadata ACC --enriched --pentimento` joins submitted, enriched and read-derived columns; library form is `sq.get(acc).sample_table` / `SeqoutGet(acc)$sample_table`).
  - `search`, `collection`, `similar` and `convert` write tables with `-o/--saveto FILE` (not `--save-to`).
  - On `fastqs` and `bams`, `-o/--out DIR` is a download directory, not a table file.
  - Export extras: `.xlsx` requires `seqout[excel]` and `.rds` requires `seqout[counts]` (plus R with the `seqout` package).
- **Local LLM normalization (top-level flag, not an option of `metadata`):** `seqout --norm ACC [--model ENGINE/MODEL --port --base-url]` runs `ollama`, `llamacpp` or `lmstudio` locally (default `ollama/hf.co/saketlab/seqoutlm-1B-GGUF`).
- **Python/R scripting helpers:**
  - REST-only: `search_facets()` / `SearchFacets()`, `list_sample_values()` / `ListSampleValues()`, `tissue_microbes()` / `TissueMicrobes()`, `single_cell_status()` / `ProjectSingleCellStatus()`, `single_cell_studies(data=...)` / `SingleCellStudies()`, and `sample_search(single_cell="assay"|"flag"|"either")` / `SampleSearch()`.
  - Local post-processing (not a REST call): `microbe_detections()` / `MicrobeDetections()` flattens an existing `sample_search` or `single_cell` result to one row per detection; `sample_frame()` builds a tidy sample table.

### 3. Configure `aria2c` and download behaviour

Use `seqout-download-prepare` to size a study and choose the download command first; use these local setup controls to accelerate transfers:

- **Install `aria2c`:** `seqout install-aria2c` (CLI), `seqout.install_aria2c()` (Python) or `InstallAria2c()` (R) fetches a pinned binary for Linux, macOS or Windows. Under `SEQOUT_DOWNLOADER=auto`, Python installs it on first download if missing; R installs only when `SEQOUT_INSTALL_ARIA2C=true` (CRAN policy).
- **Control downloader:** `SEQOUT_DOWNLOADER=auto|aria2c|axel|builtin`. Connections are capped at 8 (NCBI serves higher concurrency slower), and NCBI GEO downloads try FTP before HTTPS.
- **Verification and fallback:** Transfers resume across drops, verify published MD5 checksums on ENA copies (deleting and reporting mismatches; NCBI copies carry no MD5), try the anonymous AWS mirror → NCBI → ENA in `sra` mode, and refuse requester-pays `s3`/`gcs` buckets.

### 4. Query the Parquet dump with DuckDB SQL

- **CLI:** `seqout parquet download DIR [--files ...]`, `seqout parquet show [--samples|--experiments]`, `seqout parquet query "SELECT ..." [--csv] [-n N]`, `seqout parquet set-source ...`.
- **Python:** `pq = connect(backend="parquet")`, `pq.tables()`, `pq.execute_query(sql, params=None)`.
- **R:** `con <- SeqoutConnect("parquet")`, `RegisterTables(con)` (for `dplyr`/`dbplyr`), `Query("SELECT count(*) FROM unified_metadata WHERE n_samples >= 10", con = con)`, `CacheTable(table, con)`, `DownloadDump(con, dest_dir)`.

## Things to know

- R conventions: every R function has a `snake_case` alias, and `con` is the last argument so calls pipe (`"GSE151530" |> SeqoutGet()`), except connection-subject functions (`RegisterTables(con)`, `Tables(con)`, `DownloadDump(con, dest_dir)`).
- `case_sensitive` is a full-text filter and cannot be combined with `assay_l1`, `assay_l2` or `geo_*`.
- Environment variables: `SEQOUT_DOWNLOADER`, `SEQOUT_BASE_URL` (R custom deployment), `SEQOUT_PARQUET_SOURCE` (local or custom Parquet dump), and `SEQOUT_SOCKS_PROXY=host:port` (Python GEO FTP through SOCKS5, requires `seqout[socks]`).
- `seqout` Python requires Python 3.13+ (`uv tool install "seqout @ git+https://github.com/saketlab/seqout.git#subdirectory=python"`). R installs from r-universe (`https://saketlab.r-universe.dev`) or GitHub (`saketlab/seqout/R`).
- `longread_projects(is_single_cell=...)` / `LongreadProjects(is_single_cell = ...)` filters single-cell long-read studies locally (replaces the older `single_cell=` argument).
- `--microbes found|none` on `seqout search` screens up to the first 200 search hits with one request per study, so give it a narrow query.

## Example requests

- "Write a DuckDB SQL query over seqout Parquet to count human RNA-seq studies with at least 20 samples by country and year."
- "Normalize GSE297547 metadata locally using `seqout --norm` with ollama."
- "Install aria2c and configure seqout for resumable downloads behind a SOCKS proxy."
- "Flatten all HPV detections from a Python `sample_search` cohort into one row per detection."

## Explaining results

State clearly whether a workflow runs over the live REST API or offline Parquet, name the exact CLI flags or client calls used, and report download sizes and destination paths before running any transfer.

## Troubleshooting

- Method raises "REST-only" on a Parquet client: collections, Pentimento, `sample_search`, `search_nl`, `search_facets` and ontology graph endpoints do not exist in the Parquet dump; switch to the default `api` backend.
- Slow or truncated GEO HTTPS downloads: ensure FTP is not blocked or install `aria2c` with `seqout install-aria2c`; behind a proxy use `SEQOUT_SOCKS_PROXY`.
- `sample_search` rejects a filter name: both clients validate filter names locally (unlike raw REST, which ignores unknown keys); inspect valid keys with `list_sample_values()`.

## References

- Command line reference: https://seqout.org/cli/python/cli/
- Parquet backend guide: https://seqout.org/cli/python/parquet/
- Full client API reference (`llms.txt`): https://seqout.org/cli/llms.txt
