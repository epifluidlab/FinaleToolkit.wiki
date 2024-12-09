## `filter-bam`
### When using a BAM file multiple times for FinaleToolkit functions, it can be helpful to pre-filter the BAM file. Let's filter our BAM file to only contain fragments of length 50bp to 350bp (`-min 50`, `-max 350bp`) and MAPQ 30 or greater (`-q 30`)

```bash
finaletoolkit filter-bam \
    BH01.hg19.mdups.chr22.bam \
    -q 30 \
    -min 50 \
    -max 350 \
    -o BH01.hg19.mdups.chr22.filtered.bam
```

## `agg-bw`
### Let's say that we want to combine the cleavage-proportion interval data that we generated in [`cleavage-proportion`](https://github.com/epifluidlab/FinaleToolkit/wiki/Cleavage-Profile#lets-calculate-the-cleavage-profile-cleavage-profile-for-the-intervals-2kb-to-the-left-and-right--l-2000--r-2000-of-tss-sites-bins-across-chr22-using-only-fragments-with-a-mapq-of-30-or-greater--q-30-and-length-between-50bp-and-350bp--min-50--max-350)

```bash
finaletoolkit agg-bw \
    tss.hg19.2kb.chr22.bw \
    tss.hg19.intervals.chr22.bed \
    -o tss.wig
    --mean
```

#### Visualizing this output WIG file should look something like this. Because of the fair amount of noise in the data, this visualization has a running median filter of size 50.

![TSS Motifs and the CP](https://bananasrlowkeygood.github.io/ftk-tutorial/TSS_CP.png)