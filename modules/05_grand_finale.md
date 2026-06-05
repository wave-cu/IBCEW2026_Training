# Module 5 — Grand Finale: A Bioinformatician's First Move

**Module Objective:** Run a real QC pipeline — summary statistics with `seqkit stats` and quality visualisation with `fastqc` — then understand the critical safety rules around file deletion and the `history` command as a gateway to scripting.

---

## Conceptual Background — The Entry Point of Every Pipeline

No matter the experiment — RNA-seq, whole-genome sequencing, metagenomics, or 16S amplicon profiling — a bioinformatician's **first move** is always the same: look at the data before touching it. Raw sequencing data can arrive with adapter contamination, unexpected length distributions, or quality degradation at read ends. A 10-minute QC session now prevents hours of debugging later.

Today you will perform the two most fundamental QC steps on the `Training/` data:

1. **`seqkit stats`** — summary statistics in seconds (read counts, lengths, totals)
2. **`fastqc`** — per-base quality score visualisation and adapter detection

---

## Step 1 — Summary Statistics with `seqkit stats`

`seqkit` is a comprehensive toolkit for manipulating sequence files. Its `stats` subcommand reads any number of FASTQ or FASTA files and returns a summary table.

```bash
cd ~/Training
seqkit stats long_reads/*.fastq short_reads/paired/*.fastq
```

```
file                                    format  type  num_seqs     sum_len  min_len  avg_len  max_len
long_reads/barcode57.fastq              FASTQ   DNA      8,567  12,176,650        3  1,421.3   34,441
long_reads/barcode58.fastq              FASTQ   DNA      9,196  13,567,398       13  1,475.4   43,663
long_reads/sample3.fastq                FASTQ   DNA      2,970   2,445,251      200    823.3    2,182
short_reads/paired/SRR1553607_1.fastq   FASTQ   DNA    203,445  20,547,945      101      101      101
short_reads/paired/SRR1553607_2.fastq   FASTQ   DNA    203,445  20,547,945      101      101      101
```

**Reading the table — the biological story in five rows:**

| Observation | Biological Meaning |
|------------|-------------------|
| `avg_len` for long reads: **823–1,475 bp** | Oxford Nanopore reads are long and variable. A single read can span an entire gene. |
| `avg_len` for Illumina: **exactly 101 bp** | Illumina reads are short and uniform. Every read in this library is the same length — a hallmark of fixed-cycle Illumina chemistry. |
| `max_len` for `barcode58.fastq`: **43,663 bp** | A single Nanopore read nearly 44 kb long — long enough to span most complete bacterial operons. |
| `min_len` for `barcode57.fastq`: **3 bp** | A handful of very short reads — likely adapter dimers or sequencing noise. These are filtered in preprocessing. |
| `num_seqs` for `SRR1553607_1` and `_2`: **identical (203,445)** | Confirms the paired-end library is intact. |

> **The headline insight:** The `avg_len` column alone tells you which sequencing technology produced the data and whether the results are plausible — without opening a single file manually.

Now run the same command on the compressed 16S amplicon data:

```bash
seqkit stats short_reads/unpaired/*.fastq.gz
```

```
file                                              format  type  num_seqs   sum_len  min_len  avg_len  max_len
short_reads/unpaired/SRR11282407_Case.fastq.gz     FASTQ   DNA      7,054  3,010,248      402    426.7      445
short_reads/unpaired/SRR11282408_Healthy.fastq.gz  FASTQ   DNA      5,392  2,212,276      399    410.3      476
short_reads/unpaired/SRR11282409_Healthy.fastq.gz  FASTQ   DNA      3,716  1,527,935      354    411.2      453
short_reads/unpaired/SRR11282410_Case.fastq.gz     FASTQ   DNA      9,115  3,886,746      338    426.4      466
short_reads/unpaired/SRR11282411_Healthy.fastq.gz  FASTQ   DNA      4,058  1,692,143      373      417      445
short_reads/unpaired/SRR11282412_Case.fastq.gz     FASTQ   DNA      9,210  3,805,060      335    413.1      444
short_reads/unpaired/SRR11282413_Healthy.fastq.gz  FASTQ   DNA      8,357  3,567,096      326    426.8      444
```

