---
name: seqout-download-prepare
description: Use when someone wants to download or reanalyze data from a public study: FASTQs, SRA files, checksums, processed or supplementary files, a sample sheet, or an input list for nf-core/fetchngs. Produces a sized, verifiable retrieval plan and never starts a large download silently. Requires the seqout MCP server.
author: Saket Lab
license: MIT
metadata:
  version: "0.1.0"
  category: bioinformatics
  tags: [seqout, fastq, sra, download, checksums, fetchngs, aria2c]
---

# Prepare downloads with seqout

## Overview

Take an accession to a verified, ready-to-run retrieval plan: what to download, how large it is, how to check it, and how to describe the samples. The MCP server returns links, sizes, checksums and scripts as text; it downloads nothing itself. When the user wants counts matrices directly in AnnData or Seurat format rather than raw reads, hand off to `seqout-load-counts`.

## When to use

- "Get me the FASTQs for this study" or "download the count matrix".
- "Give me a sample sheet", "checksums" or an nf-core/fetchngs input.
- "How big is this study to download?"

## Workflow

### 1. Resolve to a study

Use `classify_accession`, then `convert_accession` (for child accessions `GSM`/`SRS`/`SRX`/`SRR` and BioProjects `PRJ*`) or `resolve_submission_studies` (for `SRA`/`ERA`/`DRA` submissions). Study-level download tools need `SRP`, `ERP`, `DRP` (or `CRA`/`HRA` for GSA).

### 2. Decide what is needed

- Raw reads: FASTQ files live at run level. A `GSE` or `E-MTAB` study has reads only through a linked SRA/ENA/DRA study (`convert_accession`, or `alias` on `get_project` for GEA). Say so when no link exists.
- Processed files (counts matrices, peaks, fragments): `get_supplementary_files`, and `download_supplementary_script` for a curl script. This is the only source for most microarray studies. To read GEO, ArrayExpress or GEA counts straight into Python or R, see `seqout-load-counts`.
- Original BAMs: `get_study_bams`.
- Metadata only: `get_metadata_rows` (raw archive rows) or `get_enriched_metadata` (ontology-normalized fields).

### 3. Size it first

Call `get_study_runs` and report `total_runs`, `paired_runs`, `single_runs` and `total_fastq_bytes`. State the total size before producing a script or download command, and ask first when it is large. For studies with more than 500 runs, page the full file list through `get_study_download_manifest` with `next_cursor`.

### 4. Produce the retrieval artifact

- To inspect or transform data, prefer the JSON tools (`get_study_download_manifest`, `get_run_checksums`, `get_metadata_rows`). Produce a script or plain accession list only when the user asks for one.
- Structured manifest: `get_study_download_manifest(study, mode="fastq")`, paged with `next_cursor` (default 50 entries per page in MCP). Each file carries `url`, `bytes`, `md5`, `run_accession` and `download_command`.
- Ready-to-run bash script: `download_study_script(study, mode)` with `mode` set to `fastq` (default), `sra` (tries the anonymous AWS mirror first, then NCBI, then ENA), `sra_lite` (smaller, binned lossy quality scores), `s3` or `gcs`.
- Single run: `get_run_checksums` (preferred over `get_run` for download verification).
- Interleaved paired runs: a `PAIRED` run with one FASTQ file (`fastq_is_interleaved=true`) is not a standard R1/R2 pair. Check `recommended_fastq_source`, `conversion_command` and `expected_fastq_paths` (using `sracha` split-files).
- Checksums: point to `md5` in the manifest and give a `md5sum -c` command for post-download verification. Published MD5 checksums cover ENA copies only; NCBI copies carry no MD5.
- Faster local CLI/client option: when the user has the `seqout` CLI or R/Python client installed locally, suggest `seqout download ACC --fastq|--sra|--sra-lite|--supplementary|--sample-supplementary` (or `DownloadRuns()` / `download_study_runs_data()`), which prefers FTP on NCBI GEO, resumes partial downloads, verifies published ENA MD5 checksums automatically and accelerates multi-connection transfers with `aria2c`. For installing the CLI or setting up `aria2c`, see `seqout-cli-parquet`.

### 5. Sample sheet and pipeline handoff

Build the sample sheet from `get_metadata_rows`, one row per run for SRA/ENA/GSA and one per sample for GEO, ArrayExpress and GEA (or use `seqout metadata ACC --enriched --pentimento --save-to samples.tsv` locally, or `sq.get(acc).sample_table` / `SeqoutGet(acc)$sample_table` in Python/R, to join submitted, enriched and read-derived columns in one table). Keep condition and replicate columns, and note which `sample_attribute:*` columns look usable as groups. For nf-core/fetchngs, supply a one-column list of run accessions. For nf-core/rnaseq and similar pipelines, map metadata columns to the pipeline's sample sheet fields and state your assumptions (strandedness is rarely recorded).

## Things to know

- Confirm free disk space and destination directory with the user before any download script or CLI download is run. Never start a large download silently.
- Published MD5 checksums only exist for ENA copies; NCBI SRA/GEO copies carry no MD5. In `sra` mode, the clients try the anonymous AWS mirror first, then NCBI, then ENA.
- GSA `CRR` and `HRR` runs have no per-run tool. Read them from `get_study_runs` on the `CRA`/`HRA` study. GSA-Human data is usually access-controlled and may have no public download links.
- DDBJ FASTQ links point at `ddbj.nig.ac.jp`.
- Requester-pays `s3` and `gcs` buckets require cloud credentials (the `seqout` Python/R download helpers refuse requester-pays buckets).
- Whole-search CSV exports and bulk multi-project metadata exports are REST/CLI/Parquet workflows rather than MCP tools (see `seqout-cli-parquet` or https://seqout.org/api-docs).

## Example requests

- "Which SRA project matches GSE123456? Give me a script that downloads its FASTQ files with checksums."
- "How big is PRJNA000000 in FASTQ, and is there a processed counts matrix instead?"
- "Make a sample sheet for this study with tissue, treatment, layout and FASTQ links."

## Explaining results

Explain FASTQ versus processed files in one line, recommend the smaller route that answers the question (often the processed matrix via `seqout-load-counts`), and give one copy-paste command block with the size stated. For technical readers, add the manifest, checksum command, sample sheet, fetchngs input and the layout and instrument fields the pipeline needs.

## Troubleshooting

- No FASTQ for a GEO study: check for a linked SRA study with `convert_accession`. Microarray studies legitimately have none.
- Only one FASTQ for a paired run: it is interleaved; follow `recommended_fastq_source` and `conversion_command` from step 4.
- Very large study: download a run subset, switch to `sra_lite` if binned quality scores are acceptable, or use the processed supplementary files.

## References

- nf-core/fetchngs: https://nf-co.re/fetchngs
- seqout CLI downloads: https://seqout.org/cli/python/cli/
