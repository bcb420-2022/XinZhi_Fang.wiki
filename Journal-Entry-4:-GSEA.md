# Objective

Started: March 21 2022

Completed: March 22 2022

Estimated time: 1hr

Actual time: 1.5hr

# Procedure
1. Downloaded the pathways file from the Bader Lab server using curl and downloaded the ranks file from github.
2. Cleaned up the ranks data and got it into the format that I needed for GSEA.
3. Ran GSEA on the ranked gene list using the fgsea R package, with the parameters specified in the assignment handout.

# Results
**1. Explain the reasons for using each of the above parameters.**

The rank file provides a list of genes associated with the mesenchymal and immunoreactive subtypes of ovarian cancer, as well as a statistic that ranks them based on differential expression. The pathways parameter is used to provide a list of gene sets that represent different pathways that may be up- or down-regulated in the gene list. For this assignment, we used the GO:BP pathways because we are interested in which biological processes are different between the two subtypes. The minimum and maximum geneset sizes are to ensure stability, as the normalized enrichment score (NES) can be unstable for genesets that are either too large or too small (Subramanian et al., 2005).


**2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:**


**Mesenchymal:**
* pathway: HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION 
* p-value: 0.0108
* ES: 0.864
* NES: 2.61
* FDR: 0.124
* Number of genes in leading edge: 82
* Top gene: FBN1 


**Immuno:**
* pathway: HALLMARK_INTERFERON_ALPHA_RESPONSE
* p-value: 0.1
* ES: -0.857
* NES: -2.88
* FDR: 0.199
* Number of genes in leading edge: 58
* Top gene: GBP4

# Conclusion


# Outlook

# References
1. G. Korotkevich, V. Sukhov, A. Sergushichev. Fast gene set enrichment
  analysis. bioRxiv (2019), doi:10.1101/060012
