## pip (simple install)

If you already have annotated vcf files and you do not need to do any variant calling or annotation, you can simply install the basic `tbtAMR` python package. **Please note that this is a bare bones installation and you will not be able to use fastq files or unannotated vcf files.**

You will need have python3.10 or greater installed on your system (although management with mamba or conda is also ofcourse possible - actually recommended)

Optional:
```
mamba create -n tbtamr python=3.10
mamba activate tbtamr
```
OR 
```
conda create -n tbtamr python=3.10
conda activate tbtamr
```
Required:
```
pip3 install tbtamr
```


## Bioconda (recommended)

You can use `conda` to install the full `tbtAMR` package. This installation allows you to generate a vcf file from paired end reads, annotate a vcf file and/or generate genomic DST results.

_2024-10-03 use the environment.yml file in the root of this repository - until conda package updates. You may need to modify this file to suit your own conda setup_

```
conda env create -f environment.yml
```
