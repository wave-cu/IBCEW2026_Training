# Module 2 — Stepping into the Terminal & Finding Your Bearings

**Module Objective:** Navigate confidently between directories in the terminal, know how to escape from any bad situation, and return home from anywhere with a single keystroke.

---

## Conceptual Background

The terminal is a text interface to your computer. Instead of clicking on folder icons, you type commands to move around and interact with files. This can feel unfamiliar at first, but the underlying idea is identical to a graphical file browser — there are folders, files, and a current location. The terminal just uses words instead of pictures.

> **Analogy:** A graphical file manager is like a GPS with a map on screen. The terminal is like knowing the street names and directions. Both get you to the same place — the terminal is just faster once you know the language.

---

## The Survival Guide — Three Things to Know Before Anything Else

Before you learn to navigate, you need to know how to **stop and escape**. These three interventions will save you from every stuck situation.

---

### `Ctrl + C` — The Emergency Brake

If a command is running and you want to stop it, press **`Ctrl`** and **`C`** simultaneously.

```bash
# If you accidentally run cat on a 54 MB file and the terminal floods with text:
cat SRR1553607_1.fastq
```

Press `Ctrl + C` to immediately abort. You will see `^C` printed and your prompt returns.

> **Use it:** Any time a command is running and you want to stop it, or if the terminal appears frozen.

---

### `clear` — Clean the Slate

After many commands the terminal fills with old output.

```bash
clear
```

This wipes the visible screen. Your previous commands are still in history — the screen just becomes blank again.

---

### `q` — Exit a Pager

Some commands (like `less`, covered in Module 3) open a scrollable reader. The terminal can look frozen — nothing happens when you type. Press **`q`** to quit and return to your prompt.

> **Use it:** Any time you are in a scrollable view and want to get out.

---

## Navigation Commands

### `pwd` — Where Am I?

```bash
pwd
```

```
/home/student
```

`pwd` stands for **Print Working Directory**. It prints the full path of the folder you are currently inside. Think of it as asking "what folder am I standing in right now?"

---

### `ls` — What Is in Here?

```bash
ls ~/Training
```

```
long_reads  short_reads
```

`ls` **lists** the contents of a directory. Two flags make it far more useful:

**`-l`** — long listing (permissions, size, date, name):

```bash
ls -l ~/Training/long_reads
```

```
total 57M
-rwxrwxrwx 1 student student  25M Jul 12  2024 barcode57.fastq
-rwxrwxrwx 1 student student  28M Jul 12  2024 barcode58.fastq
-rwxrwxrwx 1 student student 4.8M Jun 11  2025 sample3.fastq
```

**`-lh`** — long listing with **human-readable** file sizes (KB, MB, GB):

```bash
ls -lh ~/Training/short_reads/unpaired
```

```
total 7.4M
-rwxrwxrwx 1 student student 1.1M Jan 16 11:21 SRR11282407_Case.fastq.gz
-rwxrwxrwx 1 student student 1.1M Jan 16 11:22 SRR11282408_Healthy.fastq.gz
-rwxrwxrwx 1 student student 594K Jan 16 11:21 SRR11282409_Healthy.fastq.gz
-rwxrwxrwx 1 student student 1.4M Jan 16 11:23 SRR11282410_Case.fastq.gz
-rwxrwxrwx 1 student student 693K Jan 16 11:23 SRR11282411_Healthy.fastq.gz
-rwxrwxrwx 1 student student 1.5M Jan 16 11:23 SRR11282412_Case.fastq.gz
-rwxrwxrwx 1 student student 1.3M Jan 16 11:22 SRR11282413_Healthy.fastq.gz
-rwxrwxrwx 1 student student  844 Jan 16 11:41 download.sh
```

You will almost always want `ls -lh`.

---

### `cd` — Change Directory

```bash
cd ~/Training/long_reads
pwd
```

```
/home/student/Training/long_reads
```

To go **up one level** to the parent directory, use `..` (two dots):

```bash
cd ..
pwd
```

```
/home/student/Training
```

---

## Critical Navigation Shortcuts

### The Tilde `~` — Your Home Address

The **tilde** (`~`) is a shorthand symbol that always means your **home directory** — the personal folder the system assigned to you. You never need to type the full `/home/student/` path.

```bash
ls ~/Training/short_reads/paired
```

```
SRR1553607      SRR1553607_1.fastq  SRR1553607_2.fastq
```

