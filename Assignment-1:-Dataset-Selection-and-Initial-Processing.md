# Objective
Select a bulk-RNAseq dataset from GEO. Perform exploratory data analysis to familiarize myself with the dataset, clean it, map genes to HGNC symbols, and normalize.

Started: February 11, 2022

Completed: February 14, 2022

Estimated time: 5hr

Actual time: 6hr

# Procedure
1. Using the code shown in lecture, I queried the GEOmetadb in order to find a dataset that satisfied the assignment requirements. Once my dataset was approved, I downloaded the supplementary and counts files.
2. I used the AnnotationDbi and org.Hs.dg.db R packages in order to map my gene names to HGNC symbols. 
3. Low count genes were filtered out based on total CPM across all samples
4. The data was then split into two separate datasets: samples from time point 1, and samples from time point 2. The authors split the data in a similar way in the paper associated with the dataset. This is because the study aims to explore if there are differentially expressed genes in patients that respond to treatment versus those that do not respond. Since the treatment takes time to take effect in patients, RNAseq was performed at two different time points. In my assignment, I will be performing all analyses twice, once for each time point in order to compare the Responders vs. Non-Responders at both time points.
5. Experimental group matrices were created to be passed into the DGEList object for downstream normalization.
6. Both datasets were normalized using DGEList and calcNormFactors.
7. Plots were made for exploratory data analysis for both datasets.
# Results

# Conclusion

# Outlook