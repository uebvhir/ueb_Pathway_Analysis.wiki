# UEB Pathway Analysis Wiki

This document provides guidelines and examples of the analyses that can be performed on one or more gene lists to help gain biological insight on the results of some type of omics data analysis (e.g. selection of differentially expressed genes). 

Overall these analyses are known as **Pathway Analysis**. Although one could discuss the exact meaning of the term we will keep it and from now on it will be used to describe any analysis based on a list of genes or other molecular features obtained from an omics data analysis.

There is a huge variety of methods and tools for doing pathway analysis. [Khatri (2012)](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1002375) is still a good reference to provide a good comparative overview. We refer the reader to this and similar papers and go straight to the list of recommended tools.

We start providing three recommendations. As it will be seen this does not mean three programs but three approaches that can be undertaken to do a basic pathway analysis from a list of features. As the page progresses we expect to add more examples, more tools, and more explanations.

# Tools for Pathway Analysis

The three approaches described below differ in sophistication and in difficulty. 
* The simplest one is the first that only requires providing a list of genes and going through some web pages. 
* The next one is a protocol described in a recent Nature paper that requires using a variety of programs to be completed. While "intended for biologists" it requires at least some time to learn what each tool does, how to set the parameters and how to interpret the results.
* The last one relies on Bioconductor and R and, as such, requires some familiarity with the use of R for bioinformatic analysis.

These are the three options described:

1. The most `popular pathway databases are The Gene Ontology (www.geneontology.org) and Reactome (www.reactome.org)
