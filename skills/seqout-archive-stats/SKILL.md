---
name: seqout-archive-stats
description: Use when someone asks about the shape of public sequencing data rather than one study: growth over time, which organisms or platforms dominate, how current the index is, annotation coverage, or what a country contributes. Examples: "how has Nanopore data grown", "top organisms by experiments", "what does India deposit". Requires the seqout MCP server.
author: Saket Lab
license: MIT
metadata:
  version: "0.1.0"
  category: bioinformatics
  tags: [seqout, statistics, trends, platforms, organisms, countries]
---

# Archive statistics and trends with seqout

## Overview

Questions about corpus totals, monthly growth, platform adoption, annotation coverage and country submissions are answered from precomputed statistics, which return quickly and need no search terms.

## When to use

- Growth of projects, experiments or data volume over time.
- Which organisms, platforms or instruments dominate, and how that changed.
- How current the index is and what fraction of records carry enriched metadata.
- A country's contribution by assay, organism or archive.

For custom whole-index SQL aggregations (for example cross-archive overlap or arbitrary groupings across all projects), use the DuckDB Parquet backend in `seqout-cli-parquet`.

## Workflow

- Size and freshness: `get_source_totals` (projects and samples per source, approximate) and `get_last_updated` (overall or per source: `geo`, `sra`, `arrayexpress`, `ena`, `gsa`, `dra`, `gea`).
- Growth: `get_growth_stats` gives monthly projects, experiments or data volume (`mode=projects|experiments|bases`). In `bases`, ENA reports nucleotide bases while SRA reports FASTQ and SRA bytes, so do not add the two. `get_organism_growth` follows one organism by its scientific name (pass `mode="percentage"` for its monthly share of submissions).
- Organisms: `get_organism_totals` (default 50 in MCP) ranks organisms by experiments with the source split. `search_organisms` autocompletes names. `get_common_names_by_scientific_names` resolves one or a list of scientific names to common names in one call.
- Platforms: `get_platform_totals`, `get_platform_growth` and `get_platform_instruments`.
- Annotation coverage: `get_enriched_coverage` (project/sample counts and approximate % coverage per archive, organism, assay and assay category) and `get_enriched_stats`.
- Counts by field for a search: `search_structured(count_by=year|source|organism|country|library_strategy|instrument_model)`. Note that ENA and GSA lack `instrument_model` and `library_strategy` in `count_by` (and ENA lacks `country`).
- Countries (ISO two-letter codes such as `IN` or `US`): call `get_collection_overview(collection="country", target=code)` for totals and valid filter values, then `get_country_projects(code, ...)` for matching studies.
- Investigators for a country or topic: see `seqout-papers-authors` (note that `get_country_pis` and `get_search_investigators` take normalized country names such as `"India"`, not ISO-2 codes).

## Things to know

- Country comes from the submitting institution and covers most archives, but not ArrayExpress.
- Counts are precomputed and refreshed periodically, and `get_source_totals` is approximate. Quote `get_last_updated` next to any trend.
- Growth by month reflects release date in the archive, not when the experiment was run.
- Some statistics return 503 while materialized views are being rebuilt. Retry later.
- Global map tiles, global contribution tables and cross-archive overlap figures are web/REST-only rather than MCP tools (point the user to https://seqout.org or SQL queries over the Parquet dump in `seqout-cli-parquet`).

## Example requests

- "How has Oxford Nanopore data grown by month, and which organisms drive it?"
- "Top ten organisms by number of experiments, with common names."
- "What does India deposit, by assay and archive?"
- "How much of GEO and SRA has ontology-enriched metadata?"

## Explaining results

Give the number, the unit (projects, experiments, samples or bytes), the archives it covers and the date of the index. Offer a small table or a description of the trend. Do not draw conclusions about why a trend exists unless a source supports it.

## Troubleshooting

- Numbers differ from the archive's own website: totals here are deduplicated across archives and approximate.
- A country returns nothing: check that the code is an ISO-2 code (`IN`, `US`, `DE`) and that the country has geocoded submissions.
- Need an aggregation not covered by precomputed stats: use `seqout-cli-parquet` to run SQL over `unified_metadata`.

## References

- seqout: https://seqout.org
