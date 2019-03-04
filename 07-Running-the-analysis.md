## Run with `--use-conda`

If all the paths and individual configurations are defined in the `config.yaml` file (see [configuration](https://github.com/csoneson/ARMOR/wiki/02-The-config.yaml-configuration-file)) and `conda` is available (see [conda environment](https://github.com/csoneson/ARMOR/wiki/03-Conda-environment)), the workflow can be run from the command line by simply typing 

```snakemake --use-conda```

Snakemake will create a `conda` environment from the `envs/environment.yaml` file and it will activate the environment before executing all rules with the `conda` directive. If you are an experienced `conda` user, you can specify a different environment for each rule within the `Snakefile`, and the correct environment will be activated.

If you want to use multiple cores, just do

```snakemake --use-conda --cores 12```

## Run by manually creating a `conda` environment

You can use your own R installation (see [conda environment - Using a system R installation](https://github.com/csoneson/ARMOR/wiki/03-Conda-environment)) in combination with a manually created conda environment to run all the pre-processing steps. This might be useful if you are planning to analyze multiple datasets, because the installation of the required R packages in the R `conda` environment takes a long time. You can manually create a conda environment with

```conda env create --name myenv --file envs/environment.yaml```

And activate it with

```source activate myenv``` 

From within the environment (`myenv`) run the pipeline with `snakemake`. Make sure you are in the environment with `conda info --envs`. To exit the environment use `source deactivate`.

For more details on managing environments see [here](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html).

## Run by specifying path to `Snakefile`

```snakemake -s <path-to-Snakefile> -d <workdir>```

Where `workdir` is the directory of the `Snakefile`

## Run without conda

In case you have all the necessary software in your path (see [software](https://github.com/csoneson/ARMOR/wiki/03-Installing-software-manually)) and you don't want to use `conda`, simply run the workflow without the `--use-conda` parameter:

```snakemake```
