# seqout-skills

Claude Code plugin for [seqout.org](https://seqout.org). It connects the seqout MCP server and adds twelve skills for finding, checking, retrieving and loading public sequencing data from GEO, SRA, ENA, DDBJ, ArrayExpress and GSA. The MCP server is read-only and needs no account or API key.

Add it to your Claude: https://claude.ai/directory/seqout

## Install

```
/plugin marketplace add saketlab/seqout-skills
/plugin install seqout@seqout
```

The plugin registers the MCP server at `https://seqout.org/api/mcp`. Local testing: `claude --plugin-dir ~/github/seqout-skills`.

## Skills

| Skill | Use it to | Example request |
|---|---|---|
| `seqout-find-datasets` | Turn a research question into a deduplicated list of studies. | "Mouse hippocampus RNA-seq after chronic stress since 2021." |
| `seqout-resolve-accessions` | Identify any accession and convert between GSE, SRP, PRJNA and other archive names. | "Which SRA project matches GSE123456?" |
| `seqout-assess-dataset` | Judge whether one study is reusable and what to watch for. | "Is GSE123456 usable for differential expression reanalysis?" |
| `seqout-build-cohort` | Build a sample-level cohort across studies and check it for batch and duplicate problems. | "Female human liver samples over 50 with cirrhosis." |
| `seqout-download-prepare` | Plan sized downloads, checksums, scripts and sample sheets for a study. | "How big is PRJNA000000 in FASTQ, and give me a download script?" |
| `seqout-explore-disease-tissue` | See what data exists for a disease, rare disease or tissue, with fuzzy ontology search and synonyms. | "What public data exists on Marfan syndrome?" |
| `seqout-single-cell-long-read` | Find single-cell, spatial, long-read and CRISPR/drug perturbation studies and read their quality metrics. | "Human lung 10x 5' studies with raw FASTQ and cell counts." |
| `seqout-microbe-signals` | Look for viruses, bacteria and contamination in read-derived detections, with cohort and provenance caveats. | "Which cervical cancer scRNA-seq studies have HPV16 detections?" |
| `seqout-papers-authors` | Go from a paper or author to datasets, and get citations and BibTeX. | "Find datasets linked to PMID 35123456 and give me BibTeX." |
| `seqout-archive-stats` | Answer growth, organism, platform, annotation-coverage and country questions. | "How has Oxford Nanopore data grown by month?" |
| `seqout-load-counts` | Load GEO, ArrayExpress and GEA counts matrices, spatial, multimodal and scATAC fragments into AnnData or Seurat *(requires local `seqout` Python/R client or CLI)*. | "Load GSE297547 into an AnnData file with gene symbols." |
| `seqout-cli-parquet` | Configure the local `seqout` CLI and `aria2c`, run local `--norm` LLM normalization, script Python/R helpers and query offline Parquet dumps with DuckDB SQL *(requires local `seqout` install)*. | "Count human RNA-seq studies with >=20 samples by country in DuckDB SQL." |

Start with `seqout-find-datasets` for a research question, `seqout-resolve-accessions` if you already have an accession, or `seqout-load-counts` to read processed matrices directly into Python or R.
