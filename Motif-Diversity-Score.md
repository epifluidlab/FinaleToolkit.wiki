> [!NOTE]  
> The relevant data used in this tutorial is accessible at: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.14284133.svg)](https://doi.org/10.5281/zenodo.14284133)

## `mds`
### Let's retrieve the 5' end 5-mer motif diversity score (`mds`) from our [`end-motifs`](https://github.com/epifluidlab/FinaleToolkit/wiki/End-Motifs#lets-retrieve-the-5-end-5-mer--k-5-motif-frequency-end-motifs-from-fragments-that-have-a-mapq-score-greater-than-30--q-30) results.

```bash
finaletoolkit mds BH01.chr22.em.tsv
```

#### Our output should be:

```plaintext
0.9450573289258133
```

## `interval-meds`
### Let's retrieve the 5' end 4-mer motif diversity score across the intervals (`interval-mds`) from our [`interval-end-motifs`](https://github.com/epifluidlab/FinaleToolkit/wiki/End-Motifs#lets-retrieve-the-5-end-4-mer--k-4-motif-frequency-across-intervals-interval-end-motif-of-size-100kb-across-chr22-from-fragments-that-have-a-mapq-score-greater-than-30--q-30-are-longer-than-50-bp--min-50-and-shorter-than-250bp--max-250) results.

```bash
finaletoolkit interval-mds BH01.100kb.chr22.em.tsv BH01.100kb.chr22.mds.tsv 
```

#### Our TSV output should look something like this:

```tsv
22	29800000	29900000	.	0.9383096384112906
22	29900000	30000000	.	0.9368196445448467
22	30000000	30100000	.	0.9440284013873861
22	30100000	30200000	.	0.9214779113674006
22	30200000	30300000	.	0.9434638292355728
22	30300000	30400000	.	0.9493896730236999
```