## Setting up the environment
By default, will get the latest version of the packages. If specific versions are wanted, and for reproducibility, define version numbers in the `environment.yaml` file.

First, ensure that `conda` is available and, if necessary, add the channels `r`, `conda-forge` and `bioconda` (see e.g. [here](https://bioconda.github.io/)). Then, to create an environment named `rnaseqworkflow`, do

	```
conda env create -n rnaseqworkflow --file envs/environment.yaml
``` 

## Activating the environment

## Updating the environment

## Troubleshooting