> [!NOTE]  
> The relevant data used in this tutorial is accessible at: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.17036338.svg)](https://doi.org/10.5281/zenodo.17036338)

> [!WARNING]
> Make sure to download the relevant index file for each `.bam` (`.bam.bai` index), `.cram` (`.cram.crai` index), or `.gz` (`.tbi` index).


## `wps`
### Let's calculate the Windowed Protection Score (`wps`) for +/- 2.5 kilobase windows around transcription start sites (`-i 5000`) with a sliding window of 120bp (`-W 120`) using fragments of size 120bp to 180bp (`--min-length 120`, `--max-length 180`) and filter for MAPQ of 30 or greater (`-q 30`). We will specify the chromosome sizes (`--chrom-sizes`) from the hg19 genome. We will save the output (`-o`) to tss.hg19.2kb.22.wps.bw, using one worker (`-t 1`) and verbose mode (`-v`).

```bash
finaletoolkit wps \
    BH01.hg19.mdups.22.frag.gz \
    tss.hg19.intervals.22.bed \
    --chrom-sizes hg19.chrom.sizes \
    -i 5000 \
    -W 120 \
    --min-length 120 \
    --max-length 180\
    -q 30 \
    -o tss.hg19.25kb.22.wps.bw \
    -t 1 \
    -v
```

#### Your output bigWig file should look something like this:

<img width="1436" alt="image" src="https://github.com/user-attachments/assets/efc15e83-c1be-4ec8-a2eb-780d936d3919" />

## `adjust-wps`
### Using the output from the above, let's adjust our calculated Windowed Protection Score (`adjust-wps`) using the default parameters described in [`Snyder et al. 2016`](https://doi.org/10.1016/j.cell.2015.11.050). That is, we will adjust the L-WPS result above, which was calculated on 5 kilobase intervals (`-i 5000`), by using a sliding window mean (`--mean`) of 1000 bp (`-m 1000`), using a Savitsky-Golay filter (`omit -S`), and subtracting score across all nucleotides in an interval by the mean of its two 500nt ends (`--subtract-edges`). We will save the output (`-o`) to `tss.hg19.5kb.22.wps.adjusted.bw`, using one worker (`-t 1`) and verbose mode (`-v`).

```bash
finaletoolkit adjust-wps \
    tss.hg19.25kb.22.wps.bw \
    tss.hg19.intervals.22.bed \
    hg19.chrom.sizes \
    -i 5000 \
    -o tss.hg19.25kb.22.wps.adjusted.bw \
    -m 1000 \
    --subtract-edges \
    -t 1 \
    -v
````

#### Your output bigWig file should look something like this:

<img width="1433" alt="image" src="https://github.com/user-attachments/assets/12f54bcd-a096-4d50-830a-0c9aa360377d" />

More detail for both raw and adjusted L-WPS at one TSS:
<img width="1460" height="354" alt="Screenshot 2026-05-27 at 12 01 11 PM" src="https://github.com/user-attachments/assets/da69a239-3ec9-486d-87f3-c0189eb5c052" />



#### What can you do with such a bigWig file? Check out [`agg-bw`](https://github.com/epifluidlab/FinaleToolkit/wiki/Miscellaneous-Utility-Functions#agg-bw)!
