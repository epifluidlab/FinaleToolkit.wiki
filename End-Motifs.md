> [!NOTE]  
> The relevant data used in this tutorial is accessible at: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.14284133.svg)](https://doi.org/10.5281/zenodo.14284133)

### Let's retrieve the 5' end 5-mer (`-k 5`) motif frequency (`end-motifs`) from fragments that have a MAPQ score greater than 30 (`-q 30`)


```bash
finaletoolkit end-motifs BH01.hg19.mdups.chr22.bam hg19.2bit \
  -q 30 \
  -k 5 \
  -o BH01.chr22.em.tsv \
```

#### Our TSV output should look something like this:
```tsv
AAATT	0.0009592995774273066
AACAA	0.0012111236856193225
AACAC	0.0005582025168567324
AACAG	0.0007852540545502932
```