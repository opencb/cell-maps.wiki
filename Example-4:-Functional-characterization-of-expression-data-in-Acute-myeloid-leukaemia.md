We downloaded a microarray experiment from GEO GDS715 ([Stegmaie et al. 2004](http://www.nature.com/ng/journal/v36/n3/full/ng1305.html)). It describes a set of Acute Myeloid Leukemia (AML) samples treated with a panel of compounds inducing, with different success, their differentiation to mature cells. The gene expression data of each AML sample treated with a compound was compared to the expression data of the negative controls, AML cells and AML cells treated with compounds that do not alter gene expression. For the comparison between both conditions, we applied a Student t-test to every pair of classes: AML+compound and control.

The output of Expression Differencial Analysis is a set of lists of genes, sorted by the t statistic or, in other words, by their importance in the difference between the compound action versus AML status. Then we wanted to give different functional annotation to these lists using Gene Set Network Enrichment.

Examples of Gene Set Network Enrichment input list files:

AML + sulmazole
AML + fluorouridine
AML + phenanthroline
For each input list file, create a new project (e.g. AML_sulmazole) and start a new Gene Set Network Enrichment Analysis job in the Functional analysis >> Gene Set Network Enrichment section of the tools. Theses are the steps:

Define your input file
Nature of the lists: Genes
Choose the organism: Homo sapiens
Interactome confidence: Curated
Sort ranked list: Descending (checking the order of your rank)
Allow one external intermediate in the subnetwork: Yes
Submit the job: press the launch button