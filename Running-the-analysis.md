If all the paths and individual configurations are defined in the `config.yaml` file (see [configuration](https://github.com/csoneson/rnaseqworkflow/wiki/The-config.yaml-configuration-file)) and `conda` is available (see [conda environment](https://github.com/csoneson/rnaseqworkflow/wiki/conda-environment)), the workflow can be run from the command line by simply typing 

```snakemake --use-conda```

Snakemake will create a `conda` environment from the `envs/environment.yaml` file and it will activate the environment before executing all rules with the `conda` directive.

If you want to use multiple cores, just do

```snakemake --use-conda --cores 12```

In case you have all the necessary software in you path (see [software](https://github.com/csoneson/rnaseqworkflow/wiki/Installing-software-manually)) and you don't want to use `conda`, simply run the workflow without the `--use-conda` parameter:

```snakemake```
