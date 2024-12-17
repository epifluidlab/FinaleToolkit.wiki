## `filter-bam`
### When using a BAM file multiple times for FinaleToolkit functions, it can be helpful to pre-filter the BAM file. Let's filter our BAM file to only contain fragments of length 50bp to 350bp (`-min 50`, `-max 350bp`) and MAPQ 30 or greater (`-q 30`). We will output (`-o`) the result to BH01.hg19.mdups.chr22.filtered.bam, using one worker (`-w 1`) and verbose mode (`-v`).

```bash
# You need to have samtools installed in your environment to be able to run this successfully.
finaletoolkit filter-bam \
    BH01.hg19.mdups.chr22.bam \
    -q 30 \
    -min 50 \
    -max 350 \
    -o BH01.hg19.mdups.chr22.filtered.bam \
    -w 1 \
    -v
```

## `agg-bw`
### Let's say that we want to combine by taking the mean (`--mean`) of the cleavage-profile interval data that we generated in [`cleavage-profile`](https://github.com/epifluidlab/FinaleToolkit/wiki/Cleavage-Profile#cleavage-profile), and output (`-o`) to tss.wig.

```bash
finaletoolkit agg-bw \
    tss.hg19.2kb.chr22.bw \
    tss.hg19.intervals.chr22.bed \
    -o tss.wig \
    --mean \
    -v
```

#### Visualizing this output WIG file should look something like this. Because of the fair amount of noise in the data, this visualization has a running median filter of size 50.

![TSS Motifs and the CP](https://bananasrlowkeygood.github.io/ftk-tutorial/TSS_CP.png)

We can perform a similar action on our adjusted WPS data from before.
```bash
finaletoolkit agg-bw \
    tss.hg19.2kb.chr22.wps.adjusted.bw \
    tss.hg19.intervals.chr22.bed \
    -o wps_tss.wig \
    --mean \
    -v
```
![wps_tss](https://github.com/user-attachments/assets/cccdcc9d-4098-4672-847e-d4f8a474bc4d)
> [!NOTE]
> Snyder et al. subtracted a simulated WPS value from the actual WPS results, but we omit this step in this example. Additionally, this tutorial only uses chromosome `22` of BH01 for simplicity.
