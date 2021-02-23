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

> Feb. 8-9, 2021  
> Estimated time: 2hr  
> Actual time:  2hr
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

[A scaling normalization method for differential expression analysis of RNA-seq data](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2010-11-3-r25)
* If there are more genes, or a subset is highly expressed, will take up "sequencer real estate", normalization by counts won't adjust for this
* M-value: fold change in the observed counts : total reads ratio between two samples
   * Ah! The lower the A value (absolute intensity) the more fold change you need for a gene to be considered DE
* What information can you gain from an M vs. A plot?
* Figure S7: looks like the *weighted* TMM method does reasonably well at estimating factor changes


## Second reading of paper for dataset
![](https://imgur.com/VuN08lr)
* Actually four groups (healthy, moderate, severe, ICU)

{|
!width="25%"| Name in paper
!width="25%"| Long name
!width="50%"| Biological significance 
|-
| IL-6
| Interleukin-6
| Produced after infection, but over-production can be inflammatory
|-
| TNF
| Tumor necrosis factor
| Secreted by macrophages, does what it says
|-
| S100A12
| S100-A12
| Can bind to calcium, zinc, copper! Activates immune cell response
|-
| TNFSF14
| Tumor necrosis factor ligand superfamily member 14
| .
|-
| OSM
| Oncostatin-M
| Growth inhibitor
|-
|}

## Data exploration, cleaning data

> Feb. 20, 2021  
> Estimated time: 2hr  
> Actual time:  1hr
> Objective: Go through lecture 4 slides

* Doesn't seem to have duplicate genes
* Went through normalization procedure with `edgeR` to find out data is already normalized...

## Identifier mapping

> Feb. 22, 2021  
> Estimated time: 2hr  
> Actual time:  3hr
> Objective: Go through lecture 5 slides

* Doesn't seem to have duplicate genes (wrong). But good thing that I looked at duplicate genes *after* filtering out low-counts and unmapped identifiers, only had four HGCN symbols that were mapped from two ENSEMBL IDs.
* Over 800 genes were mapped to an empty string as the HGNC symbol.