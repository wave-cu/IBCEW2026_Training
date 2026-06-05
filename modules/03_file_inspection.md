# Module 3 — Dissecting the Files (Safe Inspection)

**Module Objective:** Safely inspect the first and last records of any FASTQ file, navigate compressed files without extracting them, and target subsets of files using wildcards.

---

## Conceptual Background — Why We Don't Use `cat` on Sequencing Files

`cat` prints the entire contents of a file to the terminal. For a small text file (a few kilobytes) this is fine. For a 54 MB FASTQ file containing 203,445 reads, `cat SRR1553607_1.fastq` would flood your terminal with 813,780 lines of text for 30+ seconds. You would achieve nothing useful and be forced to hammer `Ctrl + C`.

> **Rule in bioinformatics:** Never `cat` a FASTQ or FASTA file. Use `head`, `tail`, or `less` instead.

---

## `head` — Peek at the Beginning

`head` shows the **first N lines** of a file. The `-n` flag specifies how many.

Because one FASTQ record = exactly 4 lines, using `-n 4` gives you exactly **one complete read record**:

```bash
cd ~/Training/long_reads
head -n 4 barcode57.fastq
```

```
@5832c8b6-696e-46cd-be8d-73b789952b4e	st:Z:2024-06-27T02:52:17.771+00:00	RG:Z:fba2136ff67b57066e5c7e23383eba9e075ff2b2_dna_r10.4.1_e8.2_400bps_sup@v4.3.0
ATGACAATGTGTATGGCTGTTTTGTGCTGTATCTCCCTCCGCGGAAGTTCGGCGGAGGTTCGGCGGATGGATTATTCCGTGACTTCCTGATACGGACTAGCGCAGGACCGTGGGGAAGAATGAGGGGTGATGTAATCGAACTGATATCAATCCAGCACGACTATTAAACCTCAACTTCTGACTTCTTTTAACGATTGTGATTTATGTTCCGACAAACGCTCTTCAAACGCAATCCCATTACCACAATCCAGAACTACACAAAAACAGCCAGGATGTCGCTGAAGGTATGCTATACAACCTAGGATA
+
DFDLJIMPLQOKLJ>>>>>IISJJLGHMRHPNMKGJPGBA9:FJEFCCD755558775642*(((/:;@ABGEJKHDA??DDECE88D=7200...021+++.,+)(+,***04ACEDCB=<;>CCFFFHSHPIHHJGEEFHOJKLSKHJJPJJOOKHKFEFEEB===<;;)((((*&&%%%'+((*--2;GCCFDENLKRKJKSFFFFEFGKFGLIGDEA@BCCEKIKG32222KIIHHGJINIMJJKIMGHJSLMJINGLGFEGEGNKJGIJJSHEEDDJHQQSINMMNGGAA440.1//007A
```

Notice: the sequence on Line 2 is **309 bp** — variable length, typical of Nanopore. The quality string on Line 4 is also 309 characters (one per base).

Compare with the Illumina paired-end file:

```bash
head -n 4 ~/Training/short_reads/paired/SRR1553607_1.fastq
```

```
@SRR1553607.1 1 length=101
GTTAGCGTTGTTGATCGCGACGCAACAACTGGTAAAGAATCTGGAAGAAGGATATCAGTTCAAACGCTCAAGCGAGATGATGGATATTTTTGAACGACTCA
+SRR1553607.1 1 length=101
BB@FFFFFHHHHHJJJJJJJJJJJJJJJJJJJGHIJJJJJJJJJHHHHHFFFFFEEEEEEEEEDDDDDDDDDDDDDDDDDEDDDDEDEEEDDDDDDDDDDD
```

Here the sequence is exactly **101 bp** — every read in this file is the same fixed length.

Use `-n 8` to grab **two records** at once:

```bash
head -n 8 ~/Training/short_reads/paired/SRR1553607_1.fastq
```

