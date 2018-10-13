## Setting up the environment
By default, will get the latest version of the packages. If specific versions are wanted, and for reproducibility, define version numbers in the `environment.yaml` file.

First, ensure that `conda` is available and, if necessary, add the channels `r`, `conda-forge` and `bioconda` (see e.g. [here](https://bioconda.github.io/)). Then, to create an environment named `rnaseqworkflow`, do

```conda env create -n rnaseqworkflow --file envs/environment.yaml``` 

## Activating the environment

Before running the workflow, activate the environment with 

```conda activate rnaseqworkflow```

(or `source activate rnaseqworkflow` for older versions of `conda`) 

## Updating the environment

Note that after the environment has been created, it can be updated after editing `envs/environment.yaml`, in the case where new versions are needed, using 

```conda env update -n rnaseqworkflow --file envs/environment.yaml```

## Alternative
Instead of manually activating a `conda` environment before running the workflow,
Snakemake can do that for you if you run it with the parameter `--use-conda`. The rules in the Snakefile have a `conda` directive where the `envs/environment.yaml` file is specified. When executed with `--use-conda`, Snakemake will automatically create a `conda` environment from the `envs/environment.yaml` file and activate it before executing the corresponding rules (see section "Running the workflow").

## Troubleshooting