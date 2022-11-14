* To check for errors in your inputs and parameter specifications, run 

```
snakemake [--use-conda] --cores 1 checkinputs
```

* For help with the software/R installation, please refer to the [Managing software](https://github.com/csoneson/ARMOR/wiki/Managing-software) page.

* If the snakemake error you get (typically starting with `RuleException:
CalledProcessError in line XXX of /ARMOR/Snakefile:`) points to a `Rmd` file, or to a rule invoking an R script (e.g. edgeR, DRIMseq, tximeta), check the `<output_folder>/Rout/` folder and look at the last `.Rout` or `.txt` file generated.

* If you can't figure out the problem, open an issue and paste the code. We will contact you as soon as we can.
