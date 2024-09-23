DIMet: Differential analysis of Isotope-labeled targeted Metabolomics data
===

<img src="img/logo_opt_4_big.png" alt="drawing" width="160"/>


# Presentation

DIMet is a bioinformatics pipeline for **differential and time-course analysis of targeted isotope-labeled metabolomics data**.



<img src="https://github.com/cbib/DIMet/blob/6fa418f7a7f212942c9116e1e337068b1b258c01/img/suppl_fig_1-light300.png" alt="functionalities" width="950"/>

<sup>DIMet functionalities (Galvis J., <i>et al. Bioinformatics</i>, 2024). DIMet's automatic metabologram (right) can be projected onto a network using external tools such as Inkscape.</sup>

DIMet supports the differential analysis of targeted tracer metabolomics data, which is offered in four modes:
* pairwise differential analysis, 
* time-course, 
* multigroup analysis, or
* entire labeling profiles comparison (bi-variate analysis)

To do so, DIMet accepts three types of measures: a) isotopologues’ quantifications, b) fractional contributions (also known as mean enrichment), c) full metabolites’ abundances. 

Moreover, DIMet offers a **pathway-based omics integration** between Transcriptomics and Isotope-labeled targeted Metabolomics, using  **Metabolograms**.

This **Wiki** provides instructions and examples for configuring and running DIMet in command line. It assumes that you have already installed DIMet as it is explained in the [README](https://github.com/cbib/DIMet). 

To use our new **DIMet Galaxy**, please visit  [[4 Using DIMet Galaxy | 4 Using DIMet Galaxy]]

_Note_: Regarding the **input formats** and normalizations, visit our complementary tool TraceGroomer (https://github.com/cbib/TraceGroomer/wiki). TraceGroomer is also available in Galaxy.

> [!IMPORTANT]
> When using DIMet, please cite:
> 
> Galvis J, Guyon J, Dartigues B, Hecht H, Grüning B, Specque F,  Soueidan H, Karkar S,  Daubon T, Nikolski M. DIMet: An open-source tool for Differential analysis of targeted Isotope-labeled Metabolomics data. _Bioinformatics_ 2024; btae282. [https://doi.org/10.1093/bioinformatics/btae282](https://doi.org/10.1093/bioinformatics/btae282)

This documentation is divided into the following sections (click on each section name to expand the content):


- [[1 Using DIMet in the command line | 1 Using DIMet in the command line]]

  - [[1.1 Using DIMet | 1-Using-DIMet-in-the-command-line#11-using-dimet]]     

    - [[1.1.1 Using DIMet with provided datasets | 1 Using DIMet in the command line#111-using-dimet-with-provided-datasets]]

    - [[1.1.2 Available analyses | 1 Using DIMet in the command line#112-available-analyses]]

  - [[1.2 Organising your data for the analysis | 1.2 Organising your data for the analysis]]

    - [[1.2.1 Data files | 1.2.1 Data files]] 

    - [[1.2.2 Configuration files | 1.2.2 Configuration files]]

- [[2 Statistical tests | 2 Statistical tests]]

- [[3 Output | 3 Output]]

- [[4 Using DIMet Galaxy | 4 Using DIMet Galaxy]]

[[Getting help | Getting help]]


-----------------------------------------------------------------------------------------------
