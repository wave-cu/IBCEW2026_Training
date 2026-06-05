# Module 1 — The Molecular Biologist's Digital Currency (FASTA & FASTQ)

**Module Objective:** Understand the FASTA and FASTQ plain-text file formats so that every file in the `Training/` directory is immediately readable and interpretable.

---

## Conceptual Background

### Plain text vs. the Word/Excel trap

When you open a `.docx` or `.xlsx` file, you are opening a **binary** format — a compressed archive of XML, images, and formatting codes that only Microsoft Office (or compatible software) can decode. If you try to read it in a terminal, you will see a wall of garbled characters.

Bioinformatics runs on **plain text**. Every `.fastq`, `.fasta`, `.gff`, and `.bed` file you will ever encounter is just characters you can read with your eyes — no special software required to open them. This is a deliberate and important design choice: plain text files can be inspected, processed, and piped between tools instantly, on any computer on Earth, without a licence.

> **Analogy:** A Word document is a sealed letter in an envelope. A plain-text file is a postcard — anyone can read it without opening anything.

---

## The FASTA Format

FASTA is the simplest sequence format. It has exactly two parts per record:

```
>sequence_identifier  optional description text
ACTGACTGACTGACTGNNNNACTGACTGACTGACTG
```

| Line | Symbol | Meaning |
|------|--------|---------|
| Header | `>` | The `>` symbol **always** signals a new sequence record. Everything after it on the same line is the identifier and optional description. |
| Sequence | (none) | One or more lines of raw nucleotide or amino acid sequence. |

A multi-record FASTA file simply stacks these pairs:

```
>gene_1  Homo sapiens BRCA1
ATGACTAAGTTAGCGATCGATCGATCG
>gene_2  Homo sapiens TP53
ATGCCCAGCAAGTTAGCGATCGATCG
```

---

## The FASTQ Format — Four Lines, One Read

FASTQ extends FASTA by bundling **quality scores** alongside each sequence. A single sequencing read always occupies **exactly 4 lines**. This is non-negotiable and forms the basis of read counting tricks you will learn in Module 4.

Here is the first read from `barcode57.fastq` (an Oxford Nanopore long read):

```
Line 1  @5832c8b6-696e-46cd-be8d-73b789952b4e  st:Z:2024-06-27T02:52:17.771+00:00  RG:Z:...dna_r10.4.1_e8.2_400bps_sup@v4.3.0
Line 2  ATGACAATGTGTATGGCTGTTTTGTGCTGTATCTCCCTCCGCGGAAGTTCGGCGGAGGTTCGGCGG...
Line 3  +
Line 4  DFDLJIMPLQOKLJ>>>>>IISJJLGHMRHPNMKGJPGBA9:FJEFCCD755558775642*(((/:;...
```

And the first read from `SRR1553607_1.fastq` (an Illumina short read, shown in full at 101 bp):

```
Line 1  @SRR1553607.1 1 length=101
Line 2  GTTAGCGTTGTTGATCGCGACGCAACAACTGGTAAAGAATCTGGAAGAAGGATATCAGTTCAAACGCTCAAGCGAGATGATGGATATTTTTGAACGACTCA
Line 3  +SRR1553607.1 1 length=101
Line 4  BB@FFFFFHHHHHJJJJJJJJJJJJJJJJJJJGHIJJJJJJJJJHHHHHFFFFFEEEEEEEEEDDDDDDDDDDDDDDDDDEDDDDEDEEEDDDDDDDDDDD
```

**Anatomy of each line:**

| Line | Starts with | Contains |
|------|------------|---------|
| **1 — Read ID** | `@` | A unique identifier. For Nanopore, it is a UUID plus run metadata. For Illumina, it is an SRA accession or instrument flowcell coordinate. |
| **2 — Sequence** | A, T, G, C, N | The nucleotide sequence. Illumina length is fixed (101 bp here). Nanopore length varies enormously. |
| **3 — Separator** | `+` | A mandatory `+` sign. It may optionally repeat the read ID, or just be a bare `+`. |
| **4 — Quality** | Encoded characters | One ASCII character per base encoding the **Phred quality score** — the sequencer's confidence in each base call. |

