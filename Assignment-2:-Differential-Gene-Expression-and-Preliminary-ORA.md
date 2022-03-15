# Objective

Started: March 13 2022

Completed: March 15 2022

Estimated time: 5h

Actual time: 12h

# Procedure
1. Read in the normalized data
2. Perform differential expression analysis by fitting a model to the data
3. Correct p-values using Benjamini-Hochberg method
4. Perform ORA by looking at significant DE genes and mapping them to pathways using gprofiler
5. Threshold ORA results to find significant pathways.

# Results
In this assignment, we found that between the R and NR groups at T2, there are genes that are differentially expressed. Specifically, in the R groups, several pathways are upregulated. These pathways are related to protein and organonitrogen synthesis, both of which are associated with recovery from sepsis. This supports the results presented by the original authors, despite the pathways found being different. The authors found pathways associated with the immune system to be upregulated in the R group, which also indicates recovery from sepsis. However, it is important to note that the authors also specified their model differently from my approach. Both my results and the authors' agree in the sense that the R groups have upregulated pathways that are associated with recovery from sepsis.

# Conclusion
In conclusion, sepsis treatment should not utilize a one-size-fits-all approach, as both my analysis and the authors' original work have shown that responders and non-responders exhibit differential gene expression. As sequencing costs decrease, it may be useful to perform RNA-seq on patients suffering from sepsis in order to see what type of treatment may best suit them.

# Outlook
One frustration I had while doing this assignment was the lack of detail in the methods section of the original study. The authors did not mention what type of normalization they used, and I was not able to find it in their supplementary materials. I also could not find a repository for their code, which I think should be standard for any type of bioinformatic analyses. In the end, although I took a slightly different approach from their analysis, I think I would not have been able to reproduce their results due to the lack of information.

One aspect I did appreciate was that the authors used rather stringent thresholds for all of their statistical analyses. Typically, a p-value of 0.05 is standard, but in some cases the authors even used 0.001. I think it would be useful if the authors explained their justifications for each of their p-values, and compared their results to other thresholds.

In the future, I would like to try specifying a different model for my analysis to see if I can come closer to reproducing the original results. I would also like to compare the new model to my current model and see if different pathways can be found. I think this would be an interesting exercise in reproducibility as well as experiment design.

# References
1. Barcella, M., Bollen Pinto, B., Braga, D., D’Avila, F., Tagliaferri, F., & Cazalis, M. et al. (2018). Identification of a transcriptome profile associated with improvement of organ function in septic shock patients after early supportive therapy. Critical Care, 22(1). doi: 10.1186/s13054-018-2242-3