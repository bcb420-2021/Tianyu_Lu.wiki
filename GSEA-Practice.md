Download Java app  

Reasons for min/max geneset size parameters: as explained in the user guide, the normalized enrichment scores may not be accurate for very small or very large geneset sizes, and may lead to false positives especially for small genesets ([reference](https://www.gsea-msigdb.org/gsea/doc/GSEAUserGuideFrame.html)).  

Need to save the ranked list of genes in both `.txt` and `.rnk` extensions for running GSEAPreranked  

Top for Mesenchymal: HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION  
* Enrichment Score: 0.86
* Normalized: 2.57
* FDR: < 0.001
* 82 genes in leading edge  
* Top gene: FBN1: Fibrillin-1 "Structural component of the 10-12 nm diameter microfibrils of the extracellular matrix" from [UniProt](https://www.uniprot.org/uniprot/P35555). Makes sense because EMT requires movement and escape of cells!

Top for Immunoreactive: HALLMARK_INTERFERON_ALPHA_RESPONSE  
* Enrichment Score: -0.86
* Normalized: -2.89
* FDR: < 0.001
* 58 genes in leading edge
* Top gene: GBP4: Guanylate-binding protein 4. Expression appears to be induced by macrophages (from [UniProt](https://www.uniprot.org/uniprot/Q96PP9))