---

## Commands & Code Blocks

You do not need any special command to *read* about FASTQ format — it is plain text. But to see the structure in real data, `head` (covered in Module 3) is your tool. For reference:

```bash
head -n 4 ~/Training/long_reads/barcode57.fastq
```

```
@5832c8b6-696e-46cd-be8d-73b789952b4e	st:Z:2024-06-27T02:52:17.771+00:00	RG:Z:fba2136ff67b57066e5c7e23383eba9e075ff2b2_dna_r10.4.1_e8.2_400bps_sup@v4.3.0
ATGACAATGTGTATGGCTGTTTTGTGCTGTATCTCCCTCCGCGGAAGTTCGGCGGAGGTTCGGCGGATGGATTATTCCGTGACTTCCTGATACGGACTAGCGCAGGACCGTGGGGAAGAATGAGGGGTGATGTAATCGAACTGATATCAATCCAGCACGACTATTAAACCTCAACTTCTGACTTCTTTTAACGATTGTGATTTATGTTCCGACAAACGCTCTTCAAACGCAATCCCATTACCACAATCCAGAACTACACAAAAACAGCCAGGATGTCGCTGAAGGTATGCTATACAACCTAGGATA
+
DFDLJIMPLQOKLJ>>>>>IISJJLGHMRHPNMKGJPGBA9:FJEFCCD755558775642*(((/:;@ABGEJKHDA??DDECE88D=7200...021+++.,+)(+,***04ACEDCB=<;>CCFFFHSHPIHHJGEEFHOJKLSKHJJPJJOOKHKFEFEEB===<;;)((((*&&%%%'+((*--2;GCCFDENLKRKJKSFFFFEFGKFGLIGDEA@BCCEKIKG32222KIIHHGJINIMJJKIMGHJSLMJINGLGFEGEGNKJGIJJSHEEDDJHQQSINMMNGGAA440.1//007A
```

`head -n 4` requests exactly 4 lines — one complete FASTQ record.

---

## Phred Quality Scores — Explained Simply

The sequencer is not always certain which base it read. Phred scores express the **probability of an error**, encoded as a single ASCII character so the quality line stays exactly the same length as the sequence line.

| ASCII Character | Phred Score | Error Probability | Interpretation |
|----------------|-------------|-------------------|----------------|
| `!` | 0 | 1 in 1 | Certain error — ignore this base |
| `+` | 10 | 1 in 10 | 90% accurate |
| `5` | 20 | 1 in 100 | 99% accurate |
| `F` | 37 | 1 in 5,000 | Very good Illumina base |
| `I` | 40 | 1 in 10,000 | Excellent quality |

> **Rule:** Higher character (further along the ASCII table) = higher Phred score = sequencer is more confident = better base call.

In the Illumina example above, the long string of `J` characters represents Phred ~41 — near-perfect base calls. The `B` and `@` characters at the very start represent lower quality (Phred ~33) — common at the beginning of reads where the sequencer is still stabilising signal.

---

## Mapping Your Data

Looking at the directory tree, you can answer biological questions from the filenames alone:

```
~/Training/
├── long_reads/
│   ├── barcode57.fastq          (25 MB  | Oxford Nanopore | 8,567 reads  | avg 1,421 bp)
│   ├── barcode58.fastq          (28 MB  | Oxford Nanopore | 9,196 reads  | avg 1,475 bp)
│   └── sample3.fastq            (4.8 MB | Oxford Nanopore | 2,970 reads  | avg   823 bp)
└── short_reads/
    ├── paired/
    │   ├── SRR1553607_1.fastq   (54 MB  | Illumina PE     | 203,445 reads | 101 bp fixed)
    │   └── SRR1553607_2.fastq   (54 MB  | Illumina PE     | 203,445 reads | 101 bp fixed)
    └── unpaired/
        ├── SRR11282407_Case.fastq.gz     (1.1 MB | Illumina 16S | 7,054 reads  | avg 427 bp)
        ├── SRR11282408_Healthy.fastq.gz  (1.1 MB | Illumina 16S | 5,392 reads  | avg 410 bp)
        ├── SRR11282409_Healthy.fastq.gz  (594 KB | Illumina 16S | 3,716 reads  | avg 411 bp)
        ├── SRR11282410_Case.fastq.gz     (1.4 MB | Illumina 16S | 9,115 reads  | avg 426 bp)
        ├── SRR11282411_Healthy.fastq.gz  (693 KB | Illumina 16S | 4,058 reads  | avg 417 bp)
        ├── SRR11282412_Case.fastq.gz     (1.5 MB | Illumina 16S | 9,210 reads  | avg 413 bp)
        └── SRR11282413_Healthy.fastq.gz  (1.3 MB | Illumina 16S | 8,357 reads  | avg 427 bp)
```

