> [!NOTE]  
> The relevant data used in this tutorial is accessible at: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.14284133.svg)](https://doi.org/10.5281/zenodo.14284133)

> [!WARNING]
> Make sure to download the relevant index file for each `.bam` (`.bam.bai` index), `.cram` (`.cram.crai` index), or `.gz` (`.tbi` index).

## `frag-length-bins`
### Let's retrieve the 10bp binned (`--bin-size 10`) distribution of fragment lengths (`frag-length-bins`) from fragments that have a MAPQ score greater than 30 (`-q 30`), a minimum length of 50bp (`-min 50`), a maximum length of 350bp (`-max 350`) and whose midpoints (`-p midpoint`) are on the interval chr22:40000000-41000000 (`-c 22`, `-S 40000000`, `-E 41000000 `). We will output (`-o`) the TSV to chr22.s40Mb.e41Mb.b10.tsv and the histogram (`--histogram_path`) to chr22.s40Mb.e41Mb.b10.png. We will run the command in verbose mode (`-v`).

```{bash}
finaletoolkit frag-length-bins BH01.hg19.mdups.chr22.bam \
  -q 30 \
  --bin-size 10 \
  -p midpoint \
  -min 50 \
  -max 350 \
  -c 22 \
  -S 40000000 \
  -E 41000000 \
  -o chr22.s40Mb.e41Mb.b10.tsv \
  --histogram-path chr22.s40Mb.e41Mb.b10.png \
  -v
```

#### Our TSV output should look something like this:
```tsv
min	max	count
62	71	10
72	81	22
82	91	11
92	101	401
102	111	3541
112	121	5065
```

#### Our PNG histogram output should look something like this:
![Histogram](https://github.com/user-attachments/assets/d8e08bbe-b607-4cf6-9ddd-b5f74941f7fd)

Here’s a wiki-style section you could drop in to document **short reads** alongside the existing `frag-length-bins` tutorial:

---

## Fractions of Short Reads (`--short-frac`)

[TODO] In addition to outputting binned fragment length distributions, `frag-length-bins` can also calculate the fraction of short reads. This flag defaults to S150 if the bp length is not specified. 

### Example: Fraction of short reads ≤150 bp

```bash
finaletoolkit frag-length-bins BH01.hg19.mdups.chr22.bam \
  -q 30 \
  -p midpoint \
  -min 0 \
  -max 350 \
  -c 22 \
  -S 40000000 \
  -E 41000000 \
  -o chr22.s40Mb.e41Mb.shortfrac.tsv \
  --short-frac 150 \
  -v
```

### Example TSV output

```tsv
min	max	count
62	71	10
72	81	22
82	91	11
92	101	401
102	111	3541
112	121	5065
short_frac_150	0.42
```

### Explanation

* The new flag `--short-frac 150` instructs the tool to calculate the fraction of reads ≤150 bp.
* The result `short_frac_150  0.42` means that 42% of fragments are ≤150 bp.
* This metric is directly appended to the end of the TSV file, and can be easily parsed for downstream analysis.

---

## `frag-length-intervals`
### Let's retrieve the fragment length statistics (`frag-length-intervals`) from fragments that have a MAPQ score greater than 30 (`-q 30`), a minimum length of 50bp (`-min 50`), a maximum length of 350bp (`-max 350`) and whose midpoints (`-p midpoint`) are on 100kb intervals across chr22. We will output (`-o`) the data to 100kb.chr22.bed, using one worker (`-w 1`) and verbose mode (`-v`).

```bash
finaletoolkit frag-length-intervals BH01.hg19.mdups.chr22.cram 100kb.chr22.bins \
  -q 30 \
  -p midpoint \
  -min 50 \
  -max 350 \
  -o 100kb.chr22.bed \
  -w 1 \
  -v
```

#### Our TSV output should look something like this:
```tsv
name	contig	start	stop	mean	median	stdev	min	max
.	22	16100000	16200000	169.75497498610338	170.0	22.729513654728184	102	252
.	22	16200000	16300000	168.76261216350946	170.0	23.330953212902887	91	366
.	22	16300000	16400000	170.6887593243591	171.0	23.043253425959787	101	281
.	22	16400000	16500000	167.9191002367798	169.0	23.25075565090345	101	239
.	22	16500000	16600000	168.537730330506	170.0	23.215377519534012	87	273
```
