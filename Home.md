# cool-name RNA-seq workflow

![](https://github.com/csoneson/rnaseqworkflow/blob/diagram/dag_nice3.png)

## Using the RNA-seq workflow
To use the RNA-seq workflow on your own data, follow the steps outlined below carefully

1. Clone this repository to your local machine and set the working directory to the cloned repository: 

	```
	git clone https://github.com/csoneson/rnaseqworkflow.git
	cd rnaseqworkflow
	```

1. [Prepare the input files (FASTQ files and a metadata file)](https://github.com/csoneson/rnaseqworkflow/wiki/Preparing-the-input-files)

1. [Prepare the configuration file (`config.yaml`)](https://github.com/csoneson/rnaseqworkflow/wiki/The-config.yaml-configuration-file)

1.	Make sure that all the necessary software is available. This can be done in two ways:

	a. [Set up and activate a `conda` environment](https://github.com/csoneson/rnaseqworkflow/wiki/conda-environment)
	
	b. [Install software manually](https://github.com/csoneson/rnaseqworkflow/wiki/Installing-software-manually)

1. [Set up the proper experimental design and contrast(s) for differential expression analysis](https://github.com/csoneson/rnaseqworkflow/wiki/Setting-up-the-DGE-analysis)

1. [Run the analysis](https://github.com/csoneson/rnaseqworkflow/wiki/Running-the-analysis)

## Testing the setup
See [Testing the setup](https://github.com/csoneson/rnaseqworkflow/wiki/Testing-the-setup)

## Visualizing results with `iSEE`

The output file of the workflow (`output/outputR/shiny_sce.rds`) can be directly used as input to the [`iSEE`](https://bioconductor.org/packages/release/bioc/html/iSEE.html) package in order to generate a shiny application where the results can be viewed. After installing `iSEE`, the following code will start a shiny application where you can browse the results:

```
library(iSEE)

sce <- readRDS("example_data/output/outputR/shiny_sce.rds")

# sce on gene level
sce_g <- sce$sce_gene

# sce on transcript level
sce_t <- sce$sce_tx

# for example to see results on gene level
app <- iSEE(sce_g)
shiny::runApp(app)
```

## Interactive R sessions

Note that this repository includes an `.Renviron` file which is used to automatically configure R on startup. This is useful when you have an active conda environment and you want to explore your data in an interactive R session (started in the rnaseqworkflow directory). The `.Renviron` file removes any user specific library paths on startup, ensuring that you will only have access to R packages that are installed in the active conda environment.
