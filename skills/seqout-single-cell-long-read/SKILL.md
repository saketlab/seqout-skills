---
name: seqout-single-cell-long-read
description: Use when someone wants single-cell, spatial transcriptomics, long-read (PacBio, Oxford Nanopore) or single-cell perturbation public data, or wants to know how good it is: "human lung 10x 5' studies with raw FASTQ and cell counts", "Visium or Xenium spatial datasets of mouse brain", "Nanopore direct RNA in Arabidopsis", "median UMI per cell by year and chemistry", "Perturb-seq studies", "CRISPR knockout screens with a matrix", "single-cell drug perturbation studies with a control arm". Requires the seqout MCP server.
author: Saket Lab
license: MIT
metadata:
  version: "0.1.0"
  category: bioinformatics
  tags: [seqout, single-cell, spatial, long-read, nanopore, pacbio, 10x, qc, perturbation, crispr]
---

# Single-cell, spatial, long-read and perturbation data with seqout

## Overview

seqout labels single-cell studies from three independent kinds of evidence: a parsed cell-by-gene matrix, a barcode-whitelist hit in the reads, and a read-length structure typical of single-cell chemistry. It also curates dedicated collections for spatial transcriptomics, long-read (PacBio and Oxford Nanopore) studies and rule-detected single-cell genetic or chemical perturbations. This skill finds those studies and describes their quality.

## When to use

- Planning an atlas or benchmark: which studies, which chemistry, how many cells, is raw data available?
- Checking one study's single-cell quality or long-read chemistry.
- Finding spatial transcriptomics datasets (Visium, Xenium, MERFISH, CosMx, GeoMx DSP).
- Finding PacBio or Nanopore data by organism, assay or instrument.
- Finding Perturb-seq, CRISPR screen or drug-perturbation single-cell studies, or judging how confident a perturbation call is.

## Workflow: single cell

1. Orient with `get_single_cell_overview` or `get_collection_overview(collection="singlecell")` (returns both `summary` totals and valid `facets` in one call). Call `get_collection_overview` before filtering.
2. `get_singlecell_projects` returns one row per study filtered by chemistry, organism, tissue, cell/nucleus, modality, assay, year, matrix/FASTQ/SRA availability, long-read flag and text-detected `perturbation_method`. `total` is the filtered study count.
3. For one study, use `get_project_single_cell` with `view`:
   - `view="status"`: checks single-cell classification and evidence (works for any study).
   - `view="summary"`: study-level totals (cells, read-derived scan and microbe summary).
   - `view="samples"` (default): per-sample cell and gene counts, `sc_stats`, read-derived species/sex/assay calls, long-read chemistry and microbial detections (default 50 rows in MCP; page with `limit`/`offset` and compare against `n_samples_detailed`).
4. `list_single_cell_studies` selects studies by evidence strength (`min_evidence` 1 to 3, optional `require_matrix`).
5. Quality trends: `get_sc_quality` gives the 25th, 50th and 75th percentile of per-matrix median UMI counts (`ncount`) and detected genes (`nfeature`) by release year and technology (10x 3' and 5' split).

To get samples instead of studies, use `search_enriched_samples` with `has_matrix` or `single_cell_only` (see `seqout-build-cohort`). To load single-cell, multimodal, spatial or scATAC matrices directly into AnnData or Seurat, see `seqout-load-counts`.

## Workflow: spatial transcriptomics

1. Call `get_collection_overview(collection="spatial")` for corpus totals and valid filter values (`platform`, `resolution`, `technology`, organism, tissue, year).
2. Call `get_spatial_projects` to list matching spatial studies (Visium, Xenium, MERFISH, CosMx, GeoMx DSP and others).
3. Treat `platforms` carefully: it is text-mined from the study description and is frequently null, and a platform mention does not prove the study generated data on that platform (for example, benchmarking or comparison papers).
4. `resolution` (`single-cell`, `spot`, or `roi` for GeoMx DSP) pairs with `technology` (`imaging`, `sequencing`, `hybrid`).

