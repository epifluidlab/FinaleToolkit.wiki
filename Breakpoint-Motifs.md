> [!NOTE]  
> The relevant data used in this tutorial is accessible at: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.14284133.svg)](https://doi.org/10.5281/zenodo.14284133)

> [!WARNING]
> Make sure to download the relevant index file for each `.bam` (`.bam.bai` index), `.cram` (`.cram.crai` index), or `.gz` (`.tbi` index).

## `breakpoint-motifs`

Let's retrieve the 6 bp sequence context (`-k 6`) surrounding the 5' breakpoint of each fragment (`breakpoint-motifs`) from fragments that have a MAPQ score greater than 30 (`-q 30`). We will output (`-o`) the TSV to `BH01.chr22.bp.tsv`, using one worker (`-w 1`) and verbose mode (`-v`).

```bash
finaletoolkit breakpoint-motifs BH01.hg19.mdups.chr22.bam hg19.2bit \
  -q 30 \
  -k 6 \
  -o BH01.chr22.bp.tsv \
  -w 1 \
  -v
```

## `interval-breakpoint-motifs`

FinaleToolkit introduces the ability to calculate breakpoint motifs over intervals instead of genome-wide.

Let's retrieve the 6 bp sequence context (`-k 6`) surrounding the 5' breakpoint of each fragment within fixed genomic intervals (`interval-breakpoint-motifs`) from fragments that have a MAPQ score greater than 30 (`-q 30`). We will output (`-o`) the TSV to `BH01.hg19.bp.5mb.tsv`, with sixteen workers (`-w 16`) and verbose mode (`-v`).

```bash
finaletoolkit interval-breakpoint-motifs BH01.hg19.mdups.chr22.bam hg19.2bit 100kb.chr22.bins \
  -q 30 \
  -k 6 \
  -o BH01.hg19.bp.tsv \
  -w 16 \
  -v
```