**What the biology tells you:** Average lengths of ~410–427 bp are consistent with Illumina MiSeq 16S rRNA V3-V4 amplicon sequencing. The read depth varies substantially — `SRR11282409_Healthy` has only 3,716 reads while `SRR11282412_Case` has 9,210. In a real microbiome study, samples below a minimum read count threshold are often excluded from downstream diversity analyses or rarefied to a common depth.

---

## Step 2 — Per-Base Quality with FastQC

`seqkit stats` tells you *how many* reads and *how long* they are. **FastQC** tells you *how good* those reads are — flagging adapter contamination, per-base quality drops, GC content anomalies, and more.

Run FastQC on the paired-end reads:

```bash
cd ~/Training/short_reads/paired
fastqc SRR1553607_1.fastq SRR1553607_2.fastq
```

```
Started analysis of SRR1553607_1.fastq
Approx 5% complete for SRR1553607_1.fastq
Approx 10% complete for SRR1553607_1.fastq
...
Analysis complete for SRR1553607_1.fastq
Started analysis of SRR1553607_2.fastq
...
Analysis complete for SRR1553607_2.fastq
```

FastQC creates two output files per input:

```bash
ls -lh *_fastqc*
```

```
-rw-r--r-- 1 student student 620K SRR1553607_1_fastqc.html
-rw-r--r-- 1 student student 386K SRR1553607_1_fastqc.zip
-rw-r--r-- 1 student student 615K SRR1553607_2_fastqc.html
-rw-r--r-- 1 student student 381K SRR1553607_2_fastqc.zip
```

### Viewing the Report in JupyterHub

1. Click the **folder icon** in the left sidebar to open the file browser.
2. Navigate to `Training/short_reads/paired/`.
3. Double-click `SRR1553607_1_fastqc.html`.
4. JupyterHub will open it in a new browser tab.

**Key sections to examine:**

| FastQC Module | Green ✓ | Red ✗ |
|---------------|---------|-------|
| Per Base Sequence Quality | Quality stays above 28 across all positions | Quality drops sharply at read ends — consider trimming |
| Per Sequence Quality Scores | Most reads cluster at Q30 or higher | Many low-quality reads — possible run failure |
| Adapter Content | No adapters detected | Adapters present — must trim before alignment |
| Per Base N Content | Very few N bases | High N fraction — poor signal during sequencing |

Run FastQC on the 16S amplicon data using the wildcard from Module 3:

```bash
fastqc ~/Training/short_reads/unpaired/*Case*.fastq.gz
```

This will generate an HTML report for every Case sample in one command — no need to type each filename individually.

---

## The Ultimate Safety Warning — `rm` and the Point of No Return

You now know enough to be genuinely productive — and genuinely dangerous. Before you learn the `rm` command, you must understand one absolute truth about Linux:

---

> ### ⚠️ CRITICAL: LINUX HAS NO RECYCLE BIN
>
> When you delete a file with `rm`, it is **gone immediately and permanently**. There is no Recycle Bin, no Trash Can, no Undo. The file is unlinked from the filesystem instantly.
>
> On Windows and macOS, deleting a file moves it to a temporary holding area. **Linux does not work this way.** `rm` is final.

---

**Safe use of `rm` — removing temporary output files:**

```bash
# Remove the zip files — we only need the HTML reports
rm SRR1553607_1_fastqc.zip SRR1553607_2_fastqc.zip
```

Always be **specific**. Name exactly the files you want to delete. Verify with `ls` first if you are uncertain.

---

