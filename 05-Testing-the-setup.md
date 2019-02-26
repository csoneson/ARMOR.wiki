If you would like to test the installation of the ARMOR workflow, the repository contains a small [example data set](https://github.com/csoneson/ARMOR/tree/master/example_data). This data set contains paired compressed FASTQ files for four samples from the [GSE52778](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE52778) data set, containing only reads aligning to the first 10M bases of chromosome 1 (in the `FASTQ` directory). In addition, the directory contains a metadata table with information about the four samples, and a `reference` directory with two collections of reference files (Gencode v28 and Ensembl v93). The provided [`config.yaml`](https://github.com/csoneson/ARMOR/blob/master/config.yaml) file is already set up for the example data set, so you can test your conda and R configuration immediately. Simply run the workflow on the example data by typing

```snakemake --use-conda```.

If you have all the software in your path and you don't want to use conda, run the workflow with

```snakemake```.
