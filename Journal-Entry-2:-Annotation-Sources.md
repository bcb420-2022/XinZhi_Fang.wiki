# Objective

Started: March 1 2022

Completed: March 1 2022

Estimated time: 1hr

Actual time: 1hr

# Procedure

Searched online for various annotation resources for genomics data, and selected the [Comparative Toxicogenomics Database (CTD)](https://ctdbase.org/).

# Results
 1. What sort of data is it? What sort of information does it offer us?

This dataset offers data on interactions between chemicals and genes/proteins, as well as relationships between different chemicals and diseases. This dataset can be used to look up genes from bulk RNA-seq and identify what chemicals the gene may have interactions with. For example, if we have expression data from a patient at two time points, before and after being treated with a medication that contains a certain chemical, we can use CTD to see if the difference in gene expression between the two points is likely due to that chemical or not.

 2. When and where was it published? Was it published?

The CTD was first published in 2003 in the journal Environmental Health Perspectives. Since then, there have been 46 other publications related to this database, all of which describe new data added to the database or different types of analyses that can be performed with the database. The database was released publicly in 2004. The current version of the database was published in 2020, in Nucleic Acids Research.

 3. Is this annotation set updated regularly or is it a static source?

This annotation set is still being updated as more interactions between chemicals and genes are published. As well, the authors are also working on curating a dataset for chemical-phenotype interactions.

 4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)

The data can be found on the [CTD website](https://ctdbase.org/).

 5. How is the data formatted and released? Does it exist in some sort of standard file format?

The data is formatted as searchable tables on the website. It is also available for download as a series of zipped CSV, TSV, or XML files. The downloaded data contains columns for the name of the chemical, an identifier for the chemical, the HGNC GeneSymbol, NCBI GeneID, GeneForms, the scientific organism name, the NCBI OrganismID, the interaction between the chemical and the gene, the InteractionActions, as well as the PubMedIDs of the papers that discuss the interaction.
 
 6. What identifiers are associated with these annotations?

These annotations are each associated with HGNC GeneSymbols as well as NCBI GeneIDs.
# Conclusion and Outlook

Overall, this dataset looks like an extremely useful resource for chemical-gene interactions. I think it's helpful that the dataset is available for download in a variety of different file types. This makes it much easier for researchers to query multiple genes/chemicals at once, rather than having to rely on the browser.

I was also impressed that the authors manually curated this dataset. Each entry has a description of whether the chemical increases or decreases expression of the gene. It also describes what the gene may have been co-treated with. This must have taken a lot of effort on the part of the authors as it involves looking through potentially thousands of papers and summarizing each one.

# References

1. Mattingly CJ, Colby GT, Forrest JN, Boyer JL. The Comparative Toxicogenomics Database (CTD). Environ Health Perspect. 2003 May;111(6):793-5.

2. Davis AP, Grondin CJ, Johnson RJ, Sciaky D, Wiegers J, Wiegers TC, Mattingly CJ The Comparative Toxicogenomics Database: update 2021. Nucleic Acids Res. 2020 Oct 17.