## Workflow: perturbation

Single-cell studies with genetic or chemical perturbation evidence form a dedicated, rule-based collection ranked by confidence (excluding germline knockouts, transgenics and dox/tamoxifen inducers). It is distinct from the loose `perturbation_method` text tag on `get_singlecell_projects`.

1. Call `get_collection_overview(collection="perturbation")` for corpus totals (`studies_high_medium` is the count worth relying on) and valid filter values.
2. Call `get_perturbation_projects` starting from `min_confidence="medium"` unless the user wants weak hits (`low` contains many false positives).
3. `evidence` on each row lists the signals that fired (named method, guide library, compound design, control arm). `compounds` are ChEBI-matched from sample treatment values and are often empty when drug arms live in supplementary files or barcodes (for example sci-Plex). `title_compounds` alone is weak evidence (`low`). `cell_lines` and `sample_types` describe the biological material.

## Workflow: long read

- `search_all(long_read=true)` restricts any keyword search to studies with a long-read experiment.
- Call `get_collection_overview(collection="longread")` for totals and valid filter values, then `get_longread_projects` for one row per study (mirrors folded).
- `get_project_longread_chemistry(accession)` lists every PacBio and Nanopore run in a study with its chemistry call (`runs=[]` if none).
- `long_read_only=false` means the study also used a short-read platform (hybrid); NULL means no experiment rows exist to tell (GEO-only entries). `n_experiments` is the long-read count versus `n_experiments_total`. PacBio Onso is a short-read instrument and is excluded.

## Reading the numbers

- `cells` is a matrix column count. When `unfiltered` is set the columns are 10x barcodes, not cells, so never sum them. Corpus-level cell totals already exclude studies whose only matrix is unfiltered.
- In multiome studies, `RNA-Seq` and `ATAC-seq` are separate samples; `ssRNA-seq` is strand-specific RNA-seq, not single-cell.
- `cell_or_nucleus` is read-derived (intron fraction and mitochondrial percentage) and is null when the study was never scanned or the call is ambiguous.
- `perturbation_method` on `get_singlecell_projects` is a method name found in the study text, not a confirmed design; null does not mean the study has none. Use `get_perturbation_projects` for confidence-ranked calls.
- NULL is not false. A null flag or `measurable` false means nothing could be measured; an empty list (`[]`) means measured and nothing found.
- `chemistry_confidence` is `exact` (BAM header), `declared` (Nanopore protocol text), `bucket` (inferred from the instrument model, labelled "estimated" in some views) or `unknown`. Report the tier next to the call.
- `get_sc_quality` drops thin bins (returned as `min_matrices` and `min_studies`) and uses filtered matrix columns.

## Example requests

- "Which studies have human lung 10x 5' single-cell data with raw FASTQ, and how many cells does each have?"
- "Find Xenium or MERFISH single-cell spatial studies of mouse brain with matrices."
- "How has median UMI count per cell changed by year and 10x chemistry?"
- "Which organisms other than human and mouse have Nanopore direct RNA studies?"
- "CRISPRi screens in human cell lines with a matrix and a control arm, medium confidence or better."
- "Which single-cell studies perturbed with trametinib or other MEK inhibitors?"

## Explaining results

Give the study table (accession, tissue, platform or chemistry, cells, matrix and FASTQ availability), say which evidence supports each label, and state whether cell counts are filtered cells or unfiltered barcodes. For spatial studies, note when `platforms` is text-mined or null.

## Troubleshooting

- 404 on `get_project_single_cell`: the study is not in Pentimento. Fall back to `get_enriched_metadata` and `get_metadata_rows`.
- 503 from QC tools: statistics are being refreshed; retry later.
- A study is missing from a collection: it may only be described in free text (check `seqout-find-datasets`), or filtered out by `min_confidence`. Collection views are REST/MCP-only and have no Parquet dump table.

## References

- 10x Genomics chemistries: https://www.10xgenomics.com
- seqout collections: https://seqout.org/mcp
