# Module 4 — Simple Extraction & Read Counting

**Module Objective:** Count the exact number of sequencing reads in any FASTQ file using `grep`, `wc -l`, and the Bioinformatician's Trick — no scripting required.

---

## Conceptual Background — The Pipe `|`

Before learning the counting tools, you need one concept: **the pipe**.

The vertical bar `|` connects two commands. The output of the command on the **left** is fed directly as input to the command on the **right**, without writing any intermediate file to disk.

```
command_1 | command_2
```

> **Analogy:** Think of it as a physical pipe in a laboratory. Liquid flowing out of one flask goes straight into the next. Nothing hits the bench — it flows directly through.

You already used a pipe in Module 3 (`zcat file.gz | head -n 4`). Today you will use pipes for counting.

---

## `grep` — Find Lines Matching a Pattern

`grep` searches a file and prints only the lines that match a given pattern.

```bash
grep "pattern" filename
```

In FASTQ files, every read header starts with `@`. For the Illumina SRA files, headers also start with `@SRR`. The `^` symbol anchors the match to the **start of the line**, preventing false matches against `@` characters that can legitimately appear in quality score lines.

```bash
cd ~/Training/short_reads/paired
grep "^@SRR" SRR1553607_1.fastq | head -n 5
```

```
@SRR1553607.1 1 length=101
@SRR1553607.2 2 length=101
@SRR1553607.3 3 length=101
@SRR1553607.4 4 length=101
@SRR1553607.5 5 length=101
```

For Nanopore files, headers start with `@` followed by a UUID:

```bash
grep "^@" ~/Training/long_reads/barcode57.fastq | head -n 3
```

```
@5832c8b6-696e-46cd-be8d-73b789952b4e	st:Z:2024-06-27T02:52:17.771+00:00	RG:Z:fba2136ff67b57066e5c7e23383eba9e075ff2b2_dna_r10.4.1_e8.2_400bps_sup@v4.3.0
@c6282666-edb1-455f-90a2-1d8a8f2b170c	st:Z:2024-06-27T02:54:40.943+00:00	RG:Z:fba2136ff67b57066e5c7e23383eba9e075ff2b2_dna_r10.4.1_e8.2_400bps_sup@v4.3.0
@0de3adbf-be25-4836-9e73-11f022da34c1	st:Z:2024-06-27T02:54:46.375+00:00	RG:Z:fba2136ff67b57066e5c7e23383eba9e075ff2b2_dna_r10.4.1_e8.2_400bps_sup@v4.3.0
```

### `grep -c` — Count Matches Instead of Printing Them

The `-c` flag tells `grep` to **count** matching lines and print only the number:

```bash
grep -c "^@SRR" SRR1553607_1.fastq
```

```
203445
```

---

## `wc -l` — Count Lines

`wc` stands for **word count**. With the `-l` flag it counts **lines**:

```bash
wc -l ~/Training/long_reads/barcode57.fastq
```

```
34268 /home/student/Training/long_reads/barcode57.fastq
```

```bash
wc -l ~/Training/short_reads/paired/SRR1553607_1.fastq
```

```
813780 /home/student/Training/short_reads/paired/SRR1553607_1.fastq
```

Pass multiple files and `wc -l` reports each one individually plus a grand total:

```bash
wc -l ~/Training/long_reads/barcode57.fastq \
       ~/Training/long_reads/barcode58.fastq \
       ~/Training/long_reads/sample3.fastq
```

```
  34268 /home/student/Training/long_reads/barcode57.fastq
  36784 /home/student/Training/long_reads/barcode58.fastq
  11880 /home/student/Training/long_reads/sample3.fastq
  82932 total
```

---

## The Bioinformatician's Trick — Reads from Lines

Since every FASTQ record is **exactly 4 lines**, the total number of reads is always:

```
reads = total lines ÷ 4
```

| File | Total Lines | ÷ 4 | Reads |
|------|------------|-----|-------|
| `barcode57.fastq` | 34,268 | ÷ 4 | **8,567** |
| `barcode58.fastq` | 36,784 | ÷ 4 | **9,196** |
| `sample3.fastq` | 11,880 | ÷ 4 | **2,970** |
| `SRR1553607_1.fastq` | 813,780 | ÷ 4 | **203,445** |
| `SRR1553607_2.fastq` | 813,780 | ÷ 4 | **203,445** |

The identical line count for `_1` and `_2` confirms the paired library is intact.

### Applying the trick to compressed files

You cannot run `wc -l` directly on a `.gz` file — pipe `zcat` through it first:

```bash
zcat ~/Training/short_reads/unpaired/SRR11282407_Case.fastq.gz | wc -l
```

```
28216
```

28,216 ÷ 4 = **7,054 reads** in `SRR11282407_Case.fastq.gz`.

```bash
zcat ~/Training/short_reads/unpaired/SRR11282410_Case.fastq.gz | wc -l
```

```
36460
```

36,460 ÷ 4 = **9,115 reads** in `SRR11282410_Case.fastq.gz`.

> **Why not just use `grep -c "^@"` on Nanopore files?** The `@` character (ASCII 64) encodes a Phred quality score of 31 — a very common score — and can appear inside quality lines as well as headers. Although anchoring with `^` catches line starts, `wc -l ÷ 4` is mathematically guaranteed to be exact for any valid FASTQ file, regardless of technology.

---

## Guided Example — Counting All Long Reads at Once

```bash
wc -l ~/Training/long_reads/barcode57.fastq \
       ~/Training/long_reads/barcode58.fastq \
       ~/Training/long_reads/sample3.fastq
```

```
  34268 /home/student/Training/long_reads/barcode57.fastq
  36784 /home/student/Training/long_reads/barcode58.fastq
  11880 /home/student/Training/long_reads/sample3.fastq
  82932 total
```

82,932 total lines ÷ 4 = **20,733 long reads** across all three Nanopore files.

Verify the `sample3` count using `grep -c`:

```bash
grep -c "^@" ~/Training/long_reads/sample3.fastq
```

```
2970
```

11,880 ÷ 4 = 2,970. The two methods agree. ✓

---

## Hands-on Exercise

> **Task:** Using the `zcat | wc -l` pipeline and the ÷ 4 trick, count the reads in `SRR11282412_Case.fastq.gz`. Then do the same for `SRR11282409_Healthy.fastq.gz`. Which file has more reads, and by how many?

<details>
<summary>Click here for solution</summary>

```bash
zcat ~/Training/short_reads/unpaired/SRR11282412_Case.fastq.gz | wc -l
```

```
36840
```

36,840 ÷ 4 = **9,210 reads** in `SRR11282412_Case`.

```bash
zcat ~/Training/short_reads/unpaired/SRR11282409_Healthy.fastq.gz | wc -l
```

```
14864
```

14,864 ÷ 4 = **3,716 reads** in `SRR11282409_Healthy`.

**`SRR11282412_Case` has more reads** — 9,210 vs 3,716, a difference of **5,494 reads**. In a microbiome study this difference in sequencing depth would need to be noted in your QC report. Samples with very low read counts (like `SRR11282409_Healthy`) are sometimes excluded from diversity analyses or rarefied to a common depth.

</details>

---

[← Module 3: File Inspection](03_file_inspection.md) | [Next: Module 5 — Grand Finale →](05_grand_finale.md)
