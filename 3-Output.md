When the user performs a data processing involving statistical methods (e.g. a differential analysis) DIMet generates tables that are explained in this section, both for the univariate and the bi-variate analyses.

## Output table of the DIMet univariate analyses

DIMet computes the user defined analysis and generates tabular delimited files that have standardized columns:


| Column name              | Description/Interpretation                                                  |
|--------------------------|-----------------------------------------------------------------------------|
| log2FC                   | log-transformed fold changes base 2.                                        |
| pvalue                   | computed by the chosen statistical test                                     |
| padj                     | adjusted p-values obtained by the chosen multiple correction method.        |
| distance_over_span       | the normalized distance between the intervals of the two groups (see below) |
| FC                       | fold changes* between geometric means                                       |
| count_nan_samples_group1 | number of values missing in group 1 of samples.                             |
| count_nan_samples_group2 | number of values missing in group 2 of samples.                             |
| distance                 | numerator in the distance_over_span ratio                                   |
| span_allsamples          | denominator in the distance_over_span ratio                                 |
| compartment              | extracellular, cellular, or specific subcellular compartment                |
| gmean_1                  | geometric mean of values from samples in group 1                            |
| gmean_2                  | geometric mean of the values from samples in group 2                        |


_Note_: the multi-group comparison only generates the _statistic_, _pvalue_ and _padj_ columns. 


## Output table of the DIMet bi-variate analyses

The output table of the bi-variate analysis, performed with via Pearson’s correlation test, contains the following columns:

| Column name             | Description/Interpretation                                                                                                           |
|-------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| correlation_coefficient | The correlation_coefficient is a value between -1 and 1                                                                              |
| pvalue                  | Computed by the correlation test                                                                                                     |
| padj                    | The adjusted p-values obtained by the chosen multiple correction method                                                              |
| gmean_arr_1             | For each metabolite, the array of the geometric means that correspond to the first variable (first condition or first time-point)    |
| gmean_arr_2             | For each metabolite, the array of the geometric means that correspond to the second variable (second condition or second time-point) |

The correlation\_coefficient is a float between -1 and 1. Please read [here](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.pearsonr.html) for more information.


--------------------


<details>     
   <summary>Output file name specifics<sub><sup>(click to show/hide)</sup></sub>
   </summary>
 The name of each file is the string formed by the following strings:

- Input file name 
- Compartment abbreviation
- Groups that were compared if a differential pairwise analysis was performed.
- Time points that were compared when time course analysis was performed. 
- DIMet’s abbreviation of the statistical test that was applied.

Example of a file name of the results of a pair-wise differential analysis comparing ‘*drug 0h’* against ‘*vehicle 0h’* groups `Abundances--cell–drug-0h-vehicle-0h-ranksum.csv`

</details>

*Note*

> In all the output files of the bivariate and univariate analyses, the significance is informed by the **adjusted p-value** (_padj_)|
