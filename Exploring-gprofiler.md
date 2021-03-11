[Gprofiler](https://biit.cs.ut.ee/gprofiler/gost)

1. What is the top term returned in each data source?  

Reactome: immune system  
Go biologoical process: immune response  
Wiki pathways: allograft rejection  

2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)  

Reactome: 2326  
Go biologoical process: 2116   
Wiki pathways: 89  

3. How many genes from our query are found in the above genesets?  

Reactome: 427  
Go biologoical process: 330   
Wiki pathways: 272  

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?  

Yes results changed!  
Reactome: cellular response to interferon-gamma  
Go biologoical process: Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell    
Wiki pathways: Allograft Rejection   

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?  

Lots of pathways related to the immune system, T cells. Given that the amount of T lymphocyte infiltration is how [Verhaak et al.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3533304/) classified ovarian cancer as being immunoreactive, best guess is that this is an immunoreactive ovarian cancer subtype.

6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?  

Interesting... TFEC isn't found annotated in any pathway. Looks like [TFEC](https://www.genecards.org/cgi-bin/carddisp.pl?gene=TFEC) encodes a transcription factor that activates myosin, may be needed for cell growth/survival/differentiation. Being very differentially expressed might just reflect that the sample is a cancer sample (maybe it's also proliferative?)