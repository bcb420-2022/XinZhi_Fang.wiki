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

# References