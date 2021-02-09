## Finding a GEO series

> Jan. 26, 2021  
> Time: 2hr  
> Objective: find an interesting GEO series with good coverage

* Found [GSE115071](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE115071) related to music, but looks like only contains microRNAs :(
* Search for "biologic" in the title with aim of finding systems response to biologics (e.g. anticancer peptides), instead found response to COVID-19 
* Chose [GSE152418](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE152418) because it had only one supplementary file


## Look at the data

> Feb. 8, 2021  
> Estimated time: 2hr  
> Actual time: 30min  
> Objective: read the paper associated with the data  

[Associated paper](https://science.sciencemag.org/content/369/6508/1210)
* Samples from peripheral blood mononuclear cells (T-cells, B-cells, natural killer cells, monocytes, *not* red blood cells)
* Has bulk RNA-seq data, but have multiple experimental techniques (CITE-seq (combines transcriptome with proteome info), and single cell RNA-seq)
* 17 healthy, 17 COVID patients
* The columns with nCoV (17 total) are probably the COVID patients

## Normalization methods

> Feb. 8, 2021  
> Estimated time: 2hr  
> Actual time: 1.5hr  
> Objective: read provided papers on normalization techniques

[Selecting between-sample RNA-Seq normalization methods from the perspective of their assumptions](https://pubmed.ncbi.nlm.nih.gov/28334202/)
* Between-sample
   * Need to remove differences in sequencing depth and global shifts in counts
   * `edgeR` uses Trimmed Mean of the M-values (TMM) (more detail in the edgeR paper)
   * Just normalizing by library size fails when mRNA/cell is different in each sample (probably the case)
   * Normalization by distribution works well if there is symmetry (same number of upreg and downreg genes)
   * Normalization by testing (instead of picking one reference sample, picks a set of samples that could be non DE using hypothesis testing, then normalize) <-- this sounds most reasonable, can handle more asymmetry
   * From figure 6, seems that TMM still works decently with asymmetric expression, so we can use that?
   * Choice of method depends on definition of differential expression
      * mRNA/cell: don't use /total counts
      * mRNA/transcriptome: /total counts work well, can do this if mRNA/cell produces weird results