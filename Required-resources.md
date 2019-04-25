![](https://github.com/csoneson/ARMOR/blob/benchmarks/img/benchmark_summary.pdf)

The memory usage and run time for the generation of each output file (grouped by the Snakemake rule) in the real data walk-
through, as reported by the benchmarking directive of Snakemake. RSS = Resident Set Size. IO = Input/Output.

The code for the real data walk-through is in the (`chiron_readataworkflow`)[https://github.com/csoneson/ARMOR/tree/chiron_realdataworkflow] branch of the ARMOR GitHub repository.

Note that for the most memory-intensive processes (STAR index building and alignment), the memory usage is largely independent of the number of reads, and instead depends mainly on the size of the reference genome (the figure above shows that the memory usage is similar for all STAR alignment runs, although the number of reads vary between 12.5 and 41 million across the samples). Similarly, the execution time for the most time consuming steps (STAR index building and DRIMSeq DTU analysis) is also largely independent of the number of reads. Thus, the required resource usage cannot be predicted from the number of reads alone.