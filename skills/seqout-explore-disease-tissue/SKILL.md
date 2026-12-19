---
name: seqout-explore-disease-tissue
description: Use when someone asks what public data exists for a disease, a rare disease or a tissue ("what data exists on Rett syndrome", "fatty liver datasets with FASTQ", "pancreatic islet studies"), or wants ontology terms, fuzzy ontology lookup, synonyms and what the corpus holds by tissue, cell type or assay. Requires the seqout MCP server.
author: Saket Lab
license: MIT
metadata:
  version: "0.1.0"
  category: bioinformatics
  tags: [seqout, disease, tissue, ontology, mondo, uberon, rare-disease]
---

# Explore a disease or tissue with seqout

## Overview

A keyword search misses studies whose samples were annotated with a narrower term, such as "hepatic steatosis" when you asked for "fatty liver". seqout resolves disease names through MONDO and tissue names through UBERON, including descendant terms, then rolls up the studies. This skill uses those rollups and the ontology graph.

## When to use

- "What public data exists on <disease or tissue>?"
- Surveying a rare disease, including alternative names and which studies have FASTQ.
- Checking what ontology terms and synonyms submitters use, or what fraction of the corpus is annotated.

## Workflow

### Disease

1. Resolve disease names and MONDO IDs:
   - For rare diseases (GARD/NORD), `get_disease_aliases(q)` fuzzy-matches the GARD and NORD name lists to MONDO IDs and alternative names (`total` and `truncated`; raise `limit` up to 100 or narrow `q` when truncated).
   - For common or non-rare diseases (such as cirrhosis or type 2 diabetes), use `ontology_search(q, ontology="MONDO")` instead, since `get_disease_aliases` only searches GARD and NORD.
2. Choose the target for the rollup:
   - `rare` (NIH GARD, exact MONDO cross-reference, offset-paged) or `nord` (NORD, matched by name, a looser and larger set, offset-paged). Say which you used; they are not interchangeable.
   - A free-text disease name or MONDO CURIE, for example `"fatty liver disease"` or `"MONDO:0005148"`. The server matches the full MONDO ontology (exact label first, else substring) plus descendants, and pages by keyset cursor (`cursor_sort` + `cursor_acc`). Check `resolution` and `matched_labels`; a 404 means nothing in MONDO matched.
3. Call `get_collection_overview(collection="disease", target=...)` to get corpus totals (`summary`) and valid filter values (`facets`) in one call before listing studies.
4. Call `get_disease_projects(collection=..., ...)` for one row per study. Invalid filters for the selected mode return 400.
5. When the user wants samples rather than studies, pass the MONDO IDs to `search_enriched_samples(disease_ontology_id=...)` (see `seqout-build-cohort`).

### Tissue

Call `get_collection_overview(collection="tissue", target=term)` for totals, valid filters and `resolution`/`matched_labels`, then `get_tissue_projects(term, ...)` for cursor-paged study rows (`cursor_sort` + `cursor_acc`). UBERON descendants are included automatically, so "blood" also reaches "whole blood" and "peripheral blood mononuclear cell". A 404 means nothing in UBERON matched.

### Ontology terms and corpus profile

- `ontology_search(q, ontology=...)`: typo-tolerant fuzzy search over the ontology graph (requires every query word to match; valid `ontology` values are `MONDO`, `MeSH`, `HGNC`, `CHEBI`, `UBERON`, `CL`, `EFO` and `CVCL` for Cellosaurus). Use this first when you are not sure of the exact node name, then pass a returned name to `ontology_term`.
- `ontology_term(term)`: looks up a graph node by exact name (case-insensitive, not CURIEs — use `ontology_search` for fuzzy lookup or `get_disease_aliases` for GARD/NORD MONDO IDs). Returns identifiers (`UBERON`, `CL`, `MONDO`, `EFO`, `HGNC`, `MeSH`, `CHEBI`, `CVCL`), `MAPS_TO` synonyms and optional direct children (`children=false` by default in MCP; set `children=true` when you need child terms).
- `get_enriched_column(column=...)`: top values for `tissue`, `cell_type`, `disease`, `assay` and other curated columns.
- `get_enriched_crosstab(group=..., breakdown=...)`: two-dimensional cross-tabulation, for example organism by tissue.
- `get_enriched_coverage` and `get_enriched_stats`: show how much of the corpus is annotated.

To map messy deposited cell-type labels from a downloaded table or AnnData/Seurat object (for example `"CD14 Mono"`, `"CD4 TCM"`) to ontology IDs locally, see `seqout-load-counts` (`match_ontology()` / `OntologyMatch()` and `map_to_ontology(fuzzy=True)`).

## Reading rare-disease rows

- `scope` defaults to `human_primary` (human material that is neither an immortalized line nor a derived model). `patient_derived_model`, `cell_line` and `all` show what that excludes. Name the scope behind every count.
- `n_samples` counts samples matching this collection, not the study total. Controls and out-of-scope samples are excluded.
- A null cell count means unmeasured, not zero. Blank ancestry means unrecorded.
- `has_fastq` and `has_sra` are NULL when the study is absent from the download-links table. That means unknown, not unavailable.
- `ancestries` is the submitter's ethnicity string on a minority of studies. It is not inferred genetic ancestry.
- `inheritance` comes from HPO, Orphanet and GARD. "Not applicable" means the disease has no Mendelian pattern, not that nobody looked.
- Enriched metadata is model-extracted. Treat totals as a lower bound on what exists.

## Example requests

- "Which public datasets exist for Rett syndrome, what other names does it go by, and which have FASTQ?"
- "What are the child terms of 'T cell', and which synonyms do submitters use for CD8+ T cells?"
- "Which tissues are most common in mouse studies, and how much of the corpus is enriched?"

## Explaining results

Say plainly what was searched (which collection or term, which scope, and what `matched_labels` resolved to) and how many studies and samples matched. Recommend a few studies and say why. Mention that counts reflect annotated samples, so real coverage is probably larger.

## Troubleshooting

- 404 on a disease or tissue: try `ontology_search` or a synonym from `get_disease_aliases`, a broader term, or another spelling.
- 400 filter error on a disease collection: call `get_collection_overview(collection="disease", target=...)` and check valid filters for that mode (`rare`/`nord` versus free-text MONDO).
- Too few studies: also run `seqout-find-datasets`, since studies without enrichment only appear in keyword search.

## References

- MONDO (disease): https://mondo.monarchinitiative.org, UBERON (anatomy): https://obophenotype.github.io/uberon
