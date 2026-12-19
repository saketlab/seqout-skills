---
name: seqout-build-cohort
description: Use when someone wants samples, not just studies, that match biological criteria across many public projects, e.g. "female human liver samples over 50 with cirrhosis", "cervical scRNA-seq samples with HPV", "all pancreatic islet samples", or an independent cohort to validate a finding. Requires the seqout MCP server.
author: Saket Lab
license: MIT
metadata:
  version: "0.1.0"
  category: bioinformatics
  tags: [seqout, cohort, samples, meta-analysis, ontology]
---

# Build a sample cohort with seqout

## Overview

Most searches return studies. A cohort question needs samples: "liver samples from women over 50 with cirrhosis" cuts across many studies and depends on per-sample fields such as age and sex. `search_enriched_samples` answers with samples, using seqout's ontology-normalized sample metadata.

Do not approximate it with `search_structured` plus opening each study. Study-level `sample_*` filters only prove that at least one matching sample exists somewhere in a study.

## When to use

- Validation cohorts, meta-analyses, "how many samples exist for X".
- Any question that mentions age, sex, treatment, cell type, strain or infection.

## Workflow

### 1. Turn the criteria into filters

Filter semantics change the cohort, so choose by type (check the `search_enriched_samples` schema for the full column list):

- Free-text biological columns (`tissue`, `disease`, `cell_type`, `assay`, `treatment`, `strain`, `cell_line`, `ethnicity`, etc.) match as case-insensitive substrings; a short stem (`cervi`, `papilloma`) works better than a long phrase.
- Exact-match identifiers (`organism`, `sex`, `taxid`, `study_accession`) require exact values.
- Ontology CURIE filters (`*_ontology_id`, for example `MONDO:0005148`) include descendants by default unless `include_descendants=false`. Resolve common diseases, tissues and cell types with `ontology_search` (for example `ontology_search(q, ontology="MONDO")`), inspect identifiers and synonyms with `ontology_term(term)`, and use `get_disease_aliases` only for rare-disease names in GARD/NORD.
- Numeric bounds (`age_min_years`/`age_max_years`, `min_cell_count` and related cell/gene filters) drop every sample that lacks that measurement; always state that unmeasured samples were excluded.
- For single-cell data, `has_matrix` is proof of a parsed cell-by-gene matrix, whereas `single_cell_only` requires a read-derived preflightx FASTQ scan (~4.7% of matrix studies). State which one you used.
- For microbes or infection, use `microbe` (substring, e.g. `"papillomavirus"`), `hpv_type` (substring of top HPV type, e.g. `"16"`), or `microbe_class` (`virus` for viruses, `pathogen` for bacterial pathogens only; full set: `virus`, `pathogen`, `culture`, `kitome`, `flora`, `parasite`, `vector`). See `seqout-microbe-signals` before reporting.
- A boolean filter set to `false` means "do not filter", not "absent".

At least one filter is required. If the query returns a 504 timeout, narrow it with `organism` or `tissue` and retry.

### 2. Run and size it

MCP defaults to 50 rows per page. Page with `limit` / `offset` until `next_offset` is null, or stop at a size the user needs and say so. Report the real `total`, the number of studies contributing and the largest contributors. `get_enriched_crosstab` and `get_enriched_column` give quick breakdowns of what the cohort contains.

### 3. Check the cohort before recommending it

Group rows by study and check for problems that break a meta-analysis:

- **Mixed platforms, library strategies or layouts:** spot-check per-study raw attributes with `get_metadata_rows` (for bulk multi-study CSV export, use the `seqout` CLI or REST API — see `seqout-cli-parquet`).
- **Duplicated samples:** a GEO series and its SRA study describe the same samples, so batch-deduplicate study accessions through `convert_accession` before counting.
- **Confounding by study:** if condition and study line up (all cases from one study, all controls from another), say the design cannot separate them.
- **Unverified enrichment:** spot-check a few studies against raw metadata via `get_metadata_rows` and `get_enriched_metadata` (`low_confidence_tags`).
- **Exclusions:** structured filters cannot express NOT, so filter excluded groups from the returned rows yourself and state what you removed.

### 4. Deliver

Provide a cohort summary (n samples, n studies, organism, assay, tissue and disease mix), the exact filter set for reproducibility, the caveats that apply, and a sample-level table or accession list. Offer `seqout-download-prepare` for raw FASTQs, or `seqout-load-counts` to pool counts matrices (`pool_counts()` / `PoolCounts()`), normalize deposited cell-type labels (`match_ontology()`), check cross-batch label agreement (`neighbor_agreement()`) or verify sex from counts in R (`SeqoutSex()`).

## Things to know

- Ontology-normalized sample fields are model-extracted from submitter text and can be wrong; never present them as verified ground truth without spot-checking raw metadata.
- `ethnicity` is the submitter's verbatim string, present on a minority of studies, and says nothing about inferred genetic ancestry.
- `microbe_class="pathogen"` covers bacteria only; viral infections require `microbe_class="virus"` (or a `microbe` / `hpv_type` filter).
- `get_disease_aliases` only matches GARD and NORD rare-disease lists; common diseases should be resolved through `ontology_search(q, ontology="MONDO")`.

## Example requests

- "List human liver samples annotated with hepatocellular carcinoma with their tissue, cell type and disease IDs."
- "I have bulk RNA-seq from lupus PBMCs. Find other human blood datasets from lupus patients for validation."
- "How many pancreatic islet samples exist, and in how many studies?"

## Explaining results

Describe who is in the cohort in plain terms, whether it is big and balanced enough for the question, and what could bias it. For technical readers, add the filter set, the per-study table with platform and batch structure, and the columns needed to build a design matrix.

## Troubleshooting

- Cohort far smaller than expected: an age, cell-count, `single_cell_only` or microbe filter dropped unmeasured samples. Remove it and compare.
- Cohort far larger than expected: substring filters match broadly (`liver` also matches `liver, left lobe`), or an ontology ID pulled in descendants.
- Timeouts (504): add `organism` or `tissue`.

## References

- Ontologies used for enrichment: UBERON (tissue), CL (cell type), MONDO (disease), EFO (assay and other terms).