> ### ☠️ LETHAL COMMAND — DO NOT RUN THIS
>
> ```bash
> rm -rf ~
> ```
>
> This command **instantly and silently deletes your entire home directory** — every file, every folder, every result, every script you have ever created on this system.
>
> | Flag | Meaning |
> |------|---------|
> | `rm` | Remove files |
> | `-r` | **Recursively** descend into every subdirectory |
> | `-f` | **Force** — no warnings, no confirmation prompts, no mercy |
> | `~` | Your home directory |
>
> The terminal will not ask "Are you sure?" It will simply execute and when it finishes, everything is gone. There is no recovery without a backup.
>
> **Equally fatal variants:**
> - `rm -rf ~/` (trailing slash, same result)
> - `rm -rf /` (attempts to delete the entire operating system — modern Linux blocks this with a safeguard, but do not rely on it)
>
> The `-rf` flags are valid and useful for deleting a known temporary directory you created. The danger is combining them carelessly with `~`, `/`, or an untested wildcard.

---

## Looking Ahead — Your History Is a Script Waiting to Happen

Every command you typed today was silently recorded. The `history` command reveals it all:

```bash
history
```

```
    1  cd
    2  pwd
    3  ls -lh ~/Training
    4  cd ~/Training/long_reads
    5  ls -lh
    6  head -n 4 barcode57.fastq
    7  tail -n 4 barcode57.fastq
    8  head -n 4 ~/Training/short_reads/paired/SRR1553607_1.fastq
    9  cd ~/Training/short_reads/unpaired
   10  zcat SRR11282407_Case.fastq.gz | head -n 4
   11  ls *Case*
   12  ls *Healthy*
   13  wc -l ~/Training/long_reads/barcode57.fastq
   14  zcat SRR11282407_Case.fastq.gz | wc -l
   15  grep -c "^@SRR" ~/Training/short_reads/paired/SRR1553607_1.fastq
   16  cd ~/Training
   17  seqkit stats long_reads/*.fastq short_reads/paired/*.fastq
   18  seqkit stats short_reads/unpaired/*.fastq.gz
   19  cd short_reads/paired
   20  fastqc SRR1553607_1.fastq SRR1553607_2.fastq
```

This ordered list is the **raw ingredient of a shell script**. A shell script is simply a text file containing these commands, executed in sequence. In the advanced online training series you will take this history, wrap it in a `.sh` file, add variables for sample names, and turn today's manual steps into a fully automated, reproducible pipeline that runs with a single command.

Every expert bioinformatician started exactly where you are today.

---

## Guided Example — Comparing Cohorts at a Glance

Use `seqkit stats` with a wildcard to compare only the Case samples:

```bash
cd ~/Training
seqkit stats short_reads/unpaired/*Case*.fastq.gz
```

```
file                                           format  type  num_seqs   sum_len  min_len  avg_len  max_len
short_reads/unpaired/SRR11282407_Case.fastq.gz  FASTQ   DNA      7,054  3,010,248      402    426.7      445
short_reads/unpaired/SRR11282410_Case.fastq.gz  FASTQ   DNA      9,115  3,886,746      338    426.4      466
short_reads/unpaired/SRR11282412_Case.fastq.gz  FASTQ   DNA      9,210  3,805,060      335    413.1      444
```

Then immediately compare the Healthy cohort:

```bash
seqkit stats short_reads/unpaired/*Healthy*.fastq.gz
```

```
file                                              format  type  num_seqs   sum_len  min_len  avg_len  max_len
short_reads/unpaired/SRR11282408_Healthy.fastq.gz  FASTQ   DNA      5,392  2,212,276      399    410.3      476
short_reads/unpaired/SRR11282409_Healthy.fastq.gz  FASTQ   DNA      3,716  1,527,935      354    411.2      453
short_reads/unpaired/SRR11282411_Healthy.fastq.gz  FASTQ   DNA      4,058  1,692,143      373      417      445
short_reads/unpaired/SRR11282413_Healthy.fastq.gz  FASTQ   DNA      8,357  3,567,096      326    426.8      444
```

In two commands, you have a full cohort-level read depth comparison. `SRR11282409_Healthy` stands out with only 3,716 reads — you would flag this sample for review before any downstream analysis.

