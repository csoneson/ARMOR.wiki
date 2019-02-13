## Run with `--use-conda`

If all the paths and individual configurations are defined in the `config.yaml` file (see [configuration](https://github.com/csoneson/ARMOR/wiki/05-The-config.yaml-configuration-file)) and `conda` is available (see [conda environment](https://github.com/csoneson/ARMOR/wiki/02-Conda-environment)), the workflow can be run from the command line by simply typing 

```snakemake --use-conda```

Snakemake will create a `conda` environment from the `envs/environment.yaml` file and it will activate the environment before executing all rules with the `conda` directive. If you are an experienced `conda` user, you can specify a different environment for each rule within the `Snakefile`, and the correct environment will be activated.

If you want to use multiple cores, just do

```snakemake --use-conda --cores 12```

## Run by manually creating a `conda` environment

If you would like to use your own R installation, but use `conda` to run all the 

Similar to the above, you can manually create the environment by typing

```conda env create --name myenv --file envs/environment.yaml```

And activating it with

```source activate myenv``` 

From within the environment (`myenv`) run `snakemake --use-conda`. This way you can perform tasks from within the environment, like for example install more software (see examples [here](https://bioconda.github.io/)). 

Make sure you are in the environment with `conda info --envs`. To exit the environment use `source deactivate`.

For more details on managing environments see [here](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html).

## Run without conda
In case you have all the necessary software in your path (see [software](https://github.com/csoneson/ARMOR/wiki/03-Installing-software-manually)) and you don't want to use `conda`, simply run the workflow without the `--use-conda` parameter:

```snakemake```
