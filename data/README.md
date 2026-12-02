# Données

Le fichier `trainDataDC2.csv.gz` (14 575 patients asthmatiques, 21 colonnes) n'est **pas inclus**
dans ce dépôt : ce sont des données patients fournies dans le cadre du Data Challenge.

Pour relancer les notebooks, place `trainDataDC2.csv.gz` à côté des notebooks (le chemin est lu
depuis le répertoire courant).

Variables principales : `patid`, `index_age`, `female`, `previous_asthma_drugs`,
`total_pre_index_cannisters_365`, `adherence`, comorbidités (`pneumonia`, `sinusitis`,
`acute_bronchitis`, `acute_laryngitis`, `upper_respiratory_infection`, `gerd`, `rhinitis`),
coûts pré-index (`total_pre_index_charge`, `pre_asthma_charge`, `pre_asthma_pharma_charge`),
`pre_asthma_days`, `drug_s`, et la cible `post_index_exacerbations365`.