---

## Hands-on Exercise

> **Challenge:** Run `seqkit stats` on **all files** in `Training/` (both long reads and all short reads) using a single command with wildcards. Then, using what you know from Modules 3 and 4, manually verify the read count for `sample3.fastq` using `wc -l` and the ÷ 4 trick.

<details>
<summary>Click here for solution</summary>

Run stats on everything at once:

```bash
cd ~/Training
seqkit stats long_reads/*.fastq short_reads/paired/*.fastq short_reads/unpaired/*.fastq.gz
```

```
file                                              format  type  num_seqs     sum_len  min_len  avg_len  max_len
long_reads/barcode57.fastq                         FASTQ   DNA      8,567  12,176,650        3  1,421.3   34,441
long_reads/barcode58.fastq                         FASTQ   DNA      9,196  13,567,398       13  1,475.4   43,663
long_reads/sample3.fastq                           FASTQ   DNA      2,970   2,445,251      200    823.3    2,182
short_reads/paired/SRR1553607_1.fastq              FASTQ   DNA    203,445  20,547,945      101      101      101
short_reads/paired/SRR1553607_2.fastq              FASTQ   DNA    203,445  20,547,945      101      101      101
short_reads/unpaired/SRR11282407_Case.fastq.gz     FASTQ   DNA      7,054   3,010,248      402    426.7      445
short_reads/unpaired/SRR11282408_Healthy.fastq.gz  FASTQ   DNA      5,392   2,212,276      399    410.3      476
short_reads/unpaired/SRR11282409_Healthy.fastq.gz  FASTQ   DNA      3,716   1,527,935      354    411.2      453
short_reads/unpaired/SRR11282410_Case.fastq.gz     FASTQ   DNA      9,115   3,886,746      338    426.4      466
short_reads/unpaired/SRR11282411_Healthy.fastq.gz  FASTQ   DNA      4,058   1,692,143      373      417      445
short_reads/unpaired/SRR11282412_Case.fastq.gz     FASTQ   DNA      9,210   3,805,060      335    413.1      444
short_reads/unpaired/SRR11282413_Healthy.fastq.gz  FASTQ   DNA      8,357   3,567,096      326    426.8      444
```

Verify `sample3.fastq` manually:

```bash
wc -l long_reads/sample3.fastq
```

```
11880 long_reads/sample3.fastq
```

11,880 ÷ 4 = **2,970 reads**. Matches `seqkit stats` exactly. ✓

</details>

---

## Quick Reference Card

```
SURVIVAL
  Ctrl + C          Abort a running command
  clear             Wipe the terminal screen
  q                 Quit a pager (less, man, etc.)

NAVIGATION
  pwd               Print current directory
  ls -lh <dir>      List contents with human-readable sizes
  cd <path>         Change into a directory
  cd                Return to home directory instantly
  cd -              Toggle back to the previous directory
  ~                 Shorthand for your home directory

FILE INSPECTION
  head -n N <file>  Show first N lines
  tail -n N <file>  Show last N lines
  less <file>       Scroll through a file interactively
  zcat <file.gz>    Stream a gzip-compressed file
  zless <file.gz>   Scroll through a compressed file interactively
  ls *pattern*      List files matching a wildcard

COUNTING
  wc -l <file>          Count lines in a file
  grep "^@" <file>      Print FASTQ header lines
  grep -c "^@" <file>   Count FASTQ header lines
  zcat f.gz | wc -l     Count lines in a compressed file
  lines ÷ 4 = reads     The FASTQ read count trick

QC TOOLS
  seqkit stats <files>  Summary statistics for FASTQ/FASTA
  fastqc <files>        Per-base quality and adapter reports

SAFETY
  rm <file>         Delete a file — PERMANENT, NO UNDO
  NEVER: rm -rf ~   Destroys your entire home directory instantly
```

---

[← Module 4: Read Counting](04_counting.md) | [← Back to README](../README.md)
