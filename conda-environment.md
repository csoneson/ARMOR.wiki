All software packages required by the workflow can be installed in [`conda`](https://conda.io/docs/) environments, using the provided environment files ([envs/environment.yaml](https://github.com/csoneson/rnaseqworkflow/blob/master/envs/environment.yaml) and [envs/environment_R.yaml](https://github.com/csoneson/rnaseqworkflow/blob/master/envs/environment_R.yaml)). 

The [envs/environment.yaml](https://github.com/csoneson/rnaseqworkflow/blob/master/envs/environment.yaml) file contains version numbers of all the required software, reflecting the combination of software versions with which the workflow has been tested. In order to install and use a newer version of any of the software packages, modify the environment file accordingly. 

## Setting up the environment

First, ensure that `conda` is available and, if necessary, add the channels `r`, `conda-forge` and `bioconda` (see e.g. [here](https://bioconda.github.io/)). Then, to create an environment named `rnaseqworkflow`, do

```conda env create -n rnaseqworkflow --file envs/environment.yaml``` 

## Updating the environment

After the environment has been created, it can be updated after editing `envs/environment.yaml`, in the case where new versions are needed, using 

```conda env update -n rnaseqworkflow --file envs/environment.yaml```

## Running the workflow

We recommend to run the workflow by invoking `Snakemake` with the argument `--use-conda`. This will automatically activate the appropriate `conda` environment for each rule. 

## Using a system R installation

In some situations (notably, on OS X operating systems), installing packages inside `conda` R installations is difficult. In these cases, a system R installation can be used instead. To do so, perform the following steps:
- Change the values of the `useCondaR` variable in the `config.yaml` to `False`.
- Set the path to the system R binary in the `Rbin` variable in `config.yaml`.
- Set the path to the desired R library in the `.Renviron` file. This can be an existing library directory, or an empty directory.
- In case the library directory defined in the previous step does not exist, create it.

## Troubleshooting