When the user performs a data processing involving statistical methods (e.g. a differential analysis) DIMet generates tables that are explained in this section, both for the univariate and the bi-variate analyses.

## Output table of the DIMet univariate analyses

DIMet computes the user defined analysis and generates tabular delimited files that have standardized columns. The *name of each file* contains:

- The type of quantification:
  - (metabolite) total abundance
  - mean enrichment
  - isotopologue proportions
  - isotopologues
- The compartment 
- The groups that were compared if a differential pairwise analysis was performed.
- The time points that were compared when time course analysis was performed. 
- The DIMet’s abbreviation of the statistical test that was applied.

Example of a file name of the results comparing ‘*drug 0h’* against ‘*vehicle 0h’* groups:

`Abundances--cell–drug-0h-vehicle-0h-ranksum.csv`

To make reference to the tabular file we will use from here the word *table*, which is more intuitive. The **Supplementary table 2** explains the column names of an output table and its content. 

Supplementary table 2. Columns of the output table of the univariate analyses 

| Column name              | Description/Interpretation                                                                                                                                                                                                                                                                                           |
|--------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| log2FC                   |   log-transformed fold changes*, with base 2.   log2FC close to zero means no effect.   log2FC < 0 (negative values) means that the exposed group values decreased compared to the baseline samples.   log2FC >0 (positive values)  means that the exposed group values increased compared to the baseline samples.  |
| pvalue                   | computed by the statistical test, is the probability of  getting results as extreme as the one that is observed for the current  comparison. Do not interpret this value directly if you have performed  multiple tests, see ‘padj’.                                                                                 |
| padj                     | adjusted p-values obtained by the chosen (or default**)  multiple correction method. The closest to zero (0) the observation is  really extreme, so is interpreted as significant.                                                                                                                                   |
| distance_over_span       | the normalized distance between the intervals of the two groups (details in the text body).                                                                                                                                                                                                   |
| FC                       |   fold changes* between geometric means, computed by DIMet.    FC close to 1 means no effect.   FC << 1 means that the exposed group values decreased compared to the baseline samples.   FC >> 1 (large values) means that the exposed group values increased compared to the baseline samples.                     |
| count_nan_samples_group1 | Number of values missing in the treated group.                                                                                                                                                                                                                                                                       |
| count_nan_samples_group2 | Number of values missing in the control group.                                                                                                                                                                                                                                                                       |
| distance                 | Numerator in the distance_over_span ratio.                                                                                                                                                                                                                                                                           |
| span_allsamples          | Denominator in the distance_over_span ratio.                                                                                                                                                                                                                                                                         |
| compartment              | Extracellular, cellular, or specific subcellular compartment.                                                                                                                                                                                                                                                        |
| gmean_1                  | geometric mean of the treated (or exposed) group, computed by DIMet                                                                                                                                                                                                                                                  |
| gmean_2                  | geometric mean of the control (or baseline) group, computed by DIMet   

\*Both FC and log2FC reflect the effect size.

\*\*Benjamini-Hochberg is the method for multiple test correction set in DIMet by default.

In the Supplementary table 2 most of the concepts are familiar to the reader with exception of the ‘distance\_over\_span’ metric which will be explained below.

***The “distance\_over\_span”***  

The “distance\_over\_span” (d/s) is a simple but informative metric computed by DIMet. On one hand, when a significant adjusted  p-value is obtained,  d/s complements the insight about the discovery. On the other hand, d/s helps to understand why an apparent difference (e.g. from the visualization) resulted as not being significant. In the following lines we explain the logic behind it and its interpretation.

When comparing two groups, the extreme values of both groups all together form a span (s). Then the distance (d) is computed as the difference between the maximal value of the group having the minimal value of the span, and the minimal value of the group having the maximal value of the span. Finally, the ratio d/s is the “distance\_over\_span” reported in the output table. This metric takes values ranging from -1 to 1.

The  distance\_over\_span **must be  interpreted  alongside the adjusted p-values and the fold changes**. A distance\_over\_span = -1 means completely overlapping intervals (no difference, groups are the same).  A distance\_over\_span = 1 means completely separated intervals, i.e. highly reproducible and potentially significant difference, so the closer to 1 the better. The metric is sensitive to outliers, if these are present, careful interpretation is required. 

***Notes about the output table of the univariate analyses***

- As a first step of any of the univariate analyses, DIMet computes the reduction of the array of values. This reduction consists of the division of the whole array of values (all groups together) by its standard deviation. This is a robust method to make the values comparable, controlling the overdispersion.  Such values are displayed in the output table: the columns have the names of the samples. These columns are not included in the Supplementary table 2, because they vary depending on the sample names provided by the user. 
- In the multi-group analysis, the output table only contains the statistic and p-value of the Kruskall-Wallis test.


|<p>In all modes of univariate analysis (time-course, multigroup or pairwise), </p><p>the significance is informed by the adjusted p-value (padj)</p>|
| :-: |



## Output table of the DIMet bi-variate analyses

The output table of the bi-variate analysis, performed with via Pearson’s correlation test, contains the following columns:

- metabolite
- correlation\_coefficient
- pvalue
- padj

The correlation\_coefficient is a float between -1 and 1. Values close to -1 mean that the two variables (e.g. control and treatment) are inversely correlated (one increments and the other decreases). Values close to 1 mean that the two variables are positively correlated (both increment (or both decrease)), i.e. that the two variables are similar. Values close to zero (0) mean that the two variables are not correlated.


|In all the tables generated by the bivariate analysis, the significance is informed by the adjusted p-value (padj)|
| :-: |