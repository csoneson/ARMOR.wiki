# ARMOR workflow

![](https://github.com/csoneson/rnaseqworkflow/blob/master/img/dag_nice5.png)
This is a graph of the ARMOR (**A**utomated **R**eproducible **MO**dular **R**NA-seq) workflow. It shows all the steps in the workflow: Blue circles are rules run in `R`, orange circles from software called as shell commands. Dashed lines and light-colored circles are optional rules, controlled in `config.yaml`.

## Using the ARMOR workflow
To use the ARMOR workflow on your own data, follow the steps outlined below carefully.

1. Clone this repository to your local machine and set the working directory to the cloned repository: 
	```
	git clone https://github.com/csoneson/ARMOR.git
	cd ARMOR
	```
1. [Prepare the input files (FASTQ files and a metadata file)](https://github.com/csoneson/ARMOR/wiki/Preparing-the-input-files)

1. [Prepare the configuration file (`config.yaml`)](https://github.com/csoneson/ARMOR/wiki/The-config.yaml-configuration-file)

1. Make sure that all the necessary software is available. This can be done in three ways:
   1. [Using conda to install software (recommended)](https://github.com/csoneson/ARMOR/wiki/Managing-software)
   2. [Set up and activate a `conda` environment](https://github.com/csoneson/ARMOR/wiki/Managing-software)
   3. [Install software manually](https://github.com/csoneson/ARMOR/wiki/Managing-software)

1. [Set up the proper experimental design and contrast(s) for differential expression analysis](https://github.com/csoneson/ARMOR/wiki/0Setting-up-the-DGE-analysis)

1. [Run the analysis](https://github.com/csoneson/ARMOR/wiki/Running-the-analysis)

1. [Visualize results with `iSEE`](https://github.com/csoneson/ARMOR/wiki/Visualizing-results-with-iSEE)

## Testing the setup
We provide a small example data set that you can use to test your setup: See [Testing the setup](https://github.com/csoneson/ARMOR/wiki/Testing-the-setup).

## Example of a real data analysis
In the `chiron_readataworkflow` branch of the github repository, we provide the code and setup of a real data analysis with the ARMOR workflow. You can find it [here](https://github.com/csoneson/ARMOR/tree/chiron_realdataworkflow). This example uses conda to manage the required software and R, including the installation of all R packages. More details can be found in the paper **TODO: add link to preprint/paper**.

For a detailed explanation of how to set up the `config.yaml` file and how to run the workflow, please see the "Using the ARMOR workflow" section above.
