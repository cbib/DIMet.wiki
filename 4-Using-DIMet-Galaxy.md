## DIMet is available in Galaxy !

DIMet is available in Galaxy Europe, visit us in https://usegalaxy.eu/

_New_: DIMet is now also available in Workflow4Metabolomics (W4M) at https://workflow4metabolomics.usegalaxy.fr/. 
All the instructions are the same for both Europe and W4M instances of Galaxy.
 

DIMet Galaxy is composed of several modules, each one has its own user guide.
You can find each module easily by typing 'dimet' in the search bar:


<img src=https://github.com/cbib/DIMet/assets/64928561/6d1fd139-98b3-4e1e-bbf0-510d434309c6 width=300></img>


Modules for data processing:
- `dimet_pca_analysis` computes the PCA and outputs tables with principal components and explained variances  [Link](https://usegalaxy.eu/root?tool_id=dimet_pca_analysis)

- `dimet_differential_analysis` runs pair-wise (2 groups) differential analysis and computes the corresponding statistics [Link](https://usegalaxy.eu/root?tool_id=dimet_differential_analysis)
- `dimet_multi_group_comparison` same as differential analysis before, but for > 2 groups [Link](https://usegalaxy.eu/root?tool_id=dimet_multi_group_comparison)

- `dimet_timecourse_analysis` runs differential analysis for time-course experiments in pairwise fashion for consecutive time points [Link](https://usegalaxy.eu/root?tool_id=dimet_timecourse_analysis)

- `dimet_bivariate_analysis` runs the correlation test to compare MDV profiles, or the metabolite time course profiles  [Link](https://usegalaxy.eu/root?tool_id=dimet_bivariate_analysis)

Modules for visualization:

- `dimet_pca_plot` generates classical PCA plots [Link](https://usegalaxy.eu/root?tool_id=dimet_pca_plot)
- `dimet_abundance_plot` plots with bars of total metabolite abundancest, by metabolite [Link](https://usegalaxy.eu/root?tool_id=dimet_abundance_plot)
- `dimet_enrichment_plot` generates lineplots of mean enrichment, by metabolite [Link](https://usegalaxy.eu/root?tool_id=dimet_enrichment_plot)
- `dimet_isotopologues_plot` generates stacked bars of isotopologue proportions, by metabolite [Link](https://usegalaxy.eu/root?tool_id=dimet_isotopologues_plot)

Module for integration of (tracer) metabolomics and transcriptomics

- `dimet_metabologram` pathway-based integration between *labeled targeted metabolomic* and *trascriptomic* data, resulting in metabologram plots [Link](https://usegalaxy.eu/root?tool_id=dimet_metabologram)


Each module has its own documentation in the DIMet Galaxy interface. 



