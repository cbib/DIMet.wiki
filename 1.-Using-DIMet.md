
# Using DIMet 

DIMet runs in the command line environment. 

### Using DIMet with provided datasets

To **test the use of DIMet**, we provide datasets, configuration and bash scripts corresponding to the results presented in the manuscript "DIMet: An open-source tool for Differential analysis of Isotope-labeled targeted Metabolomics data" by J. Galvis *et al*. 
are available at [Zenodo (manuscript_data)](https://sandbox.zenodo.org/record/1234735):

 - Download and uncompress the file `datasets_manuscript_DIMet.zip`.    
    
    <details>
     
    <summary>Whole structure of the downloaded folder <sub><sup>(click to show/hide)</sup></sub>
    </summary>
    
    ```
    datasets_manuscript_DIMet
    ├── config
    │   ├── analysis
    │   │   ├── abundance_plot_Cycloserine.yaml
    │   │   ├── abundance_plot_LDHAB-Control.yaml
    │   │   ├── dataset
    │   │   │   ├── Cycloserine_data.yaml
    │   │   │   ├── LDHAB-Control_data_integrate.yaml
    │   │   │   └── LDHAB-Control_data.yaml
    │   │   ├── differential_analysis_pairwise_LDHAB-Control.yaml
    │   │   ├── enrichment_lineplot_Cycloserine.yaml
    │   │   ├── isotopologues_plot_Cycloserine.yaml
    │   │   ├── isotopologues_plot_LDHAB-Control.yaml
    │   │   ├── metabologram_abundance_LDHAB-Control.yaml
    │   │   ├── metabologram_enrichment_LDHAB-Control.yaml
    │   │   ├── pca_plot_LDHAB-Control.yaml
    │   │   ├── pca_tables_Cycloserine.yaml
    │   │   └── timecourse_analysis_Cycloserine.yaml
    │   ├── general_config_abundance_plot_Cycloserine.yaml
    │   ├── general_config_abundance_plot_LDHAB-Control.yaml
    │   ├── general_config_differential_analysis_LDHAB-Control.yaml
    │   ├── general_config_enrichment_lineplot_Cycloserine.yaml
    │   ├── general_config_isotopologues_plot_Cycloserine.yaml
    │   ├── general_config_isotopologues_plot_LDHAB-Control.yaml
    │   ├── general_config_metabologram_abundance_LDHAB-Control.yaml
    │   ├── general_config_metabologram_enrichment_LDHAB-Control.yaml
    │   ├── general_config_pca_plot_LDHAB-Control.yaml
    │   ├── general_config_pca_tables_Cycloserine.yaml
    │   └── general_config_timecourse_analysis_Cycloserine.yaml
    ├── data
    │   ├── Cycloserine_data
    │   │   └── raw
    │   │       ├── CorrectedIsotopologues.csv
    │   │       ├── FracContribution_C.csv
    │   │       ├── metadata_cycloser.csv
    │   │       └── rawAbundances.csv
    │   └── LDHAB-Control_data
    │       ├── integration_files
    │       │   ├── DEG_Control_LDHAB.csv
    │       │   ├── pathways_kegg_metabolites.csv
    │       │   ├── pathways_kegg_transcripts.csv
    │       │   └── readme.txt
    │       └── raw
    │           ├── AbundanceCorrected.csv
    │           ├── IsotopologuesAbs.csv
    │           ├── IsotopologuesProp.csv
    │           ├── MeanEnrichment13C.csv
    │           └── metadata_endo_ldh.csv
    ├── run_Cycloserine_timeseries.sh
    └── run_LDHAB-Control.sh
    ```
    
    </details>
    
* Make sure you have activated your virtual environment. In the `datasets_manuscript_DIMet` folder you have two `.sh` files: `run_LDHAB-Control.sh` and `run_Cycloserine_timeseries.sh`; Make them executable:
  ```
  chmod a+x *.sh
  ```
* and finally run:
  ```
  ./run_LDHAB-Control.sh
  ./run_Cycloserine_timeseries.sh
  ```


## Available analyses

- _pca_analysis_ computes the PCA and outputs tables with principal components and explained variances
- _pca_plot_ generates classical PCA plots
- _abundance_plot_ plots with bars of total metabolite abundances
- _mean_enrichment_line_plot_ generates lineplots of mean enrichment
- _isotopologue_proportions_plot_ generates stacked bars of isotopologue proportions
- _differential_analysis_ runs differential analysis and computes the corresponding statistics
- _multi_group_comparison_ same as differential analysis before, but for > 2 groups
- _time_course_analysis_ runs differential analysis for time-course experiments in pairwise fashion for consecutive time points
- _metabologram_integration_ pathway-based integration between *labeled targeted metabolomic* and *trascriptomic* data, resulting in metabologram plots

All the analyses must be in a structure that is explained in the section [Organising your data for the analysis](#organising-your-data-for-the-analysis).
Once the structure is ready, the generic command for running each analysis is:

```commandline
python -m dimet -cd config -cn GENERAL_CONFIGURATION_FILENAME
```