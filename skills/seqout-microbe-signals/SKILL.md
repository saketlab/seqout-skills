---
name: seqout-microbe-signals
description: Use when someone asks about microbes, viruses, infection or contamination in public sequencing data: "samples with HPV", "which organisms show up in human gut samples", "which tissues carry SARS-CoV-2", "is this study contaminated with Mycoplasma". Reports read-derived detections with the caveats they need. Requires the seqout MCP server.
author: Saket Lab
license: MIT
metadata:
  version: "0.1.0"
  category: bioinformatics
  tags: [seqout, microbiome, virus, contamination, hpv, pentimento]
---

# Microbial signals in public data with seqout

## Overview

seqout scans the sequencing reads of many public studies (its scan is called Pentimento) and records which sex, assay, chemistry and microbial reference sequences the reads match. That lets you ask infection and contamination questions of data whose submitters never described them.

A detection means reads match a reference sequence. It does not diagnose infection, and the wording rules below exist for that reason.

## When to use

- Finding samples that carry a virus or bacterium (for example HPV in cervical single-cell data).
- Asking which organisms are common in a tissue and which are likely contaminants.
- Screening one study for cell-culture contamination, reagent background or retroviral carryover.

## Workflow

1. Corpus and tissue level:
   - `get_pentimento_overview` returns corpus-wide sex, assay and microbe totals plus top microbes.
   - `get_tissue_microbes` returns paginated, filterable detection rates per `(cohort, tissue, organism)` over Pentimento-quantified samples (`studies >= 2`, `screened >= 200`), with `positives_confirmed` giving the high-breadth subset. Always select one `cohort` at a time (`human`, `mouse`, or `all`), because each cohort uses a different `screened` denominator; pass `exclude_background=true` to drop background, culture and endogenous rows.
2. Sample level:
   - `search_enriched_samples` with a `microbe*` or `hpv_type` filter (see `seqout-build-cohort`). Any `microbe*` filter restricts to matching detections and attaches per-sample quantification (`microbe_n_detections`, `microbe_reads`, `microbe_kmer_mass`, `microbe_max_breadth_frac`, `microbes` and `microbes_truncated`).
   - `microbe` is a substring on the organism name (so `papillomavirus` catches every HPV type), and `hpv_type` filters by HPV subtype (for example `"16"`).
   - `microbe_class` accepts `virus`, `pathogen` (bacterial pathogens only), `culture`, `kitome`, `flora`, `parasite` and `vector`. Do not use `microbe_class="pathogen"` for viruses — use `microbe_class="virus"`.
   - `microbe_tier` sets the breadth floor: `low_breadth` (default, >=1% bacterial breadth), `high_breadth` (strict, confident calls) or `any` (no floor, mostly trace k-mer noise — use only when asked).
3. One study:
   - `get_project_single_cell(accession, view="samples")` returns per-sample presence flags and `detections` entries with `tier` (`high_breadth`, `low_breadth` or `trace`), breadth, reads and `kmer_mass`. By default, the only `trace` entries returned are non-background viral hits.
   - Pass `all_rows=true` to `get_project_single_cell` for full microbial provenance (every panel organism, including bacterial and background trace rows). Compare returned samples against `n_samples_detailed` if paginated.
   - Alternatively, call `search_enriched_samples(study_accession=..., microbe=...)` for filtered per-organism quantification; aggregates cover every detection even when `microbes_truncated=true` caps the `microbes` array at 50 rows.
   - Note: full study CSV downloads are REST/CLI-only (`seqout pentimento ACC --save-to file.tsv`; in Python/R, `microbe_detections()` / `MicrobeDetections()` flattens an existing cohort locally — see `seqout-cli-parquet`).

## Wording the result

- Write "reference signal consistent with X", never "infected with X".
- Breadth is a fraction of the reference genome. Viral genomes are roughly 250x smaller than bacterial ones, so the same percentage is much weaker evidence for a virus. Never compare a viral and a bacterial breadth number directly.
- Presence flags require unitigs across >=20% of a reference (>=50% for `MLV`, `MMTV`, `HIV1` and `HTLV1`), with no UMI or replicate confirmation.
- Herpesviruses are excluded from the default viral evidence tiers (with a >=50% breadth backstop), so absence at default tiers is not evidence of absence for herpesviruses; check `all_rows=true` or `microbe_tier="any"` when looking specifically for herpesviruses.
- Low-breadth bacterial rows are only modestly enriched over reagent and skin-flora background, and high-breadth rows more so. Report the `tier` with every count.
- Culture contaminants (such as Mycoplasma) and vector-derived *E. coli* signal dominate raw bacterial counts. Report `class`, `is_background` and `is_endogenous` beside every rate.
- `is_endogenous` marks mouse endogenous retroviruses (`MLV`, `MMTV`) — indicating host genome signal in mouse or murine/retroviral-vector carryover when seen in human, not infection (and lentiviral vectors / `HIV1` / `HTLV1` are similarly held to the 50% gate).
- `spike_in_control` (PhiX), `negative_control` and `bacterial_background` are controls or reagent flora. Keep them out of viral and bacterial totals.
- NULL or `measurable` false means unmeasured, not absent. An empty list (`[]`) means measured and nothing found. Only the empty list supports an absence call.
- `kmer_mass` is a relative proxy within one run. Do not report it as an absolute read count.

## Example requests

- "List cervical single-cell RNA-seq samples with HPV quantification."
- "Which organisms show up most often in human gut tissue samples, and which are likely contaminants?"
- "Which human tissues carry SARS-CoV-2 reads, and at what rate?"
- "Check GSE123456 for Mycoplasma or background reagent contamination across all panel organisms."

## Explaining results

State the `cohort`, `tier` and filters used, the number of samples and studies, and the caveat in one plain sentence. For a biologist, that is usually "these samples contain sequences matching X, which is consistent with but does not prove its presence".

## Troubleshooting

- Cohort is far smaller than expected: the study or sample was never scanned, so this is a floor.
- 504 timeout on a broad microbe query: narrow with `organism` or `tissue` and retry.
- 404 on `get_project_single_cell`: the study is not in Pentimento.

## References

- seqout Pentimento documentation: https://seqout.org/mcp
