# Objective

Started: April 2, 2022

Completed: April 5, 2022

Estimated time: 10hr

Actual time: 12hr

# Procedure
1. Perform GSEA on my ranked lists from A2
2. Create an enrichment map
3. Analyze results and compare with A2 results

# Results
In this assignment, I found several themes in both my T1 and T2 data after using my enrichment results to create networks in Cytoscape.
For both the T1 and T2 data, the significant themes seemed to relate to actual sepsis symptoms that have been well-documented in literature.

# Outlook
Overall, I feel like in most types of bioinformatic analyses, there are many subtleties that are easily overlooked. For example, it is often tempting to just go with default thresholds without thinking about whether that threshold is appropriate for your own data. As well, when specifying the model, there are many choices of libraries, such as limma and edgeR. As a bioinformatician, it is important to think carefully about what tools we are using and whether or not it is appropriate for our goals. This will not only ensure more accurate results, but encourage reproducibility, because we can justify selecting certain tools. 

I think it is also important to know the meaning behind certain analyses and calculations without just taking them for granted. For example, it is helpful to know what the NES actually means because that will allow us to better interpret our data. Although we don't have to work directly with these values since EnrichmentMap does it for us, it is still important because having a deeper understanding of our data allows us to make sure the tools we use are working correctly.

Another aspect that I am interested in learning more about is what constitutes an appropriate subgraph of the full network. Since it was mentioned in lectures that sometimes we may only want to look at a subgraph, I would like to know how many nodes we can discard before we lose too much information about the experiment. Even though I set the q-value threshold to be quite low (0.01) for the enrichment map, I still had thousands of nodes that made my graph difficult to read. Some of the clusters formed by AutoAnnotate also seemed very small, consisting of only one node with one edge. In the future, I would like to try deleting these clusters to see if that would affect the overall themes in the network.