> [!NOTE]  
> The relevant data used in this tutorial is accessible at: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.14284133.svg)](https://doi.org/10.5281/zenodo.14284133)

> [!WARNING]
> Make sure to download the relevant index file for each `.bam` (`.bam.bai` index), `.cram` (`.cram.crai` index), or `.gz` (`.tbi` index).


## Prerequisite:
## `gap-bed`
### Running DELFI usually requires a GAP track. This is a hard-coded function that supports the following genomes: `hg19`, `b37`, `human_g1k_v37`, `hg38`, `GRCh38`

```bash
finaletoolkit gap-bed human_g1k_v37 hg19.gap.bed
```

Our output should look something like this:

```tsv
1	120697156	120747156	clone
1	120936695	121086695	contig
1	121485434	121535434	clone
1	121535434	124535434	centromere
1	124535434	142535434	heterochromatin
```

***

## `delfi`
### Let's calculate DELFI (`delfi`) over 100kb bins across chr22, without merging the bins (`--no-merge-bins`), using only fragments with a MAPQ of 30 or greater (`-q 30`). We will use the ENCFF001TDO.bed blacklist file (`--blacklist-file`), with the hg19 gap track (`-g`). We will also output (`-o`) the result to BH01.chr22.delfi.bed, using one worker (`-w 1`) and verbose mode (`-v`).

```bash
finaletoolkit delfi \
    BH01.hg19.mdups.chr22.frag.gz \
    hg19.chrom.sizes \
    hg19.2bit \
    100kb.chr22.bins \
    --blacklist-file ENCFF001TDO.bed \
    -g hg19.gap.bed \
    --no-merge-bins \
    -q 30 \
    -o BH01.chr22.delfi.bed \
    -w 1 \
    -v
```

### Our TSV output should look something like this:

```tsv
index	#contig	start	stop	arm	short	long	gc	num_frags	ratio	short_corrected	long_corrected	num_frags_corrected	ratio_corrected
0	22	16100000	16200000	22q	1534	7290	0.39187	8824	0.21042524005486968	1261.9017042565592	3279.439367578543	4430.601021214607	0.22939335849244924
1	22	16200000	16300000	22q	1904	7937	0.42839	9841	0.2398891268741338	1683.5730140115547	4443.765125407706	6238.158262393648	0.2536426438747563
2	22	16300000	16400000	22q	1951	9466	0.41184	11417	0.20610606380731036	1699.8178473250537	5509.365570694401	7233.122632036371	0.22284210743377728
```
