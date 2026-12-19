---
name: seqout-load-counts
description: Use when someone wants to load public counts matrices, spatial transcriptomics data, multimodal assays or scATAC fragments directly into Python (AnnData), R (Seurat or SingleCellExperiment) or from the seqout CLI: "load GSE297547 into AnnData", "read this GEO study as a Seurat object", "pool two scRNA-seq studies", "download and index ATAC fragments", "map deposited cell-type labels to Cell Ontology", "check sample sex or fix Excel gene names in R". Requires a local install of the seqout Python/R client or CLI.
author: Saket Lab
license: MIT
metadata:
  version: "0.1.0"
  category: bioinformatics
  tags: [seqout, counts, anndata, seurat, spatial, scatac, ontology, sexseek]
---

# Load counts matrices, spatial, multimodal and scATAC data with seqout

## Overview

Many GEO, ArrayExpress and DDBJ GEA studies already deposit processed counts matrices, cell annotations, SpaceRanger spatial files or ATAC fragment files. Rather than writing ad-hoc parsers for every archive layout, the `seqout` Python package, R package and CLI inspect supplementary files lazily and load them directly into AnnData, Seurat or SingleCellExperiment objects with per-cell metadata attached.

## When to use

- Loading a GEO (`GSE`/`GSM`), ArrayExpress (`E-MTAB-*`) or DDBJ GEA (`E-GEAD-*`) study straight into AnnData (`.h5ad`), Seurat (`.rds`) or SingleCellExperiment.
- Pooling multiple studies into one matrix on shared genes.
- Reading multimodal (CITE-seq, multiome, `.h5mu`), SpaceRanger spatial or scATAC fragment datasets.
- Normalizing deposited cell-type strings to ontology IDs, checking cross-batch label agreement, estimating genetic sex from counts (`SexSeek` in R) or repairing mangled gene symbols (`genevintage` in R).

To find studies first, use `seqout-find-datasets` or `seqout-single-cell-long-read`. For raw FASTQ/SRA downloads, use `seqout-download-prepare`.

## Workflow

### 1. Inspect lazily before downloading anything

`SeqoutListCounts(...)` resolves and groups supplementary files but downloads nothing. Always inspect the manifest first because GEO payloads can be tens of gigabytes.

- **CLI:** `seqout counts ACC` (without `-o`) prints the readable units without downloading.
- **Python** (`seqout[counts]`): `counts = SeqoutListCounts("GSE297547")`, then `counts.manifest()` (`cached` shows what is already on disk) and `counts.design` (one row per sample).
- **R** (`seqout`): `counts <- SeqoutListCounts("GSE297547")`, then `SeqoutUnits(counts)`. (Do not call `SeqoutCountsFiles()` or Python `counts.raw()` just to inspect — both download raw unit files without parsing.)
- **Archive limits:** Accepts GEO (`GSE`/`GSM`), ArrayExpress (`E-MTAB-*`) and DDBJ GEA (`E-GEAD-*`). All `E-*` experiments (both ArrayExpress and GEA) require the default REST `api` backend; GEA automatically unpacks `.processed.zip` / `.raw.zip` members. GSA holds raw reads only and has no counts matrices.

### 2. Load into the target object or file

