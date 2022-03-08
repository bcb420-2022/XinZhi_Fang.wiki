# Objective

Started: March 7, 2022

Completed: March 7, 2022

Estimated time: 1hr

Actual time: 1.5hr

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
Wiki pathways, TYROBP causal network in microglia: 63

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

The four ovarian cancer subtypes (determined by expression) are clear cell, endometriod, mucinous, and serous (Schwartz et al., 2002). Since there are many interleukin cytokine genes in the list, it is unlikely for the list to represent serous ovarian cancers (Charbonneau et al., 2013). Thus, the remaining possibilities are clear cell, endometriod, and mucinous. One gene in the list is IDO1, 
which is an indoleamine 2, 3-dioxygenase. IDO is expressed in several of the ovarian cancer subtypes, but based on a study of 122 ovarian cancers, IDO had the highest frequency of expression in endometriod adenocarcinomas (Takao et al., 2007). This suggests that this list likely represents the endometriod ovarian cancer subtype.

**6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?**

GO Biological Processes: response to stimulus, response to stress, cellular response to stimulus, positive regulation of biological process\
Reactome: none\
Wiki pathways: none
# Conclusion

The given list of genes likely represents the endometriod ovarian cancer subtype. This is due to the large amount of immune-related pathways that were found using g:Profiler. 

# Outlook

g: Profiler is a useful tool for identifying what biological processes may be occurring in a sample.

# References

Donald R. Schwartz, Sharon L. R. Kardia, Kerby A. Shedden, Rork Kuick, George Michailidis, Jeremy M. G. Taylor, David E. Misek, Rong Wu, Yali Zhai, Danielle M. Darrah, Heather Reed, Lora H. Ellenson, Thomas J. Giordano, Eric R. Fearon, Samir M. Hanash, Kathleen R. Cho; Gene Expression in Ovarian Cancer Reflects Both Morphology and Biological Behavior, Distinguishing Clear Cell from Other Poor-Prognosis Ovarian Carcinomas1. Cancer Res 15 August 2002; 62 (16): 4722–4729.

Charbonneau, B., Goode, E. L., Kalli, K. R., Knutson, K. L., & Derycke, M. S. (2013). The immune system in the pathogenesis of ovarian cancer. Critical reviews in immunology, 33(2), 137–164. https://doi.org/10.1615/critrevimmunol.2013006813

Takao, M., Okamoto, A., Nikaido, T., Urashima, M., Takakura, S., & Saito, M. et al. (2007). Increased synthesis of indoleamine-2,3-dioxygenase protein is positively associated with impaired survival in patients with serous-type, but not with other types of, ovarian cancer. Oncology Reports. doi: 10.3892/or.17.6.1333

Uku Raudvere, Liis Kolberg, Ivan Kuzmin, Tambet Arak, Priit Adler, Hedi Peterson, Jaak Vilo: g:Profiler: a web server for functional enrichment analysis and conversions of gene lists (2019 update) Nucleic Acids Research 2019; doi:10.1093/nar/gkz369
