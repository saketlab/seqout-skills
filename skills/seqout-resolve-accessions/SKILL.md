---
name: seqout-resolve-accessions
description: Use when someone gives an accession (GSE, GSM, SRP, SRX, SRR, PRJNA, E-MTAB, E-GEAD, CRA, HRA, DRP, ...) and wants to know what it is, its title and abstract, its parent study, its equivalent in another archive, or its samples and runs. Converts GSE to SRP to PRJNA and back. Requires the seqout MCP server.
author: Saket Lab
license: MIT
metadata:
  version: "0.1.0"
  category: bioinformatics
  tags: [seqout, accession, geo, sra, bioproject, arrayexpress]
---

# Resolve and convert accessions with seqout

## Overview

One dataset often has several names: a GEO series (GSE), an SRA study (SRP), a BioProject (PRJNA) and sometimes an ArrayExpress, DDBJ or GSA entry. seqout classifies any accession, maps child records (samples, experiments, runs) to their parent study and lists cross-archive equivalents in one call.

## When to use

- "What is GSE123456?" or "what does SRR1234567 belong to?"
- "Which SRA project matches this GSE?" or the reverse.
- "Convert these twenty GSE numbers to SRP accessions."
- "List the samples, experiments or runs of this study."

## Workflow

### 1. Classify

Call `classify_accession` when the type is unclear. It matches accession patterns only and is cheap.

### 2. Route by accession type

| Accession | Meaning | Start with |
|---|---|---|
| GSE | GEO series | `get_project`, `get_geo_series_samples` |
| GSM | GEO sample | `get_sample_detail`, `convert_accession` for the parent GSE |
| SRP / ERP / DRP | Study | `get_project`, `get_study_experiments`, `get_study_samples`, `get_study_runs` |
| SRX / ERX / DRX | Experiment | `get_experiment`, `get_experiment_runs`, `get_sample_detail` |
| SRR / ERR / DRR | Run | `get_run_checksums`, `get_run` |
| SRS / ERS / DRS / SAM... | Sample or BioSample | `get_sample_detail`, `get_sample_experiments` |
| E-XXXX-NNN | ArrayExpress experiment | `get_project`, `get_geo_series_samples` |
| E-GEAD-N | DDBJ GEA expression archive | `get_project`, `get_geo_series_samples` |
| PRJNA / PRJEB / PRJDA / PRJCA | BioProject | `get_project` or `convert_accession` to resolve the study |
| SRA###### / ERA###### / DRA###### | Submission (a filing, not a study) | `resolve_submission_studies` |
| CRA / HRA | GSA study (China National Center for Bioinformation) | `get_project`, `get_study_runs` |
| CRX / HRX | GSA experiment | `get_experiment` |
| HRS | GSA sample | `get_sample_experiments` |

For a fast title and description only, call `get_project(accession, fields="summary")`.

### 3. Convert between archives and resolve parents

Use `convert_accession` for both single lookups (`accession`) and batch lists (`accessions`, up to 500 at once). It maps child accessions (`GSM`, `SRS`, `SRX`, `SRR`) and BioProjects (`PRJ*`) to their parent study and returns all known cross-archive mirrors (`GSE`, `SRP`/`ERP`/`DRP`, `PRJ*`, `E-XXXX-N`, `E-GEAD-N`, `CRA`/`HRA`).

- `exists: false` means the accession is absent from seqout. Never guess or invent a match.
- On `get_project`, `alias` holds the linked-accession list across archives, while `submitter_alias` holds the submitter's free-text alias (or null).

### 4. Report

State what the accession is, the parent project, the equivalents in other archives, and the counts of samples, experiments and runs when the user asked for them. Say which archive a count came from when two archives disagree.

## Things to know

- `get_study_experiments`, `get_study_samples` and `get_geo_series_samples` default to 50 rows in MCP and return `total`, `has_more` and `next_offset` for paging.
- `get_geo_series_samples` covers GEO series (`GSE`), ArrayExpress experiments (`E-XXXX-N`) and DDBJ GEA series (`E-GEAD-N`).
- DRP, DRX, DRS and DRR are DDBJ records and behave like their SRA counterparts. Their FASTQ links point at `ddbj.nig.ac.jp`.
- E-GEAD-N is DDBJ GEA, not ArrayExpress, despite the leading "E-". GEA holds no raw reads; sequencing entries link to a DRA study through `alias` in `get_project`, and microarray entries have no FASTQ.
- CRR and HRR (GSA) runs have no per-run tool. Read them from `get_study_runs` on their CRA/HRA study. GSA-Human (HRA, HRR, HRS) data is usually access-controlled.
- `get_study_runs` returns the first 500 runs plus `total_runs`, `paired_runs`, `single_runs` and `total_fastq_bytes`. For studies with more than 500 runs, page file entries through `get_study_download_manifest`.
- A GEO or ArrayExpress study has raw reads only when a linked SRA/ENA/DRA accession exists.

## Example requests

- "Which SRA project matches GSE123456?"
- "What is SRX1234567 and which study does it belong to?"
- "Convert these twenty GSE numbers to SRP accessions."
- "Which experiments belong to BioSample SAMN12345678?"

## Explaining results

Lead with a one-line identification (accession type, parent study, title and organism), then list equivalent archive accessions in a compact table. Flag access-controlled repositories (such as GSA-Human) and missing raw-read links clearly.

## Troubleshooting

- `exists: false` or 404: check the prefix and digits, then try `classify_accession`. A GSM or SRR may be too new to be indexed; `get_last_updated` shows index freshness per archive.
- No SRA link for a GSE: microarray and some processed-only series legitimately have none. Say so instead of guessing.
- For batch conversion from the command line or Python/R scripts, see `seqout-cli-parquet` (`seqout convert ACC --to srp` / `sq.convert()` / `ConvertAccessions()`).

## References

- Accession conventions: https://seqout.org/mcp
