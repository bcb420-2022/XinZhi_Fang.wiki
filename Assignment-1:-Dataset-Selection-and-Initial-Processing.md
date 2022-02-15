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
I was able to clean and normalize the dataset using TMM normalization. However, I was unhappy with having to drop several genes due to poor mapping. The authors of the original study also did the same thing, but didn't provide a great justification for doing so. I would like to try mapping with a different human genome build, but I didn't want to use a different one from the authors as it would make it difficult to compare my DE results with the ones in the paper later on.
# Conclusion
Cleaning and normalization of the data are really important preprocessing steps for DE analyses. It was almost impossible to work with the uncleaned data and the majority of the work was wrangling it into a usable format. I hope standardization will become more common and strict in bioinformatics.

# Outlook
Overall, one of the more challenging parts of this assignment was finding an appropriate dataset. I wanted to find one with interesting experimental conditions, but I wasn't sure initially how many biological replicates would be sufficient. I also started out by looking on the GEO website for datasets, but it was really hard to navigate and the results couldn't be filtered as much as I would like. I realized that using the GEOmetadb package in R was much more efficient because it let me use SQL queries to limit my search to only datasets that would satisfy the assignment requirements.

This experience with looking for datasets made me realize that standardization is lacking in many aspects of bioinformatics. Although standards such as MIAME and MINSEQE exist, I feel like they are not stringent enough as the datasets on GEO are still very confusing and sometimes unclear about the experiment design. One frustration I had was that the dataset supplementary files are uploaded in whatever way the authors would like. I came across excel files, tar files, and text files, and each one had to be parsed in a different way. This is one area that could benefit from more guidelines. 

Another frustration was the lack of experimental design information and metadata. For my selected dataset, I had to download a metadata file from SRA Run Selector in order to determine the experimental groups the samples belonged to. I think it would have been very easy for the authors to include this information in the counts file by incorporating it into the patient ID, so that other users don't have to download additional files. Furthermore, the metadata file contained duplicate entries as well as missing entries, thus 11 out of the 61 samples in the dataset could not be properly assigned to a group. This is a huge oversight and incurs severe limitations on the analysis. 
