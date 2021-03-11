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
5067 pass BH < 0.05 (over 25% of all genes)
747 pass bonferroni < 0.05 (5.7% of all genes) <-- use this one

* p-value threshold:
* Corrected p-value threshold:

### Differentially expressed genes as volcano plot
* Highlight the genes indicated in the original paper
* Do the same procedure comparing mild to severe/ICU patients
* So `pch` actually is the style of the scatter plot markers

### Heatmap
> Estimated time: 1hr  
> Actual time: 1hr  
> Mar. 10, 2021

* Make horizontal colour bar for annotating healthy/mild/severe/ICU patients  
* Patient severity information is embedded in each GSM entry, can't find this in their paper nor supplemental... so do this manually.

| Name   | Type          | Sex   |
| ------------- |---------------| ------|
|GSM4614985	S145_nCOV001_C| Moderate |M|
|GSM4614986	S147_nCoV001EUHM-Draw-1| Moderate|F|
|GSM4614987	S149_nCoV002EUHM-Draw-2|Severe|M|
|GSM4614988	S150_nCoV003EUHM-Draw-1|Severe|F|
|GSM4614989	S151_nCoV004EUHM-Draw-1|ICU|M|
|GSM4614990	S152_nCoV006EUHM-Draw-1|Severe|M|
|GSM4614991	S153_nCoV007EUHM-Draw-1|Moderate|F|
|GSM4614992	S154_nCoV0010EUHM-Draw-1|Severe|F|
|GSM4614993	S155_nCOV021EUHM|ICU|F|
|GSM4614994	S156_nCOV024EUHM-Draw-1|Severe|M|
|GSM4614995	S157_nCOV0029EUHM|Moderate|F|
|GSM4614996	S175_nCoV024EUHM-Draw-2|ICU|M|
|GSM4614997	S176_nCoV025EUHM-Draw-1|Severe|F|
|GSM4614998	S177_nCoV025EUHM-Draw-2|ICU|F|
|GSM4614999	S178_nCoV028EUHM-Draw-1|Severe|M|
|GSM4615000	S179_nCoV033EUHM-Draw-1|Severe|M|
|GSM4615001	S180_nCoV034EUHM-Draw-1|Moderate|F|
|GSM4615003	S061_257|Healthy|M|
|GSM4615006	S062_258|Healthy|F|
|GSM4615008	S063_259|Healthy|F|
|GSM4615011	S064_260|Healthy|M|
|GSM4615014	S065_261|Healthy|F|
|GSM4615016	S066_265|Healthy|M|
|GSM4615019	S067_270|Healthy|F|
|GSM4615022	S068_272|Healthy|M|
|GSM4615025	S069_273|Healthy|F|
|GSM4615027	S070_279|Healthy|M|
|GSM4615030	S071_280|Healthy|F|
|GSM4615032	S181_255|Healthy|M|
|GSM4615033	S182_SHXA10|Healthy|F|
|GSM4615034	S183_263|Healthy|F|
|GSM4615035	S184_SHXA18|Healthy|M|
|GSM4615036	S185_266|Healthy|F|
|GSM4615037	S186_SHXA14|Healthy|M|

## Thresholded over-representation

### Notes
NetPath: curated 20 pathway resources, but not updated  
iRefIndex: protein-protein interactions


* Method of choice: 
* Annotation data source: 

## Interpretation