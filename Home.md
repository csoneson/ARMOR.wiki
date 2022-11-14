# ARMOR workflow

![](https://github.com/csoneson/rnaseqworkflow/blob/master/img/dag_nice5.png)
This is a graph of the ARMOR (**A**utomated **R**eproducible **MO**dular **R**NA-seq) workflow. It shows all the steps in the workflow: Blue circles are rules run in `R`, orange circles from software called as shell commands. Dashed lines and light-colored circles are optional rules, controlled in `config.yaml`.

## Requirements

ARMOR requires snakemake and (optionally but recommended) conda. See the [snakemake manual](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) and the [conda user guide](https://conda.io/projects/conda/en/latest/user-guide/install/index.html) for help with the installation.

## Quick start

Assuming that snakemake and conda are installed (see above), here is how to quickly get started. Simply download and run ARMOR on the example dataset with following commands:

   ```
   git clone https://github.com/csoneson/ARMOR.git
   cd ARMOR && snakemake --use-conda --cores 2
   ```
This will clone the ARMOR repository to your computer, create conda environments with the required software and R packages installed and run the workflow on the small example dataset that we provide.

**Note:** The installation of the required software in the conda environments will take some time! And, this will likely not work on Mac OS X unless your system is setup with the necessary libraries to compile R packages; see [Managing software](https://github.com/csoneson/ARMOR/wiki/Managing-software)

## Using the ARMOR workflow
To use the ARMOR workflow on your own data, follow the steps outlined below carefully.

1. Clone this repository to your local machine and set the working directory to the cloned repository: 
	```
	git clone https://github.com/csoneson/ARMOR.git
	cd ARMOR
	```
1. [Prepare the input files](https://github.com/csoneson/ARMOR/wiki/Preparing-the-input-files)

1. [Prepare the configuration file (`config.yaml`)](https://github.com/csoneson/ARMOR/wiki/The-config.yaml-configuration-file)

1. Make sure that all the necessary software is available. This can be done in three ways:
   1. [Use conda to install software (recommended)](https://github.com/csoneson/ARMOR/wiki/Managing-software)
   2. [Set up and activate a `conda` environment](https://github.com/csoneson/ARMOR/wiki/Managing-software)
   3. [Install software manually](https://github.com/csoneson/ARMOR/wiki/Managing-software)

1. [Set up the proper experimental design and contrast(s) for differential expression analysis](https://github.com/csoneson/ARMOR/wiki/0Setting-up-the-DGE-analysis)

1. [Run the analysis](https://github.com/csoneson/ARMOR/wiki/Running-the-analysis)

1. [Visualize results with `iSEE`](https://github.com/csoneson/ARMOR/wiki/Visualizing-results-with-iSEE)

## Testing the setup
We provide a small example data set that you can use to test your setup: See [Testing the setup](https://github.com/csoneson/ARMOR/wiki/Testing-the-setup).

## Example of a real data analysis
If you want to see a real data analysis with the ARMOR workflow, please have a look at the `chiron_readataworkflow` branch of the ARMOR GitHub repository. You can find it [here](https://github.com/csoneson/ARMOR/tree/chiron_realdataworkflow). This example uses conda to manage the required software, including R and the installation of all R packages. More details can be found in the "Real data walk-through" section of our preprint:

S Orjuela*, R Huang*, KM Hembach*, MD Robinson, C Soneson: ARMOR: an Automated Reproducible MOdular workflow for preprocessing and differential analysis of RNA-seq data. [G3 (Bethesda) 9(7):2089-2096 (2019)](https://www.g3journal.org/content/9/7/2089.long).