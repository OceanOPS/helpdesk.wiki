# Argo files
## Index files
Argo data management produces several index files easy to read by users. In this section we are reviewing the uses of the several indexes files by OceanOPS.
### ar_index_global_prof
File can be found here: https://data-argo.ifremer.fr/ar_index_global_prof.txt
OceanOPS use it to 
## Profile file
* R* files are Core Real Time files
* D* files are Core delayed time files
* BR* files are Bio profile files real time.
* BD* files are Bio profile files in delayed time.

    Il y a aussi des fichiers S* (synthetic) qui regroupent toutes les variables (T, S, Oxygen, pH, …) par profil. Comme toutes les variables ne sont pas mesurées à la même profondeur et pour ne pas avoir des matrices pleines de vides, ce sont souvent des valeurs « moyennées ». 