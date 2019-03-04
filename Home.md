# ARMOR workflow

![](https://github.com/csoneson/rnaseqworkflow/blob/master/img/dag_nice4.png)
This is a graph of the ARMOR (**A**utomated **R**eproducible **MO**dular **R**NA-seq) workflow. It shows all the steps in the workflow: Blue circles are rules run in `R`, orange circles from software called as shell commands. Dashed lines and light-colored circles are optional rules, controlled in `config.yaml`.

## Using the ARMOR workflow
To use the ARMOR workflow on your own data, follow the steps outlined below carefully.

1. Clone this repository to your local machine and set the working directory to the cloned repository: 
	```
	git clone https://github.com/csoneson/ARMOR.git
	cd ARMOR
	```
1. [Prepare the input files (FASTQ files and a metadata file)](https://github.com/csoneson/ARMOR/wiki/01-Preparing-the-input-files)

1. [Prepare the configuration file (`config.yaml`)](https://github.com/csoneson/ARMOR/wiki/02-The-config.yaml-configuration-file)

1. Make sure that all the necessary software is available. This can be done in two ways:

	a. [Set up and activate a `conda` environment](https://github.com/csoneson/ARMOR/wiki/03-Managing-software)
	
	b. [Install software manually](https://github.com/csoneson/ARMOR/wiki/https://github.com/csoneson/ARMOR/wiki/04-Installing-software-manually)

1. [Set up the proper experimental design and contrast(s) for differential expression analysis](https://github.com/csoneson/ARMOR/wiki/06-Setting-up-the-DGE-analysis)

1. [Run the analysis](https://github.com/csoneson/ARMOR/wiki/07-Running-the-analysis)

1. [Visualize results with `iSEE`](https://github.com/csoneson/ARMOR/wiki/09-Visualizing-results-with-iSEE)

## Testing the setup
We provide a small example data set that you can use to test your setup: See [Testing the setup](https://github.com/csoneson/ARMOR/wiki/04-Testing-the-setup).

