> [!NOTE]  
> The relevant data used in this tutorial is accessible at: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.14284133.svg)](https://doi.org/10.5281/zenodo.14284133)

#### From our `input_file`, let's retrieve the distribution of fragment lengths (`frag-length-bins`) from fragments that have a MAPQ score greater than 30 (`-q 30`), and whose midpoints (`--intersect_policy midpoint`) are on the interval chr22:40000000-50000000 (`--contig 22`, `--start 40000000`, `--stop 50000000`)

```bash
finaletoolkit frag-length-bins BH01.hg19.mdups.chr22.bam \
  -q 30 \
  --intersect_policy midpoint \
  --contig 22 \
  --start 40000000 \
  --stop 50000000 \
  -o chr22.s40Mb.e50Mb.tsv
```

#### Our output should look something like this:
```tsv
```