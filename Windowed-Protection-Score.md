> [!NOTE]  
> The relevant data used in this tutorial is accessible at: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.14284133.svg)](https://doi.org/10.5281/zenodo.14284133)

## `wps`
### Let's calculate the Windowed Protection Score (`wps`) for the TSS shore (+/- 2kb) sites (`-i 4000`) with a sliding window of 120bp (`-W 120`) using fragments of size 50bp to 350bp (`-min 50`, `-max 350`) and have a MAPQ of 30 or greater (`-q 30`). We will specify the chromosome sizes (`-c`) from the hg19 genome. We will save the output (`-o`) to tss.hg19.2kb.chr22.wps.bw, using one worker (`-w 1`) and verbose mode (`-v`).

```bash
finaletoolkit wps \
    BH01.hg19.mdups.chr22.frag.gz \
    tss.hg19.intervals.chr22.bed \
    -c hg19.chrom.sizes \
    -i 4000 \
    -W 120 \
    -min 50 \
    -max 350 \
    -q 30 \
    -o tss.hg19.2kb.chr22.wps.bw \
    -w 1 \
    -v
```

#### Your output bigWig file should look something like this:

![Visualization of bigWig file in UCSC Genome Browser](https://bananasrlowkeygood.github.io/ftk-tutorial/wps.png)

#### What can you do with such a bigWig file? Check out [`agg-bw`](https://github.com/epifluidlab/FinaleToolkit/wiki/Miscellaneous-Utility-Functions#agg-bw)!

## `adjust-wps`
### Let's adjust our calculated Windowed Protection Score (`adjust-wps`) using the default parameters described in [`Snyder et al. 2016`](https://doi.org/10.1016/j.cell.2015.11.050).

```bash
finaletoolkit adjust-wps \
    tss.hg19.2kb.chr22.wps.bw \
    tss.hg19.intervals.chr22.bed \
    hg19.chrom.sizes \
    -i 4000 \
    -o tss.hg19.2kb.chr22.wps.adjusted.bw \
    -m 1000 \
    -s 21 \
    -p 2 \
    -w 1 \
    -v
````

#### Your output bigWig file should look something like this:

![Visualization of bigWig file in UCSC Genome Browser](https://bananasrlowkeygood.github.io/ftk-tutorial/adjustedwps.png)
