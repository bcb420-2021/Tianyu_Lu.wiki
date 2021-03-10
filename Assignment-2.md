## Readings
> Estimated time: 1hr  
> Actual time: 1.5hr   
> Mar. 10, 2021  

[Toward a gold standard for benchmarking gene set enrichment analysis](https://academic.oup.com/bib/article/22/1/545/5722384)
* S2.2: interesting way to choose which method of thresholding to use for identifying significantly DE genes, particularly for downstream ORA
  * Use BH if between 1-25% of genes are DE
  * Use unadjusted p-values if BH gets less than 1% of genes
  * Use Bonferroni if BH gives >25% DE genes
ORA does decently well on ranking phenotypic relevance in the benchmark despite criticisms on its methodology  
They also recommend using ORA


## Differential gene expression

### Getting filtered data
> Estimated time: 1hr  
> Actual time: 1.5hr  
> Mar. 9, 2021
* Didn't take `log2` for filtering outliers, after taking `log2`, got 14105 - 13973 = 132 genes removed.
* Updated remove duplicates code in assignment 1
* Wow so ensembl IDs had one duplicate, fixed that in the code
* Also some NA values for HGNC gene names are "NA\t" or some delimiter?? 

### Contrast groups
* Healthy vs. any COVID patient (17 vs. 17)
* Mild vs. Severe COVID (maybe later)

### Get p-values
> Estimated time: 4hr  
> Actual time: 1.5hr  
> Mar. 9, 2021


ENSG00000254876 gives a lot of trouble! Just removed both entries because it comes up as duplicates when using `ExpressionSet`  
For limma:   
4963 pass BH < 0.05  
633 pass bonferroni < 0.05  

For edgeR:   
5067 pass FDR < 0.05

* p-value threshold:
* Corrected p-value threshold:

### Differentially expressed genes as volcano plot
* Highlight the genes indicated in the original paper
* Do the same procedure comparing mild to severe/ICU patients

### Heatmap
> Estimated time: 1hr  
> Actual time:   
> Date

* Make horizontal colour bar for annotating healthy/mild/severe/ICU patients  

## Thresholded over-representation

### Notes
NetPath: curated 20 pathway resources, but not updated  
iRefIndex: protein-protein interactions


* Method of choice: 
* Annotation data source: 

## Interpretation