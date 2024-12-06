> [!NOTE]  
> The relevant data used in this tutorial is accessible at: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.14284133.svg)](https://doi.org/10.5281/zenodo.14284133)

### Let's retrieve the 10bp binned (`--bin-size 10`) distribution of fragment lengths (`frag-length-bins`) from fragments that have a MAPQ score greater than 30 (`-q 30`), a minimum length of 50bp (`-min 50`), a maximum length of 350bp (`-max 350`) and whose midpoints (`-p midpoint`) are on the interval chr22:40000000-41000000 (`-c 22`, `-S 40000000`, `-E 41000000 `)

```bash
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
```

#### Our TSV output should look something like this:
```tsv
min	max	count
62	72	10
72	82	22
82	92	11
92	102	401
102	112	3541
112	122	5065
122	132	7656
132	142	15927
142	152	27321
152	162	41631
162	172	72251
```

#### Our PNG histogram output should look something like this:
![Histogram](https://bananasrlowkeygood.github.io/ftk-tutorial/chr22.s40Mb.e41Mb.b10.png)

### Let's retrieve the fragment length statistics (`frag-length-intervals`) from fragments that have a MAPQ score greater than 30 (`-q 30`), a minimum length of 50bp (`-min 50`), a maximum length of 350bp (`-max 350`) and whose midpoints (`-p midpoint`) are on 100kb intervals across chr22. 

```bash
finaletoolkit frag-length-intervals BH01.hg19.mdups.chr22.cram 100kb.chr22.bins \
  -q 30 \
  -p midpoint \
  -min 50 \
  -max 350 \
  -o 100kb.chr22.fraglen.bins \
```

#### Our TSV output should look something like this:
```tsv

```
