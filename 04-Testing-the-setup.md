If you would like to test the installation of the RNA-seq workflow, we provide a small [example data set](https://github.com/csoneson/rnaseqworkflow_exampledata). This repository contains paired compressed FASTQ files for four samples from the [GSE52778](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE52778) data set, containing only reads aligning to the first 10M bases of chromosome 1 (in the `FASTQ` directory). In addition, the directory contains a metadata table with information about the four samples, and a `reference` directory with two collections of reference files (Gencode v28 and Ensembl v93). To use this data set to test your installation, clone the repository and copy it into a directory called `example_data`inside the workflow directory. The `config.yaml` file is already set up for the example data set, so you can test your conda and R configuration immediately. Simply run the workflow on the example data by typing

```snakemake --use-conda```.

If you have all the software in your path and you don't want to use conda, run the workflow with

```snakemake```.
