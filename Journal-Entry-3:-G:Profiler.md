# Objective

Started: March 7, 2022

Completed: March 7, 2022

Estimated time: 1hr

Actual time: 

# Procedure
Use the given list of genes and run a G:Profiler query using the Reactome, GO Biological Processes, and Wiki pathways data sources. Answer questions related to the search results.

# Results
**1. What is the top term returned in each data source?**\
GO Biological Processes: immune system process\
Reactome: Immune System\
Wiki pathways: TYROBP causal network in microglia

**2. How many genes are in each of the above genesets returned?**\
GO Biological Processes, immune system process: 2748\
Reactome, immune system: 2041\
Wiki pathways, TYROBP causal network in microglia: 63\

**3. How many genes from our query are found in the above genesets?**

GO Biological Processes: 287\
Reactome: 218\
Wiki pathways: 27

**4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**

Limiting the size of the returned settings did change the results. The new top hits are as follows:\
GO Biological Processes: Antigen processing and presentation\
Reactome: Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell\
Wiki pathways: TYROBP causal network in microglia

**5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?**

Based on work done by ___, the four ovarian cancer subtypes (determined by expression) are clear cell, endometriod, mucinous, and serous. Since there are many interleukin cytokine genes in the list, it is unlikely for the list to represent serous ovarian cancers(https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3940260/). Thus, the remaining possibilities are clear cell, endometriod, and mucinous. One gene in the list is IDO1, 
which is an indoleamine 2, 3-dioxygenase. IDO is expressed in several of the ovarian cancer subtypes, but based on a study of 122 ovarian cancers, IDO had the highest frequency of expression in endometriod adenocarcinomas (https://www.spandidos-publications.com/or/17/6/1333). This suggests that this list likely represents the endometriod ovarian cancer subtype.

**6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?**

GO Biological Processes: response to stimulus, response to stress, cellular response to stimulus, positive regulation of biological process\
Reactome: none\
Wiki pathways: none
# Conclusion

# Outlook
