## Run with `--use-conda`

If all the paths and individual configurations are defined in the `config.yaml` file (see [configuration](https://github.com/csoneson/ARMOR/wiki/05-The-config.yaml-configuration-file)) and `conda` is available (see [conda environment](https://github.com/csoneson/ARMOR/wiki/02-Conda-environment)), the workflow can be run from the command line by simply typing 

```snakemake --use-conda```

Snakemake will create a `conda` environment from the `envs/environment.yaml` file and it will activate the environment before executing all rules with the `conda` directive.

If you want to use multiple cores, just do

```snakemake --use-conda --cores 12```

## Run by manually creating a `conda` environment

Similar to the above, you can manually create the environment by typing

```conda env create --name myenv --file envs/environment.yaml```

And activating it with

```source activate myenv``` 

From within the environment (`myenv`) run `snakemake`. This way there is a single environment for the workflow, that you can control from within (e.g. install more software). Make sure you are in the environment with `conda info --envs`. To exit the environment use `source deactivate`.

For more details on managing environments see [here](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html).

## Run without conda
In case you have all the necessary software in your path (see [software](https://github.com/csoneson/ARMOR/wiki/03-Installing-software-manually)) and you don't want to use `conda`, simply run the workflow without the `--use-conda` parameter:

```snakemake```