Confirm the selected sample(s) and download size with the user when files are large, then load (see https://seqout.org/cli/llms.txt for full signatures):

- **CLI:** `seqout counts ACC -o out.h5ad` writes AnnData and `-o out.rds` writes a Seurat object (requires R and the `seqout` R package). Useful flags: `-s/--sample`, `--no-gene-names`, `--cache-dir`.
- **Python:** `counts.anndata(...)`, `counts.matrix(...)`, `counts.modalities(...)` (returns `{modality: AnnData}` on shared cells for CITE-seq, multiome or `.h5mu`), or `counts.raw(...)` to download raw unit files unparsed.
- **R:** `Seqout2Seurat()`, `Seqout2SCE()`, `SeqoutMatrix()`, `Matrices()`, or `SeqoutCountsFiles()` for raw unparsed downloads.
- **Shared options (both Python and R):**
  - `gene_names=True` (default) maps feature IDs to gene symbols while keeping raw IDs in `.var["gene_id"]`; pass `gene_names=False` (`gene_names = FALSE`) to keep raw IDs.
  - `genes` subsets to named features after reading; `max_cells` and `seed` subsample reproducibly across Python (`anndata`, `matrix`, `modalities`, `pool_counts`) and R.
  - `sample_metadata=True` is the default in both Python (`SeqoutListCounts`) and R and attaches the sample record to every cell.

Supported formats include 10x mtx/h5 (including submitter-named triplets and single tar/zip archives), `.h5ad`, `.h5mu`, `.loom`, `.rds`/`.RData`/`.rda` (Python reads `.rds` without R; R supports Seurat v5 and SingleCellExperiment), NanoString `.RCC`, BD Rhapsody, featureCounts and generic count tables.

### 3. Spatial, sidecar metadata and scATAC fragments

- **Per-cell metadata sidecars:** Deposited annotation tables auto-join onto `.obs` / `meta.data` / `colData` by cell barcode (left join only, requiring >=5% overlap on the smaller side so sibling libraries do not cross-join).
- **SpaceRanger spatial data:** Tissue positions, scale factors and images are attached automatically on read into `obsm["spatial"]` / `uns["spatial"]` (Python) or a `"Spatial"` assay (`Seqout2Seurat()` in R).
- **scATAC fragments and tabix indexing:** Call `counts.fragments(download=True)` (Python, needs `seqout[atac]` / `pysam`) or `SeqoutFragments(counts, download = TRUE)` (R, uses `Rsamtools`). Missing `.tbi` indexes are built automatically and deposited per-cell tables are returned under `cells`. Pass `fragments=True` (`fragments = TRUE`) to attach fragments to AnnData, Seurat or SingleCellExperiment objects.

### 4. Pool studies and run post-load QC

- **Multi-study pooling:** `pool_counts(["GSE1", "E-MTAB-2"], join="inner"|"outer")` (Python) or `PoolCounts(c("GSE1", "E-MTAB-2"))` (R) combines studies with `obs["dataset"]` naming each study; `bind_counts()` / `BindCounts()` concatenates already-loaded matrices.
- **Normalize deposited cell-type labels:** `sq.match_ontology()` / `OntologyMatch()` and `sq.map_to_ontology(..., fuzzy=True)` / `MapToOntology()` map free-text labels (`"CD14 Mono"`, `"CD4 TCM"`) to ontology IDs via `/ontology/term` and `/ontology/search` while rejecting sign contradictions (`CD14- CD16+` versus `CD14+ CD16-`).
- **Quick annotation and batch mixing:** `quick_annotation()` / `QuickAnnotation()` scores cell clusters from markers; `neighbor_agreement()` / `NeighborAgreement()` measures cross-batch label agreement.
- **R-only QC utilities:**
  - Genetic sex verification from expression counts via `SexSeek` (on CRAN): `SeqoutSex()` and `SeqoutSexPlot()`.
  - Legacy or Excel-mangled gene-name repair via `genevintage`: `SeqoutCorrectNames()` and `SeqoutGeneReport()`.

## Things to know

- Counts caches live under `~/.cache/seqout/counts/<accession>` (Python) and `tools::R_user_dir("seqout", "cache")` (R); both accept `cache_dir`.
- GEO supplementary downloads prefer FTP before HTTPS because NCBI's HTTPS gateway can throttle or truncate large files; `aria2c` is used automatically when installed (see `seqout-cli-parquet`).
- ArrayExpress and GEA experiments attach files at experiment level rather than per GSM, so sample-level `sample_metadata` joins do not apply automatically.
- `file_role()`, `group_key()` and `is_filtered()` (`FileRole()` in R) expose the filename rules used to group units when debugging unexpected manifests.
- An Agilent Feature Extraction microarray file raises an explicit format error rather than producing a silent bad matrix.

## Example requests

- "Inspect the counts units for GSE297547 and load GSM8994520 into an AnnData file."
- "Read this Visium GEO series into a Seurat object with spatial coordinates attached."
- "Pool GSE1 and E-MTAB-12283 on shared genes and map their deposited cell_type column to Cell Ontology."
- "Download and tabix-index the scATAC fragment files for this study."
- "Verify sample sex from the counts matrix and repair outdated gene symbols in R."

## Explaining results

Report which units and file formats were found, which samples and per-cell metadata columns joined cleanly, whether feature names were mapped to symbols, and any warnings (for example skipped series-level metadata joins when columns did not map one-to-one to GSMs).

## Troubleshooting

- `counts.manifest()` is empty: check `get_supplementary_files` via MCP; the study may only have raw FASTQs (`seqout-download-prepare`) or come from GSA.
- Missing optional dependency: install `seqout[counts]` (and `seqout[atac]` for Python tabix indexing), or install Suggests packages in R (`Seurat`, `SingleCellExperiment`, `Rsamtools`, `SexSeek`, `genevintage`).
- Series-level bulk matrix metadata skipped: seqout skips joining GSM metadata unless matrix columns match GSM titles/descriptions one-to-one; inspect `counts.design` and map manually.

## References

- Counts documentation (Python): https://seqout.org/cli/python/reference/counts/
- Counts and metadata in R: https://seqout.org/cli/R/articles/counts.html
- Client API reference (`llms.txt`): https://seqout.org/cli/llms.txt