```
@SRR1553607.1 1 length=101
GTTAGCGTTGTTGATCGCGACGCAACAACTGGTAAAGAATCTGGAAGAAGGATATCAGTTCAAACGCTCAAGCGAGATGATGGATATTTTTGAACGACTCA
+SRR1553607.1 1 length=101
BB@FFFFFHHHHHJJJJJJJJJJJJJJJJJJJGHIJJJJJJJJJHHHHHFFFFFEEEEEEEEEDDDDDDDDDDDDDDDDDEDDDDEDEEEDDDDDDDDDDD
@SRR1553607.2 2 length=101
GTGTAAGTCTTCTTGATCGCGACGCAACAATTGGTAAAGAATCTGGAAGAAGGATTAAGTTCAAACGCTCAAGCGAGATAATGGATCTTTATGAACGGCTCA
+SRR1553607.2 2 length=101
CCCFFFFFHHHHHJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJIJJJIJJHIJJHHHFFFFFEDDEFEEEDDDDDDDDDDDDDEDDDDDD
```

---

## `tail` — Peek at the End

`tail` works identically to `head` but from the **last N lines** of the file:

```bash
tail -n 4 ~/Training/long_reads/barcode57.fastq
```

```
@4492b0c6-6608-4405-a985-7b409c70ef7d	st:Z:2024-06-27T07:46:29.526+00:00	RG:Z:fba2136ff67b57066e5c7e23383eba9e075ff2b2_dna_r10.4.1_e8.2_400bps_sup@v4.3.0
CCTTCTCAACCGGTATCCACGCCTTCGGTATCCCCGTAAGCACGCTGCGATTCGTGTAGATGCGGGTGGCGTAGATGAGCACAGCGAGGGAGTGTGCGATATACGCGCCAGCAATGAAGAAGATGTTGATGAGCAACTGATTGTCGCGTTGGTAGATTGCGTCCGCGGGCGTGAGCAGGATCAGGATACCAACATCATCACTCGCACCAACATCCCTCGGCCGCGCCTGATACA
+
GMMKLIHSSSPOPJLQSKSSOSESH877644....-1))*<>DCEEHGGF@???@JPJLJHLSKRQLOPMNHEDCDCISM<<<<==>=<67:888;<;9888878:9=>;9866899DBNJJJJDJJECE2212+*(('$$$$$$&)')+++8422230....76:<==?@A100018BFJLIMIISFOMEIJFSKFJMJSIJJOILKFFGCECA;8:CDGHNOHGGG979544
```

This is the **last read** in `barcode57.fastq` — sequenced at `07:46:29`, nearly 5 hours after the first read at `02:52:17`. Nanopore sequencers run continuously, generating reads over hours or even days.

---

## `less` — Interactive Scrolling

When you need to scroll through a file rather than just peek at the ends, use `less`:

```bash
less ~/Training/short_reads/paired/SRR1553607_1.fastq
```

`less` opens a scrollable view. Controls inside it:

| Key | Action |
|-----|--------|
| `↓` or `Enter` | Scroll down one line |
| `Space` | Scroll down one page |
| `↑` | Scroll up one line |
| `b` | Scroll up one page |
| `/pattern` | Search forward for a pattern |
| `n` | Jump to next search match |
| `q` | **Quit** and return to the terminal prompt |

> **If the terminal looks frozen:** you are still inside `less`. Press `q` to exit.

---

## `zcat` and `zless` — Reading Compressed Files

The files in `short_reads/unpaired/` end in `.fastq.gz` — they are gzip-compressed. `head` and `less` will not work on them directly. Use:

- **`zcat`** — like `cat` but decompresses on the fly, streaming output to the terminal
- **`zless`** — like `less` but for compressed files

```bash
cd ~/Training/short_reads/unpaired
zcat SRR11282407_Case.fastq.gz | head -n 4
```

```
@SRR11282407.1 1/1
TGGGGAATATTGCACAATGGGCGCAAGCCTGATGCAGCCATGCCGCGTGTGTGAAGAAGGCCTTATGGTTGTAAAGCACTTTAAGCGAGGAGGAGGCTACTTTAGATAATACCTAGAGATAGTGGACGTTACTCGCAGAATAAGCACCGGCTAACTCTGTGCCAGCAGCCGCGGTAATACAGAGGGTGCAAGCGTTAATCGGAATTACTGGGCGTAAAGCGCACGCAGGCGGTCTGTCAAGTCGGATGTGAAATCCCCGGGCTCAACCTGGGAACTGCATTCGAAACTGGCAGGCTAGAGTCTTGTAGAGGGGGGTAGAATTCCAGGTGTAGCGGTGAAATGCGTAGAGATCTGGAGGAATACCGGTGGCGAAGGCGGCCCCCTGGACAAAGACTGACGCTCAGGTGCGAAAGCGTGGGGAGCAAACA
+
FGGGGEGGGGGGGGGGGGGGGGEGEFGFGGG8EEGGGGGGGFGGGGGGGGGGGGGGFGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGEEFEGGGGCFEFFGGGGGGGGGGGGGFGGGGGGGGGGGGGGGGGGGGGGGGDFFGE...
```

