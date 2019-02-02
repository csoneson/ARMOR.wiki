The analysis report templates 
* [`scripts/edgeR_dge.Rmd`](https://github.com/csoneson/ARMOR/blob/master/scripts/edgeR_dge.Rmd) and 
* [`scripts/DRIMSeq_dtu.Rmd`](https://github.com/csoneson/ARMOR/blob/master/scripts/DRIMSeq_dtu.Rmd)

contain the basic code to perform differential expression analysis and following gene set analysis with [edgeR](https://bioconductor.org/packages/edgeR/) and differential transcript usage analysis with [DRIMSeq](https://bioconductor.org/packages/DRIMSeq/). However, you need to modify the reports in order to perform the proper analysis for your data. 

All places where you _need_ to confirm or modify the code to correspond to the analysis you want to do are indicated by `******** [MODIFY] ********`, where `[MODIFY]` indicates the action that needs to be taken (for example, [here](https://github.com/csoneson/ARMOR/blob/39b32c3fae8e17dfd89ccf8c3a8c9cb99f939088/scripts/edgeR_dge.Rmd#L167-L177) you need to specify the proper design for your experiment). As a minimum, you need to define the *design* and the *contrast(s)* you would like to use, based on the variables defined in the `metadata` text file. You can also make additional modifications, but make sure that the reports save a list of `SummarizedExperiment` objects, in order to use these for the suggested downstream visualization. 
