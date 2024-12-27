> [!NOTE]  
> The relevant data used in this tutorial is accessible at: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.14284133.svg)](https://doi.org/10.5281/zenodo.14284133)

> [!WARNING]
> Make sure to download the relevant index file for each `.bam` (`.bam.bai` index), `.cram` (`.cram.crai` index), or `.gz` (`.tbi` index).


## `cleavage-profile`
### Let's calculate the cleavage profile (`cleavage-profile`) for the intervals 2kb to the left and right (`-l 2000`, `-r 2000`) of TSS sites across chr22, using only fragments with a MAPQ of 30 or greater (`-q 30`) and length between 50bp and 350bp (`-min 50`, `-max 350`). We will specify the chromosome sizes (`--chrom_sizes`) from the hg19 genome. We will also specify the output (`-o`) as tss.hg19.2kb.chr22.bw, using one worker (`-w 1`) and verbose mode (`-v`).

```bash
finaletoolkit cleavage-profile \
    BH01.hg19.mdups.chr22.frag.gz \
    tss.hg19.chr22.bed \
    -o tss.hg19.2kb.chr22.bw \
    -c hg19.chrom.sizes \
    -l 2000 \
    -r 2000 \
    -q 30 \
    -min 50 \
    -max 350 \
    -w 1 \
    -v
```

#### Your output bigWig file should look something like this:
<img width="2559" alt="Visualization of bigWig file in UCSC Genome Browser" src="https://github.com/user-attachments/assets/04cdb30a-1401-40ad-8a29-8954c50b8acc" />


#### What can you do with such a bigWig file? Check out [`agg-bw`](https://github.com/epifluidlab/FinaleToolkit/wiki/Miscellaneous-Utility-Functions#agg-bw)!