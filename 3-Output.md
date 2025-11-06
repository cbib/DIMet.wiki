When the user performs a data processing involving statistical methods (e.g. a differential analysis) DIMet generates tabular files that are explained in this section, both for the univariate and the bi-variate analyses.

## Output file of the DIMet univariate analyses

DIMet computes the user defined analysis and generates tabular delimited files that have standardized columns:


| Column name              | Description/Interpretation                                                  |
|--------------------------|-----------------------------------------------------------------------------|
| log2FC                   | log-transformed fold changes base 2.                                        |
| pvalue                   | computed by the chosen statistical test                                     |
| padj                     | adjusted p-values obtained by the chosen multiple correction method.        |
| distance/span       | the normalized distance between the intervals of the two groups  |
| FC                       | fold changes between geometric means                                       |
| count_nan_samples_group1 | number of values missing in group 1 of samples.                             |
| count_nan_samples_group2 | number of values missing in group 2 of samples.                             |
| distance                 | numerator in the distance_over_span ratio                                   |
| span_allsamples          | denominator in the distance_over_span ratio                                 |
| compartment              | extracellular, cellular, or specific subcellular compartment                |
| gmean_1                  | geometric mean of values from samples in group 1                            |
| gmean_2                  | geometric mean of the values from samples in group 2                        |


_Special cases_:
* The multi-group comparison only generates the _statistic_, _pvalue_ and _padj_ columns.
* If the user selects the _Fitting of a distribution to the z-scores_ (abbreviation `disfit`) to test for the differential expression (whether in the pair-wise or time-course mode), the multiple correction method is senseless, so it is not applied. In this case the output does not report _padj_, and the significance is directly reported with the _pvalue_ column.

_Note_:
The `distance/span` (or $\frac{d}{s}$) is the measure of the distance between two intervals of values (corresponding to the compared groups), normalized by the global span of all the values. This metric takes values between -1 to 1.  Negative $\frac{d}{s}$ values indicate an overlap, which means that this variable (metabolite) can not be a biomarker to distinguish between groups. Positive $\frac{d}{s}$ values show the distance between intervals, the closer to $1$, the greater. Groups that do not overlap reflect a reproducible difference and an indication that this variable is a potential biomarker. This must be interpreted alongside the adjusted $p$-values and the Fold Changes. The $\frac{d}{s}$ is sensitive to outliers, if these are present, careful interpretation is required.



> When the $\frac{d}{s}$ of a metabolite is greater or equal to the threshold (-0.3 by default) the _padj_ (adjusted $p$-values) are not computed by DIMet, to avoid considering such metabolite as a biomarker. In such cases, the raw $p$-value is merely reported as aside information. 



## Output file of the DIMet bi-variate analyses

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
  <summary>The output file <b>name</b>  <sub><sup>(click to show/hide)</sup></sub>
  </summary>
 The name of each file of the <b>univariate</b> analysis is the string formed by:


- Input file name 
- Compartment abbreviation
- Groups that were compared (does not apply in the multi-group analysis as all groups are considered)
- Abbreviation of the statistical test that was applied.

Example: `Abundances--cell–drug-0h-vehicle-0h-ranksum.tsv` indicates a pair-wise differential analysis that compared group ‘*drug 0h’* against ‘*vehicle 0h’* group.


The name of each file of the <b>bi-variate</b> analysis includes:
- Input file name 
- Compartment abbreviation
- `MDV` if the entire MDV profiles were compared
- The groups compared:
    - the two time-points, followed by the condition, or
    - the two conditions, followed by the time point 
- the statistical test that was applied.

Example: `CorrectedIsotopologues_5--med--MDV-T2h-T0--Control-pearson.tsv` indicates that the MDV profiles were compared between time-points T2h and T0, of the Control condition, using the Pearson's test.

 </details>


--------------------


*Note*

> In all the output files of the bivariate and univariate analyses, the significance is informed by the **adjusted p-value** (_padj_)

