---
name: seqout-find-datasets
description: Use when someone wants public sequencing or expression data for a research question, e.g. "find scRNA-seq of human pancreas in type 2 diabetes", "ChIP-seq for CTCF in mouse", "RNA-seq of zebrafish heart regeneration since 2021", "what data exists on cirrhosis", "Visium spatial datasets of human brain". Searches GEO, SRA, ENA, DDBJ, ArrayExpress and GSA together. Requires the seqout MCP server.
author: Saket Lab
license: MIT
metadata:
  version: "0.1.0"
  category: bioinformatics
  tags: [seqout, geo, sra, search, public-data]
---

# Find public datasets with seqout

## Overview

Public sequencing data is spread over several archives that each use their own accession formats. seqout searches them together and folds cross-archive mirrors onto one row, so one question returns one list. This skill turns a research question into a ranked, deduplicated list of studies.

## When to use

- You have a question ("what public data exists on X?") and no accession yet.
- You want studies filtered by organism, assay, instrument, country, journal or date.
- You want to reproduce a search someone else described.

For a single accession you already have, use `seqout-resolve-accessions`. For samples rather than studies, use `seqout-build-cohort`. For offline bulk SQL across the full index, see `seqout-cli-parquet`.

## Workflow

### 1. Pin down the question

Extract organism, assay (RNA-seq, ATAC-seq, scRNA-seq, spatial transcriptomics, WGS, ChIP-seq), tissue or disease, and any date or platform limit. Ask only for what is missing and would change the search. Default to all archives and all years.

### 2. Pick the search tool

| The request looks like | Use |
|---|---|
| A full sentence | `search_nl` (`dry_run=true` first if the sentence is ambiguous) |
| Explicit filters (organism, assay, instrument, year, country, journal) | `search_structured` |
| Keywords or a boolean query (`("aging" OR aged) immun*`) | `search_all` |
| Sample properties, and the samples themselves are wanted | `search_enriched_samples`, see `seqout-build-cohort` |
| "What exists on <disease or tissue>" | `seqout-explore-disease-tissue` |
| Single-cell, spatial, long-read, Perturb-seq or CRISPR/drug perturbation screens | `seqout-single-cell-long-read` |
| A paper, author or lab | `seqout-papers-authors` |

Look up valid filter values with `list_filter_values` and `search_organisms` before guessing them. On `search_structured`, `organism` and `library_strategy` accept lists (so "human and mouse RNA-seq" is one call); on `search_all`, `organism` is a single string while `country` accepts a list.

### 3. Search discipline

- Reuse rows already in the conversation before searching again. Filter and sort them locally.
- MCP returns 50 compact rows by default (summaries capped at 300 characters). Raise `limit` (up to 200) or pass `fields=full` only when you need longer summaries.
- Each search row already carries `published_at` (release date), `updated_at`, `alias` (linked accessions in other archives), `organisms`, `library_strategies`, `pmid` and `doi`. Do not call `get_project` per row for those fields.
- Continue with the returned `next_cursor`: `cursor_rank` + `cursor_acc` for relevance order on `search_all` or `search_structured`, and `cursor_sort` + `cursor_acc` when using `sortby` on `search_all` (`search_structured` has no `sortby` or `cursor_sort`). `has_more=false` (`next_cursor=null`) marks the last page. A null `total` (`total_is_known=false`) means unknown, not zero.
- Read `parsed.warnings` from `search_nl` and repeat every warning to the user. Exclusions such as "excluding mouse" appear in `parsed.excluded` and are not applied, so filter the rows yourself or use boolean syntax in `search_all`.
- Use `case_sensitive=true` on `search_all` when an uppercase acronym collides with a common word (for example `LINE` versus "cell line"), `exclude_ontology` to drop an unwanted synonym expansion, or `structured=true` to disable query expansion entirely. `search_all` also supports `library_source`.
- For counts instead of rows, use `search_structured(count_by=...)`.
- Too few results on a plausible query: try `search_suggest` for misspellings. Use `search_expansion` when the user asks why a keyword search looks broad or narrow, and `search_highlight` to see which stems or synonyms matched a specific project (an empty `words` list can mean the match came from contributors or samples).
- A 504 response is a timeout, never an empty result. Narrow the filters and retry.

### 4. Deduplicate across archives

Search results already fold mirrors (preferring GEO, then SRA, then other archives) and list equivalents in `alias`. When combining hits from multiple searches, deduplicate with `alias` or batch-resolve via `convert_accession`, and list each dataset once with its equivalent accessions in one row.

### 5. Report

Give the true `total` (or state that it is unknown when `total_is_known=false`), the filters actually applied and the archives they covered. Show a compact table:

| Accession(s) | Title | Organism | Assay | Samples | Year | Paper / citations |

Rank by relevance unless the user asked for newest, oldest or most cited (use `sortby=citations|journal|year` on `search_all`). Offer the next step: assess a study (`seqout-assess-dataset`), build a cohort (`seqout-build-cohort`), prepare raw downloads (`seqout-download-prepare`) or load counts matrices directly (`seqout-load-counts`).

## Things to know

- Only `search_all` reaches DDBJ DRA and GEA (`db=dra` or `db=gea`); `search_structured` does not cover them.
- Several structured filters skip archives that lack those fields (check the tool schema before assuming all archives were searched) and always tell the user when a filter narrowed archive coverage.
- Study-level `sample_*` filters (`sample_tissue`, `sample_disease`, `sample_cell_type`) only match studies with enriched sample metadata, so a missing study may simply lack enrichment.
- Release-date filters (`date_from`/`date_to` on `search_all`, `published_after`/`published_before` on `search_structured`, `year_from`/`year_to`, `count_by=year` and `sortby=year`) all use archive release date; `pub_date_after`/`pub_date_before` filter the linked paper's publication date and drop studies without a paper.

## Example requests

- "Human single-cell RNA-seq of pancreatic islets since 2022. Summarize the top three."
- "Mouse hippocampus RNA-seq after chronic stress. List accessions with organism and platform."
- "Which organisms other than human and mouse have ATAC-seq data?"
- "Find human studies mentioning LINE-1 elements without matching 'cell line'."

## Explaining results

Write for the person asking. Describe each hit in one plain sentence (what was profiled, in what, whether a paper exists), and explain terms such as "library strategy" or "accession" on first use. Recommend two or three studies and say why. When the user is clearly a bioinformatician, add the exact filter set so the search can be repeated and an accession list to paste.

## Troubleshooting

- Zero hits on a specific phrase: broaden to a stem, drop one filter at a time, or try `search_suggest`.
- Results look off-topic: `search_expansion` shows which ontology synonyms reached the search, and `search_highlight` shows where a specific project matched. Drop a bad synonym with `exclude_ontology` or disable expansion with `structured=true` on `search_all`.
- A known dataset is missing: it may be DRA or GEA only, lack enrichment, or belong to an archive skipped by one of your filters.
- 504 timeout: add organism, date or archive filters rather than reporting zero matches.

## References

- seqout: https://seqout.org, MCP documentation: https://seqout.org/mcp
