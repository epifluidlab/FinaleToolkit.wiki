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

The output should look like this:
```
AAAAAA	0.001154509053969599
AAAAAC	0.00017023751615217767
AAAAAG	0.00019914490923399257
AAAAAT	0.0002222799861061265
AAAACA	0.0004179431808009464
AAAACC	0.0002228297305070485
AAAACG	1.9699174366371475e-05
AAAACT	0.0001683134107489507
AAAAGA	0.0003927007503919449
AAAAGC	0.00014664431894594209
AAAAGG	0.0001670764858468762
AAAAGT	0.00014746893554732507
AAAATA	0.00028884487065109805
AAAATC	6.454915507492421e-05
AAAATG	0.00011178136152080558
AAAATT	0.00012053145990214733
...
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

The output file should look like the following:
```
contig	start	stop	name	count	AAAAAA	AAAAAC	AAAAAG	AAAAAT	AAAACA	...
22	0	100000	.	0	NaN	NaN	NaN	NaN	NaN	...
22	100000	200000	.	0	NaN	NaN	NaN	NaN	NaN	...
...
22	27900000	28000000	.	75216	0.000665	0.000133	0.000120	0.000133	0.000439	...
...	
```
Note that `NaN` appears under motifs for regions where coverage is 0.