The `|` (pipe) symbol feeds the output of `zcat` directly into `head`. Read this as: *"decompress the file, then show me only the first 4 lines."*

This is a 16S rRNA amplicon read from a **Case** sample. The sequence is ~430 bp — typical for a Illumina MiSeq V3-V4 16S amplicon.

To scroll interactively through a compressed file:

```bash
zless SRR11282408_Healthy.fastq.gz
```

(Press `q` when done.)

---

## The Wildcard `*` — Pattern Targeting

The asterisk `*` matches **any sequence of characters** in a filename. This lets you target a subset of files without typing each name individually.

```bash
cd ~/Training/short_reads/unpaired
ls *Healthy*
```

```
SRR11282408_Healthy.fastq.gz  SRR11282409_Healthy.fastq.gz  SRR11282411_Healthy.fastq.gz  SRR11282413_Healthy.fastq.gz
```

```bash
ls *Case*
```

```
SRR11282407_Case.fastq.gz  SRR11282410_Case.fastq.gz  SRR11282412_Case.fastq.gz
```

```bash
ls *.fastq.gz
```

```
SRR11282407_Case.fastq.gz     SRR11282409_Healthy.fastq.gz  SRR11282411_Healthy.fastq.gz  SRR11282413_Healthy.fastq.gz
SRR11282408_Healthy.fastq.gz  SRR11282410_Case.fastq.gz     SRR11282412_Case.fastq.gz
```

> **Biological relevance:** You can instantly separate the Case and Healthy cohorts using `*Case*` and `*Healthy*`. This wildcard approach scales to hundreds of samples — run QC on every Healthy sample at once with a single command.

---

## Guided Example — Confirming a Paired-End Library is Intact

A paired-end run is only valid if both `_1` and `_2` files have the same first read ID. Let's verify this for `SRR1553607`:

```bash
cd ~/Training/short_reads/paired

# Read 1 — forward
head -n 1 SRR1553607_1.fastq
```

```
@SRR1553607.1 1 length=101
```

```bash
# Read 2 — reverse
head -n 1 SRR1553607_2.fastq
```

```
@SRR1553607.1 1 length=101
```

Both files start with `@SRR1553607.1` — the same read ID. The library is correctly paired.

Now compare the sequences to confirm they are different (they read from opposite ends of the same fragment):

```bash
head -n 2 SRR1553607_1.fastq | tail -n 1
```

```
GTTAGCGTTGTTGATCGCGACGCAACAACTGGTAAAGAATCTGGAAGAAGGATATCAGTTCAAACGCTCAAGCGAGATGATGGATATTTTTGAACGACTCA
```

```bash
head -n 2 SRR1553607_2.fastq | tail -n 1
```

```
TCATTCGTCACATCCCGTTCAACCTGATTGAGTCGTTCAAAAATATCCATCATCTCGCTTGAGCGTTTGAACTGATATCCTTCTTCCAGATTCTTTACCAG
```

Same read ID, different sequences — confirming these are genuinely reading the same fragment from both ends.

---

## Hands-on Exercise

> **Task 1:** Use `head` to display exactly the first two FASTQ records from `barcode58.fastq`. How many lines do you need to request?
>
> **Task 2:** Navigate to `short_reads/unpaired` and use `zcat` piped to `head` to display the first complete record from `SRR11282408_Healthy.fastq.gz`. What is the sequencing instrument identifier in the read header?

<details>
<summary>Click here for solution</summary>

**Task 1:** Two records × 4 lines each = **8 lines**:

