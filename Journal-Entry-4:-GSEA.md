# Objective

Started: March 21 2022

Completed: March 22 2022

Estimated time: 1hr

Actual time: 1.5hr

# Procedure
1. Downloaded the pathways file from the Bader Lab server using curl and downloaded the ranks file from github.
2. Cleaned up the ranks data and got it into the format that I needed for GSEA.
3. Ran GSEA on the ranked gene list using the fgsea R package, with the parameters specified in the assignment handout and 1000 permutations.

# Results
**1. Explain the reasons for using each of the above parameters.**

The rank file provides a list of genes associated with the mesenchymal and immunoreactive subtypes of ovarian cancer, as well as a statistic that ranks them based on differential expression. The pathways parameter is used to provide a list of gene sets that represent different pathways that may be up- or down-regulated in the gene list. For this assignment, we used the GO:BP pathways because we are interested in which biological processes are different between the two subtypes. The minimum and maximum geneset sizes are to ensure stability, as the normalized enrichment score (NES) can be unstable for genesets that are either too large or too small (Subramanian et al., 2005). The purpose of using permutations in GSEA is to correct for multiple hypothesis testing. I used 1000 permutations as this is what's recommended by the Broad Institute, since more permutations increases the accuracy of the analysis.


**2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:**


**Mesenchymal:**
* pathway: HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION 
* p-value: 0.00115
* ES: 0.864
* NES: 2.57 
* FDR: 0.0219
* Number of genes in leading edge: 82
* Top gene: FBN1 


**Immuno:**
* pathway: HALLMARK_INTERFERON_ALPHA_RESPONSE
* p-value: 0.00439
* ES: -0.857
* NES: -2.88
* FDR: -2.98
* Number of genes in leading edge: 58
* Top gene: GBP4

# Conclusion
the results from our GSEA match what we would expect from the two subtypes of ovarian cancer. The epithelial mesenchymal transition pathway is upregulated in the mesenchymal subtype, where as the interferon alpha response pathway is upregulated in the immunoreactive pathway. Interferon alpha is involved when infection is present in the body, so it makes sense that this is the top pathway in the immunoreactive subtype.

In the mesenchymal subtype, the top gene is FBN1, or the Fibrillin 1 gene. This gene is responsible for making a protein that is transported out of the extracellular matrix. This matches the epithelial-mesenchymal transition (EMT) pathway because EMT is characterized by an increased production of components in the extracellular matrix (Kalluri and Neilson, 2003).

In the immunoreactive subtype, the top gene is GBP4, or Guanylate Binding Protein 4. This gene is induced by interferon and hydrolyzes GTP to GDP and GMP(Vestal, 2005). This matches the interferon alpha response as it is likely that GBP4 was activated by interferon alpha.

# Outlook
When completing this assignment, I also tried running GSEA on only the mesenchymal genes, and only the immunoreactive genes. This gave me very different results compared to when I used the entire list. This shows how important it is to use the correct background when doing GSEA, as it is possible to get incorrect results if the wrong background is used.

I also chose to use the fgsea R package rather than using the original GSEA method suggested in class. This is because I found it much easier to use an R package rather than a java program even if I could call it from R. As well, the fgsea package is optimized to run much faster than other GSEA packages so it is possible to use more permutations and get more accurate results.

I noticed that the number of permutations used can alter the results from GSEA. I initially only did 100 permutations, and the p-value I got for the top pathway for the immunoreactive subtype was 0.1, which in most circumstances would not qualify as statistically significant. However, after increasing the number of permutations to 1000, I was able to get a p-value of 0.00439. Since more permutations are supposed to yield more accurate results, I am more confident in the p-value from the run with 1000 permutations. However, this does make me wonder if the p-values will just decrease monotonically as the number of permutations increase, as this could lead to p-hacking.

# References
1. Subramanian, A., Tamayo, P., Mootha, V., Mukherjee, S., Ebert, B., & Gillette, M. et al. (2005). Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles. Proceedings Of The National Academy Of Sciences, 102(43), 15545-15550. doi: 10.1073/pnas.0506580102

2. Mootha, V., Lindgren, C., Eriksson, KF. et al. PGC-1α-responsive genes involved in oxidative phosphorylation are coordinately downregulated in human diabetes. Nat Genet 34, 267–273 (2003). https://doi.org/10.1038/ng1180

3. G. Korotkevich, V. Sukhov, A. Sergushichev. Fast gene set enrichment
  analysis. bioRxiv (2019), doi:10.1101/060012

4. Kalluri R, Neilson EG. Epithelial-mesenchymal transition and its implications for fibrosis. J Clin Invest. 2003 Dec;112(12):1776-84. doi: 10.1172/JCI20530. PMID: 14679171; PMCID: PMC297008.

5. Vestal DJ. The guanylate-binding proteins (GBPs): proinflammatory cytokine-induced members of the dynamin superfamily with unique GTPase activity. J Interferon Cytokine Res. 2005 Aug;25(8):435-43. doi: 10.1089/jir.2005.25.435. PMID: 16108726.
