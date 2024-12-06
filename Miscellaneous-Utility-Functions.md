### When using a BAM file multiple times for FinaleToolkit functions, it can be helpful to pre-filter the BAM file. Let's filter our BAM file to only contain fragments of length 50bp to 350bp (`-min 50`, `-max 350bp`) and MAPQ 30 or greater (`-q 30`)

```bash
finaletoolkit filter-bam \
    BH01.hg19.mdups.chr22.bam \
    -q 30 \
    -min 50 \
    -max 350 \
    -o BH01.hg19.mdups.chr22.filtered.bam
```

###