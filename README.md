# IBCEW 2026 — Introduction to Linux for Bioinformatics Workshop Track

**Trainers**
1. Isaac Abegunde
2. Oluwagbadurami John
3. Olabode Onile-ere

This repository contains materials for the Introduction to Linux for Bioinformatics Workshop Track at the 2026 International Biotechnology Conferene Workshop & Exhibition held 8th June 2026 at Covenant University. The workshop is designed to equip biologists with essential command-line skills for bioinformatics data analysis.

A 1-day, 6-hour hands-on workshop for biologists with little or no prior command-line experience. All exercises run on JupyterHub so every participant starts with an identical terminal environment.

---

## Workshop Modules

| # | Module | Topics |
|---|--------|--------|
| 1 | [The Molecular Biologist's Digital Currency](modules/01_fasta_fastq.md) | FASTA & FASTQ formats, Phred scores, directory map |
| 2 | [Stepping into the Terminal](modules/02_navigation.md) | `pwd`, `ls`, `cd`, `~`, survival shortcuts |
| 3 | [Dissecting the Files](modules/03_file_inspection.md) | `head`, `tail`, `less`, `zcat`, wildcards |
| 4 | [Simple Extraction & Read Counting](modules/04_counting.md) | `grep`, `wc -l`, pipes, the ÷4 trick |
| 5 | [A Bioinformatician's First Move](modules/05_grand_finale.md) | `seqkit stats`, `fastqc`, `rm` safety, `history` |

---

## Training Data

Raw sequencing files live in `Training/` (excluded from git via `.gitignore`). The directory contains:

- **`Training/long_reads/`** — Oxford Nanopore FASTQ files (`barcode57.fastq`, `barcode58.fastq`, `sample3.fastq`)
- **`Training/short_reads/paired/`** — Illumina paired-end reads (`SRR1553607_1.fastq`, `SRR1553607_2.fastq`)
- **`Training/short_reads/unpaired/`** — Illumina 16S amplicon reads, gzip-compressed, Case/Healthy cohorts (`SRR11282407`–`SRR11282413`)

Instructors: see the data download script at `Training/short_reads/unpaired/download.sh` for SRA accessions.

---

## Prerequisites

- Access to the workshop JupyterHub instance (no local installation required)
- No prior command-line experience needed
- Tools pre-installed in the environment: `seqkit` (v2.8.2+), `fastqc` (v0.11.9+)

---

## Repository Structure

```
.
├── README.md
├── .gitignore
└── modules/
    ├── 01_fasta_fastq.md
    ├── 02_navigation.md
    ├── 03_file_inspection.md
    ├── 04_counting.md
    └── 05_grand_finale.md
```

---
