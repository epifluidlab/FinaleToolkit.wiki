Getting started with [FinaleToolkit](https://pypi.org/project/FinaleToolkit/) is fairly simple:

1. (Optional) Create and activate a `conda` environment with a Python version greater than 3.8

```bash
conda create --name FTK python=3.11
conda activate FTK
```

2. Install the package using `pip`.

```python
pip install finaletoolkit
```

3. Run `finaletoolkit --help` in your command-line interface. Your output should look like this:

```bash
usage: finaletoolkit [-h] [-v] {coverage,frag-length-bins,frag-length-intervals,cleavage-profile,wps,adjust-wps,delfi,delfi-gc-correct,end-motifs,interval-end-motifs,mds,interval-mds,filter-bam,agg-bw,gap-bed} ...

FinaleToolkit is a package and standalone program to extract fragmentation features of cell-free DNA from paired-end sequencing data.

positional arguments:
  {coverage,frag-length-bins,frag-length-intervals,cleavage-profile,wps,adjust-wps,delfi,delfi-gc-correct,end-motifs,interval-end-motifs,mds,interval-mds,filter-bam,agg-bw,gap-bed}

options:
  -h, --help            show this help message and exit
  -v, --version         show program's version number and exit
```