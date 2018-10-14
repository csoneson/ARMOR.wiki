All software packages required by the workflow can be installed in a [`conda`](https://conda.io/docs/) environment, using the provided environment file ([envs/environment.yaml](https://github.com/csoneson/rnaseqworkflow/blob/master/envs/environment.yaml)). 

By default, will get the latest version of the packages. If specific versions are wanted, and for reproducibility, define version numbers in the `environment.yaml` file.

## Setting up the environment

First, ensure that `conda` is available and, if necessary, add the channels `r`, `conda-forge` and `bioconda` (see e.g. [here](https://bioconda.github.io/)). Then, to create an environment named `rnaseqworkflow`, do

```conda env create -n rnaseqworkflow --file envs/environment.yaml``` 

## Activating the environment

Before running the workflow, activate the environment with 

```conda activate rnaseqworkflow```

(or `source activate rnaseqworkflow` for older versions of `conda`) 

## Updating the environment

After the environment has been created, it can be updated after editing `envs/environment.yaml`, in the case where new versions are needed, using 

```conda env update -n rnaseqworkflow --file envs/environment.yaml```

## Activating the environment separately for each rule

Instead of manually activating the `conda` environment before running the workflow,
Snakemake can do that for you if you invoke it with the parameter `--use-conda`. All rules in the Snakefile have a `conda` directive where the `envs/environment.yaml` file is specified. When executed with `--use-conda`, Snakemake will automatically create a `conda` environment from the `envs/environment.yaml` file and activate it before executing the corresponding rules (see section "Running the workflow"). This approach can be useful if you want to use different `conda` environments for different rules, or run some rules outside of the `conda` environment (in that case, replace or remove the `conda` directive for the corresponding rules).

## Troubleshooting