> [!NOTE]  
> The relevant data used in this tutorial is accessible at: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.14284133.svg)](https://doi.org/10.5281/zenodo.14284133)

> [!WARNING]
> Make sure to download the relevant index file for each `.bam` (`.bam.bai` index), `.cram` (`.cram.crai` index), or `.gz` (`.tbi` index).


## `cleavage-profile`
### Let's calculate the cleavage profile (`cleavage-profile`) for the intervals 2kb to the left and right (`--pad-left 2000`, `--pad-right 2000`) of TSS sites across chromosome 22, using only fragments with a MAPQ of 30 or greater (`-q 30`) and length between 50bp and 350bp (`--min-length 50`, `--max-length 350`). We will specify the chromosome sizes (a positional argument) from the hg19 genome. We will also specify the output (`-o`) as tss.hg19.2kb.22.bw, using one worker (`-t 1`) and verbose mode (`-v`).

```bash
finaletoolkit cleavage-profile \
    BH01.hg19.mdups.22.frag.gz \
    tss.hg19.22.bed \
    -o tss.hg19.2kb.22.bw \
    hg19.chrom.sizes \
    --pad-left 2000 \
    --pad-right 2000 \
    -q 30 \
    --min-length 50 \
    --max-length 350 \
    -t 1 \
    -v
```

#### Your output bigWig file should look something like this:
<img width="2559" alt="Visualization of bigWig file in UCSC Genome Browser" src="https://github.com/user-attachments/assets/04cdb30a-1401-40ad-8a29-8954c50b8acc" />


#### What can you do with such a bigWig file? Check out [`agg-bw`](https://github.com/epifluidlab/FinaleToolkit/wiki/Miscellaneous-Utility-Functions#agg-bw)!