| Dataset | Technology | What it tells you |
|---------|-----------|-------------------|
| `barcode57` / `barcode58` | Oxford Nanopore | Two barcoded samples from the same flow cell run. Barcodes allow multiple samples to share one run and be separated computationally afterwards. |
| `SRR1553607_1` + `_2` | Illumina paired-end | One library, read from both ends of each fragment. The `_1` and `_2` files are partners — they must always contain the same number of reads (203,445 here) and be processed together. |
| `SRR11282407_Case` etc. | Illumina 16S amplicon | A microbiome study. `_Case` = patient with condition, `_Healthy` = control. Read lengths (~410–427 bp) match Illumina MiSeq V3-V4 16S amplicon sequencing. The `.gz` extension means they are compressed — you will learn to read them in Module 3. |

---

## Guided Example — Reading the Technology from the Header

Open a terminal, navigate to the Training directory, and run:

```bash
head -n 1 ~/Training/long_reads/barcode57.fastq
```

```
@5832c8b6-696e-46cd-be8d-73b789952b4e	st:Z:2024-06-27T02:52:17.771+00:00	RG:Z:fba2136ff67b57066e5c7e23383eba9e075ff2b2_dna_r10.4.1_e8.2_400bps_sup@v4.3.0
```

Now run:

```bash
head -n 1 ~/Training/short_reads/paired/SRR1553607_1.fastq
```

```
@SRR1553607.1 1 length=101
```

**What these headers reveal:**

- The Nanopore header contains `dna_r10.4.1_e8.2_400bps_sup@v4.3.0` — the exact basecalling model used. It also records the timestamp of the read (`2024-06-27T02:52:17`). This level of metadata is embedded in every single read.
- The Illumina header is much simpler: an SRA accession number, a read number, and a fixed length declaration. The `length=101` is constant across all reads in this file.
- The `@` at the start of both is the FASTQ Line 1 marker — this is the only consistent thing across all FASTQ files regardless of technology.

---

## Hands-on Exercise

> **Task:** Without running any commands yet, answer these questions by reading the directory map above:
>
> 1. How many lines would a FASTQ file with exactly 10 reads contain?
> 2. `SRR1553607_1.fastq` and `SRR1553607_2.fastq` have the same number of reads. What is that number, and why must they always match?
> 3. Which file in the `unpaired/` directory has the most reads? Which has the fewest?
> 4. The `long_reads/barcode57.fastq` file has an average read length of 1,421 bp. The `short_reads/paired/SRR1553607_1.fastq` reads are 101 bp fixed. Roughly how many times longer is the average Nanopore read than a single Illumina read?

<details>
<summary>Click here for solution</summary>

**1.** 10 reads × 4 lines per read = **40 lines**.

**2.** Both files contain **203,445 reads**. They must always match because paired-end files represent the two ends of the same physical DNA fragments. Read number 1 in `_1` is paired with read number 1 in `_2`. If the counts differ, the pairing is broken and most downstream tools will fail or produce incorrect results.

**3.** Most reads: `SRR11282412_Case.fastq.gz` with **9,210 reads**. Fewest reads: `SRR11282409_Healthy.fastq.gz` with **3,716 reads**.

**4.** 1,421 ÷ 101 ≈ **14×**. A single average Nanopore read in this dataset is roughly 14 times longer than a single Illumina read. This is why long-read sequencing can span entire genes in one continuous read, while short reads must be assembled from many overlapping fragments.

</details>

---

[← Back to README](../README.md) | [Next: Module 2 — Navigation →](02_navigation.md)
