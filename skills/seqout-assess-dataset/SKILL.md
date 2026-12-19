---
name: seqout-assess-dataset
description: Use when someone has a specific study (GSE, SRP, PRJNA, E-MTAB, E-GEAD, CRA, HRA, ...) and asks whether it is usable, what it contains, how good its metadata is, whether it is worth reanalyzing, or whether it has single-cell, long-read or microbial signal. Requires the seqout MCP server.
author: Saket Lab
license: MIT
metadata:
  version: "0.1.0"
  category: bioinformatics
  tags: [seqout, metadata, quality, reuse, enrichment]
---

# Assess a dataset with seqout

## Overview

Answer "can I reuse this study, and what should I watch for?" from seqout's three metadata layers: what the submitter wrote, what seqout normalized from it, and what seqout measured directly in the reads or processed matrices.

## When to use

- Before committing time to a public dataset.
- To check whether groups, replicates and batches can be recovered from the metadata.
- To compare two candidate studies.

## Workflow

### 1. Resolve the accession

Use `seqout-resolve-accessions` when the type is unclear. Child accessions (`GSM`, `SRS`, `SRX`, `SRR`) and BioProjects (`PRJ*`) resolve to their parent study through `convert_accession`.

### 2. Gather, in this order

1. `get_project`: title, abstract, organisms, dates, centre, linked `alias` list and `submitter_alias`. In MCP `include_neighbors` defaults to false, so call `get_project_similar` separately if you want neighbouring studies.
2. `get_project_cite` or the publication fields on `get_project`: is there a linked paper, and how often is it cited?
3. `get_metadata_rows`: the raw archive metadata (paginated, default 50 rows in MCP; works on project, experiment or run accessions). Check which `sample_attribute:*` columns are filled, whether groups and replicates are recoverable, and the layout, platform and instrument.
4. `get_enriched_metadata`: ontology-normalized tissue, cell type, disease and assay with UBERON/CL/MONDO/EFO IDs, `version` and `low_confidence_tags`. A 404 means the study has no enrichment, so continue with raw metadata.
5. `get_project_single_cell(accession, view="status")`, then `view="summary"` and `view="samples"`: only when the data looks single-cell or when checking read-derived Pentimento metrics. `view="status"` works for any study; `view="samples"` returns 404 if absent from Pentimento. Pass `all_rows=true` when checking full microbial provenance.
6. `get_project_longread_chemistry`: only for PacBio or Oxford Nanopore runs.
7. `convert_accession` and `get_supplementary_files`: confirm which raw reads exist (via a linked SRA/ENA/DRA study) and which processed files exist.
8. `get_project_similar`: neighbouring studies for context or replication candidates (accepts `GSE` or `SRP`/`ERP`/`DRP` studies; resolve BioProjects or child accessions first).

Skip steps that clearly do not apply.

### 3. Deliver a verdict

Summarize in five lines: what the study profiled, sample structure (groups, replicates, batches), data availability (raw and processed), metadata quality, and the specific caveats you found. End with a plain reusability judgment: ready to use, usable after cleaning (say what), or needs the original paper or authors.

When the user wants to inspect or verify the actual expression matrix (including gene-symbol repair or genetic sex verification from counts in R), point to `seqout-load-counts`.

## Things to know

- The archive text is what the submitter wrote. The enriched layer is a model-extracted normalization of that text and can be wrong. Report `version` when `get_enriched_metadata` falls back to `fast` (embedding-only) or `v1` (legacy), quote `low_confidence_tags` when present, and name the layer each claim came from.
- In read-derived calls, `null` or `measurable` false means unmeasured. An empty list (`[]`) means measured and nothing found. Only the empty list supports an absence call.
- For single-cell counts, `cells` is a matrix column count. When `unfiltered` is set the columns are barcodes, so do not sum them or report them as cells. Compare returned rows against `n_samples_detailed` and note when the sample list is truncated.
- In multiome studies, `RNA-Seq` and `ATAC-seq` appear as separate samples; `ssRNA-seq` is strand-specific bulk RNA-seq, not single-cell.
- Microbial flags and `detections` entries (`tier`: `high_breadth`, `low_breadth`, `trace`) are evidence, not a diagnosis. Default output includes non-background viral `trace` hits; see `seqout-microbe-signals`.
- Long-read `chemistry_confidence` is `exact` (BAM header), `declared` (ONT protocol text), `bucket` (inferred from the instrument model alone, labelled "estimated" in some views) or `unknown`. Report the tier next to the call.
- GSA-Human (`HRA`, `HRR`, `HRS`) data is usually access-controlled.

## Example requests

- "Is GSE123456 usable for a differential expression reanalysis?"
- "Does this study have raw FASTQs, or only a counts matrix?"
- "Compare these two candidate datasets and pick one."

## Explaining results

Lead with the verdict and what the samples are (tissue, condition, how many per group). Describe each caveat as what it could do to a conclusion. For technical readers, add the column list, platform and instrument, layout and the tool fields behind each claim.

## Troubleshooting

- `get_enriched_metadata` returns 404: the study is not enriched. Judge from `get_metadata_rows` and say so.
- Group labels missing from metadata rows: read the abstract and linked paper, and flag the design as unverified.
- Sample counts disagree between tools: report both and name the source of each.

## References

- seqout MCP documentation: https://seqout.org/mcp
