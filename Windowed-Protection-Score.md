> [!NOTE]  
> The relevant data used in this tutorial is accessible at: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.14284133.svg)](https://doi.org/10.5281/zenodo.14284133)

> [!WARNING]
> Make sure to download the relevant index file for each `.bam` (`.bam.bai` index), `.cram` (`.cram.crai` index), or `.gz` (`.tbi` index).


## `wps`
### Let's calculate the Windowed Protection Score (`wps`) for +/- 2.5 kilobase windows around transcription start sites (`-i 5000`) with a sliding window of 120bp (`-W 120`) using fragments of size 120bp to 180bp (`-min 120`, `-max 180`) and filter for MAPQ of 30 or greater (`-q 30`). We will specify the chromosome sizes (`-c`) from the hg19 genome. We will save the output (`-o`) to tss.hg19.2kb.chr22.wps.bw, using one worker (`-w 1`) and verbose mode (`-v`).

```bash
finaletoolkit wps \
    BH01.hg19.mdups.chr22.frag.gz \
    tss.hg19.intervals.chr22.bed \
    -c hg19.chrom.sizes \
    -i 5000 \
    -W 120 \
    -min 120 \
    -max 180\
    -q 30 \
    -o tss.hg19.25kb.chr22.wps.bw \
    -w 1 \
    -v
```

#### Your output bigWig file should look something like this:

<img width="1436" alt="image" src="https://github.com/user-attachments/assets/efc15e83-c1be-4ec8-a2eb-780d936d3919" />

## `adjust-wps`
### Using the output from the above, let's adjust our calculated Windowed Protection Score (`adjust-wps`) using the default parameters described in [`Snyder et al. 2016`](https://doi.org/10.1016/j.cell.2015.11.050). That is, we will adjust the L-WPS result above, which was calculated on 5 kilobase intervals (`-i 5000`), by using a sliding window mean (`--mean`) of 200 bp (`-m 200`), without using a Savitsky-Golay filter (`-S`), and subtracting score across all nucleotides in an interval by the mean of its two 500nt ends (`--subtract-edges`). We will save the output (`-o`) to `tss.hg19.5kb.chr22.wps.adjusted.bw`, using one worker (`-w 1`) and verbose mode (`-v`).

```bash
finaletoolkit adjust-wps \
    tss.hg19.25kb.chr22.wps.bw \
    tss.hg19.intervals.chr22.bed \
    hg19.chrom.sizes \
    -i 5000 \
    -o tss.hg19.25kb.chr22.wps.adjusted.bw \
    -m 200 \
    -S \
    --subtract-edges \
    -w 1 \
    -v
````

#### Your output bigWig file should look something like this:

<img width="1433" alt="image" src="https://github.com/user-attachments/assets/12f54bcd-a096-4d50-830a-0c9aa360377d" />

More detail for both raw and adjusted L-WPS at one TSS:
<img width="1432" alt="image" src="https://github.com/user-attachments/assets/9c6b1222-f623-4638-9bc6-96e1e950a58b" />


#### What can you do with such a bigWig file? Check out [`agg-bw`](https://github.com/epifluidlab/FinaleToolkit/wiki/Miscellaneous-Utility-Functions#agg-bw)!