The tilde works from anywhere. You can be 10 directories deep and still reference files at home using `~`.

---

### `cd` Alone — Instant Teleport Home

Typing `cd` with no arguments **instantly returns you to your home directory**, regardless of where you are.

```bash
cd ~/Training/short_reads/unpaired
pwd
```

```
/home/student/Training/short_reads/unpaired
```

```bash
cd
pwd
```

```
/home/student
```

> **Use it:** Any time you feel lost or want a clean start. One two-letter command and you are home.

---

### `cd -` — The Back Button

`cd -` (cd followed by a hyphen) works like the **Back button in a browser** — it teleports you to the directory you were in before your last `cd`. Run it again and you toggle back. This is invaluable when working between two directories repeatedly.

```bash
cd ~/Training/long_reads
pwd
```

```
/home/student/Training/long_reads
```

```bash
cd ~/Training/short_reads/paired
pwd
```

```
/home/student/Training/short_reads/paired
```

```bash
cd -
pwd
```

```
/home/student/Training/long_reads
```

```bash
cd -
pwd
```

```
/home/student/Training/short_reads/paired
```

The terminal prints the destination path each time you use `cd -` to confirm where you landed.

---

## Guided Example — A Tour of the Training Data

**Step 1:** Start from home and confirm your location.

```bash
cd
pwd
```

```
/home/student
```

**Step 2:** List the Training directory without entering it.

```bash
ls -lh ~/Training
```

```
total 0
drwxrwxrwx 1 student student 4.0K Jun 27 00:00 long_reads
drwxrwxrwx 1 student student 4.0K Jun 27 00:00 short_reads
```

**Step 3:** Enter `long_reads` and inspect it.

```bash
cd ~/Training/long_reads
ls -lh
```

```
total 57M
-rwxrwxrwx 1 student student  25M Jul 12  2024 barcode57.fastq
-rwxrwxrwx 1 student student  28M Jul 12  2024 barcode58.fastq
-rwxrwxrwx 1 student student 4.8M Jun 11  2025 sample3.fastq
```

**Step 4:** Jump to the paired short reads and use `cd -` to return.

```bash
cd ~/Training/short_reads/paired
ls -lh
```

```
total 108M
drwxrwxrwx 1 student student 4.0K Jan 16 11:31 SRR1553607
-rwxrwxrwx 1 student student  54M Jan 16 11:34 SRR1553607_1.fastq
-rwxrwxrwx 1 student student  54M Jan 16 11:34 SRR1553607_2.fastq
```

```bash
cd -
pwd
```

```
/home/student/Training/long_reads
```

You are back in `long_reads` instantly.

---

## Hands-on Exercise

> **Task:** Starting from your home directory:
> 1. Use a single `cd` command to navigate to `~/Training/short_reads/unpaired`.
> 2. Run `ls -lh` and identify which file is the smallest.
> 3. Use `cd -` to jump back to wherever you were before.
> 4. Confirm your location with `pwd`.

<details>
<summary>Click here for solution</summary>

```bash
cd
cd ~/Training/short_reads/unpaired
ls -lh
```

```
total 7.4M
-rwxrwxrwx 1 student student 1.1M Jan 16 11:21 SRR11282407_Case.fastq.gz
-rwxrwxrwx 1 student student 1.1M Jan 16 11:22 SRR11282408_Healthy.fastq.gz
-rwxrwxrwx 1 student student 594K Jan 16 11:21 SRR11282409_Healthy.fastq.gz
-rwxrwxrwx 1 student student 1.4M Jan 16 11:23 SRR11282410_Case.fastq.gz
-rwxrwxrwx 1 student student 693K Jan 16 11:23 SRR11282411_Healthy.fastq.gz
-rwxrwxrwx 1 student student 1.5M Jan 16 11:23 SRR11282412_Case.fastq.gz
-rwxrwxrwx 1 student student 1.3M Jan 16 11:22 SRR11282413_Healthy.fastq.gz
-rwxrwxrwx 1 student student  844 Jan 16 11:41 download.sh
```

The smallest sequencing file is **`SRR11282409_Healthy.fastq.gz`** at 594 KB. (The `download.sh` script at 844 bytes is smaller but is not a sequencing file.)

```bash
cd -
pwd
```

```
/home/student
```

</details>

---

[← Module 1: FASTA & FASTQ](01_fasta_fastq.md) | [Next: Module 3 — File Inspection →](03_file_inspection.md)
