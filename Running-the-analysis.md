If all the instructions above have been followed, and you have all necessary software in your path or an active `conda` environment, the workflow can be run from the command line by simply typing 

```snakemake```

This will generate all necessary output directories and run the analysis for the indicated samples. Alternatively, if you run

```snakemake --use-conda```

Snakemake will create a `conda` environment from the `envs/environment.yaml` file and it will activate the environment before executing all rules with the `conda` directive.

If you want to use multiple cores, just do

```snakemake --cores 12```
