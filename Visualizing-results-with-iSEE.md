
The objects stored in the output file of the workflow (`<output_directory>/outputR/shiny_sce.rds`) can be directly used as input to the [`iSEE`](https://bioconductor.org/packages/iSEE/) package in order to generate a shiny application where the results can be viewed. After installing `iSEE`, the following code will start a shiny application where you can browse the results:

```
library(iSEE)

sce <- readRDS("<output_directory>/outputR/shiny_sce.rds")

# sce on gene level
sce_g <- sce$sce_gene

# sce on transcript level
sce_t <- sce$sce_tx

# for example to see results on gene level
app <- iSEE(sce_g)
shiny::runApp(app)
```

### Further customization

The [`iSEE`](http://bioconductor.org/packages/iSEE) package is highly customizable and full details are available from the package landing page: [http://bioconductor.org/packages/iSEE](http://bioconductor.org/packages/release/bioc/html/iSEE.html). 

An example panel customization with a set of standard RNA-seq visualizations is provided in [`chiron_realdataworkflow` branch](https://github.com/csoneson/ARMOR/tree/chiron_realdataworkflow) in the [`E-MTAB-7029/run_iSEE.R` file](https://github.com/csoneson/ARMOR/blob/chiron_realdataworkflow/E-MTAB-7029/run_iSEE.R).