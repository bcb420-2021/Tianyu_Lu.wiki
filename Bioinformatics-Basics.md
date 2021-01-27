Objective: go over _Bioinformatics basics_ in particular units including and after NCBI.  
Estimated time: 8hr  
Jan. 18, 2021  

## NCBI Database
MBP1 search: 3766 protein sequences, mostly from E. coli...  
[Entrez help page](https://www.ncbi.nlm.nih.gov/books/NBK3837/)  (Important!)
### Databases
* [Biosystems](https://www.ncbi.nlm.nih.gov/biosystems/) 
    * interface with KEGG
* [ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/) 
    * sequence to function for human genome variants
* [Gene Expression Omnibus](https://www.ncbi.nlm.nih.gov/geo/)
    * profiles might be of interest?  

### Searching
* Use quotes to force a phrase search  
* Example search
    * horse[Organism] AND protein kinase a[Protein Name] AND 200:230[Sequence Length]

## Data Integration
> Estimated time: 1hr  
> Actual time: 30min  
> Jan. 19, 2021  

Systematic name YER111C is Yeast fifth Right 111th open reading frame Crick (Wow!)   
Ensembl integrates model organism genome data, access with BioMart  
NCBI uses Entrez to "integrate" identifiers from different databases  
`BIN-Data_integration.R` includes 
*  Function to map RefSeq to UniProtKB identifiers
*  Use `match` to find locations of entries in a table

[biomaRt](https://bioconductor.org/packages/release/bioc/html/biomaRt.html)
* Todo  

## Expression Analysis
> Estimated time: 10min  
> Actual time: 7min  
> Jan. 26, 2021  

Useful reference for formats: https://genome.ucsc.edu/FAQ/FAQformat.html  

RNAseq reads might span introns!  

## GEO Database
> Estimated time: 10min  
> Actual time: 40min  
> Jan. 26, 2021 

GSE18388 has thymus expression of mice flown in space!
Study on the effect of seasoning in instant noodle: GSE101127   

`GEOmetadb.sqlite` is 11.1 GB!  

Make queries adapted from provided examples.  
Going to claim dataset GSE152418 once sign up opens.