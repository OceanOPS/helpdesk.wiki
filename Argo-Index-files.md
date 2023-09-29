# Argo files
## Index files
Argo data management produces several index files easy to read by users. In this section we are reviewing the uses of the several indexes files by OceanOPS.

### ar_index_global_prof.txt
File can be found here: https://data-argo.ifremer.fr/ar_index_global_prof.txt

### Synthetic profil
File can be found here: https://data-argo.ifremer.fr/argo_synthetic-profile_detailled_index.txt
OceanOPS extract from the synthetic profile the "parameter_data_mode" and the "parameter_quality" to plot data quality charts.

### Argo_profile_detailed_index.txt
The file is available here: https://data-argo.ifremer.fr/etc/argo_profile_detailled_index.txt
This file is used to compute timeliness by comparing "observation date" to "GDAC date creation".
This file is also used to compute data quality charts by loading "ad_psal_adjustment_mean", "ad_psal_adjustment_deviation".

### Argo_bio-profile_index.txt
This file is available here: https://data-argo.ifremer.fr/argo_bio-profile_index.txt
This file display information for any Argo BGC float. Note that "parameter_data_mode" is also available here.

## Profile file
Profile files produce by each DAC can be found here: https://data-argo.ifremer.fr/dac/
* R* files are Core Real Time files
* D* files are Core delayed time files
* BR* files are Bio profile files real time.
* BD* files are Bio profile files in delayed time.

OceanOPS does not use the data file. OceanOPS only use the index file pointing to the data files.