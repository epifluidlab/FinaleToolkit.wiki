> [!NOTE]  
> The relevant data used in this tutorial is accessible at: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.14284133.svg)](https://doi.org/10.5281/zenodo.14284133)

> [!WARNING]
> Make sure to download the relevant index file for each `.bam` (`.bam.bai` index), `.cram` (`.cram.crai` index), or `.gz` (`.tbi` index).

## `frag-length-bins`
### Let's retrieve the 10bp binned (`--bin-size 10`) distribution of fragment lengths (`frag-length-bins`) from fragments that have a MAPQ score greater than 30 (`-q 30`), a minimum length of 50bp (`-min 50`), a maximum length of 350bp (`-max 350`) and whose midpoints (`-p midpoint`) are on the interval chr22:40000000-41000000 (`-c 22`, `-S 40000000`, `-E 41000000 `). We will output (`-o`) the TSV to chr22.s40Mb.e41Mb.b10.tsv and the histogram (`--histogram_path`) to chr22.s40Mb.e41Mb.b10.png. We will print summary statistics to the output (`-stats`), including a short fraction <= 150 (`-sf 150`). We will run the command in verbose mode (`-v`).

```{bash}
finaletoolkit frag-length-bins data/BH01.hg19.mdups.chr22.bam \
  -q 30 \
  --bin-size 10 \
  -p midpoint \
  -min 50 \
  -max 350 \
  -c 22 \
  -S 40000000 \
  -E 41000000 \
  -o out/chr22.s40Mb.e41Mb.b10.tsv \
  -stats \
  -sf 150 \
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
122	131	7656
132	141	15927
142	151	27321
152	161	41631
162	171	72251
172	181	65293
182	191	39332
192	201	21429
202	211	11088
212	221	5960
222	231	3319
232	241	2047
242	251	1598
252	261	1463
262	271	1506
272	281	1556
#mean: 171.06964104656439
#median: 170.0
#stdev: 25.462294153837984
#min: 62
#max: 281
#total count: 328427
#short fraction (s150): 0.17245537059985933
```

#### Our PNG histogram output should look something like this:
<img width="6000" height="4000" alt="image" src="https://github.com/user-attachments/assets/88b29e02-d64b-459d-9731-4444dd2f8033" />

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
contig	start	stop	name	mean	median	stdev	min	max	count	s150
22	0	100000	.	-1	-1	-1	-1	-1	0	-1
22	100000	200000	.	-1	-1	-1	-1	-1	0	-1
22	200000	300000	.	-1	-1	-1	-1	-1	0	-1
22	300000	400000	.	-1	-1	-1	-1	-1	0	-1
...
22	15800000	15900000	.	-1	-1	-1	-1	-1	0	-1
22	15900000	16000000	.	-1	-1	-1	-1	-1	0	-1
22	16000000	16100000	.	168.96353691886964	170.0	23.048451630986417	102	248	3291	0.1856578547553935
22	16100000	16200000	.	169.75497498610338	170.0	22.72951365472818	102	252	8995	0.1708727070594775
22	16200000	16300000	.	168.64824421388667	170.0	22.864502744298438	91	281	10024	0.19034317637669593
22	16300000	16400000	.	170.6887593243591	171.0	23.043253425959787	101	281	11663	0.16728114550287232
22	16400000	16500000	.	167.9191002367798	169.0	23.25075565090345	101	239	5068	0.2042225730071034
22	16500000	16600000	.	168.537730330506	170.0	23.215377519534012	87	273	6838	0.20049722140976894
22	16600000	16700000	.	167.49892808419412	169.0	22.571952316941005	82	278	5131	0.20619762229584876
22	16700000	16800000	.	-1	-1	-1	-1	-1	0	-1
22	16800000	16900000	.	168.90408163265306	170.0	25.730395423436406	64	346	22050	0.1949659863945578
22	16900000	17000000	.	172.118830472103	172.0	22.15767860665742	100	281	22368	0.1416756080114449
22	17000000	17100000	.	171.84809092259695	172.0	23.412908101738914	56	333	26924	0.15098053781013224
22	17100000	17200000	.	171.85292701713846	172.0	22.832121702512627	101	281	20772	0.14736183323704988
22	17200000	17300000	.	171.75052897135416	171.0	23.779514532605308	67	281	24576	0.1536865234375
...

```
As you can see, for regions with no coverage (such as at the start and end of chromosomes), all statistics other than coverage are reported as -1.

### The specific fraction of short fragments can be changed from the default value (150).
For instance, if we are interested in S130 along with all of the previous parameters, we can use the following command:

```bash
finaletoolkit frag-length-intervals BH01.hg19.mdups.chr22.cram 100kb.chr22.bins \
  -q 30 \
  -p midpoint \
  -min 50 \
  -max 350 \
  -o 100kb.chr22.bed \
  -w 1 \
  -s 130
  -v
```

This results in the output below:
```tsv
contig	start	stop	name	mean	median	stdev	min	max	count	s130
22	0	100000	.	-1	-1	-1	-1	-1	0	-1
22	100000	200000	.	-1	-1	-1	-1	-1	0	-1
22	200000	300000	.	-1	-1	-1	-1	-1	0	-1
22	300000	400000	.	-1	-1	-1	-1	-1	0	-1
...
22	15800000	15900000	.	-1	-1	-1	-1	-1	0	-1
22	15900000	16000000	.	-1	-1	-1	-1	-1	0	-1
22	16000000	16100000	.	168.96353691886964	170.0	23.048451630986417	102	248	3291	0.06137951990276512
22	16100000	16200000	.	169.75497498610338	170.0	22.72951365472818	102	252	8995	0.05625347415230684
22	16200000	16300000	.	168.64824421388667	170.0	22.864502744298438	91	281	10024	0.06025538707102953
22	16300000	16400000	.	170.6887593243591	171.0	23.043253425959787	101	281	11663	0.04921546771842579
22	16400000	16500000	.	167.9191002367798	169.0	23.25075565090345	101	239	5068	0.06294396211523283
22	16500000	16600000	.	168.537730330506	170.0	23.215377519534012	87	273	6838	0.05878911962562153
22	16600000	16700000	.	167.49892808419412	169.0	22.571952316941005	82	278	5131	0.06080686026115767
22	16700000	16800000	.	-1	-1	-1	-1	-1	0	-1
22	16800000	16900000	.	168.90408163265306	170.0	25.730395423436406	64	346	22050	0.07192743764172335
22	16900000	17000000	.	172.118830472103	172.0	22.15767860665742	100	281	22368	0.038045422031473534
22	17000000	17100000	.	171.84809092259695	172.0	23.412908101738914	56	333	26924	0.04360421928391026
22	17100000	17200000	.	171.85292701713846	172.0	22.832121702512627	101	281	20772	0.03894665896398999
22	17200000	17300000	.	171.75052897135416	171.0	23.779514532605308	67	281	24576	0.039469401041666664
...
```
Note that the fractions are generally lower, and that the header changes with the specific fraction specified.