```bash
head -n 8 ~/Training/long_reads/barcode58.fastq
```

```
@e6485134-01fd-4a74-90a4-c696b4927296	st:Z:2024-06-27T02:52:41.739+00:00	RG:Z:fba2136ff67b57066e5c7e23383eba9e075ff2b2_dna_r10.4.1_e8.2_400bps_sup@v4.3.0
GAGCGCCTTATGCATAGTTTTTGAGAAAACTAAGTTGTTTTTGTGTATTATCGTATGGAAAAGTCTGTGGAAAAAGCAAAAGAAATCAAGTATTAAAAATTTTATTGAACGTCATATCGGGGAGAATCAAATGGATTTGGTTAAAAATTGTAATACATTTTATTGTTTCTTGTAACAATAAATTTGAAAAAAGAAATTATATAATGGATTCCTTCAGTCGATTTTGTGTTCCGGTATGTCATTGGCGTAAAGCAAGAAAAGATGCATTAGGATTATCGTTAATGATGCAATATATTAAGCAAGAAGAAGATAAGCAATTATTTTGACACTTACGACACCAAACATTACAGATGAGCATTTAGAAAGTGAAATTAAGAATTATAATCATGCCTTTCAAAAGATGTTTAAACGCAAAAAAGTAAATGCGATCACTAAAGGTTATGTAGAAAAAAATTAGAGATAACGTATAACTCAAAGCGTGATGATTATAATCCGCATTTTCATGTTTTGATGGCCGTTAATAAATCATATTTTAAAGATACAAAAGCTTATATTAGTCAAAAAGAATGGTTAAATTTATGGCGAGATGTAACAGGAATTTCTGAAATTACGCAAGTTCATGTTCAAAACTAAGCAAAACC
+
)++,,,,,,85***-.689;@>6566DLLIQGEFJIHKOKSSSMQKIGHGE>====IIMROINS***)(('&&)))0+()('+//.''''''''((/CGFFIOHDDCDFL>>9889:*****CIHFE=7777...
@499de0f2-77f5-4590-b35c-0e825afddd5b	st:Z:2024-06-27T02:54:25.231+00:00	RG:Z:fba2136ff67b57066e5c7e23383eba9e075ff2b2_dna_r10.4.1_e8.2_400bps_sup@v4.3.0
ACGAGAATTGTCGCAATGGCCCTATTTGCGATATTCCTATCTATTATTTTGGAGATTTATAATTCTTGGTTTCTAGATGGAATTTCAATGAATTAGATTTACAGAGTGTCGCAATGGCCC...
+
)++,,,,,,85***-...
```

**Task 2:**

```bash
cd ~/Training/short_reads/unpaired
zcat SRR11282408_Healthy.fastq.gz | head -n 4
```

```
@SRR11282408.1 M01113:125:000000000-CCFMN:1:1101:21829:1275/1
TGGGGAATATTGCACAATGGGGGAAACCCTGATGCAGCGACGCCGCGTGGAGGAAGAAGGTCTTCGGATTGTAAACTCCTGTTGTTGAGGAAGATAATGACGGTACTCAACAAGGAAGTGACGGCTAACTACGTGCCAGCAGCCGCGGTAAAACGTAGGTCACAAGCGTTGTCCGGAATTACTGGGTGTAAAGGGAGCGCAGGCGGAAGGCTAAGTCTGATGTGAAAGCCCGGGGCTCAACCCCGGTACTGCATTGGAAACTGGTCATCTAGAGTGTCGGAGGGGTAAGTGGAATTCCTAGTGTAGCGGTGAAATGCGTAGATATTAGGAGGAACACCAGTGGCGAAGGCGGCTTACTGGACGATAACTGACGCTGAGGCTCGAAAGCGTGGGGAGCAAACA
+
GGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGCFGGFGGGGGEGGGGEFGGGEGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGG...
```

The sequencing instrument identifier is **`M01113`** — an Illumina MiSeq instrument. The full flowcell coordinate is `M01113:125:000000000-CCFMN:1:1101:21829:1275`. The `/1` suffix indicates this was originally the forward read of a pair.

</details>

---

[← Module 2: Navigation](02_navigation.md) | [Next: Module 4 — Read Counting →](04_counting.md)
