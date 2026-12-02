# Data Challenge II : Exacerbations de l'asthme

Prédiction des exacerbations de l'asthme dans l'année suivant le début du traitement,
puis génération de données synthétiques préservant la confidentialité des patients.


Données : 14 575 patients asthmatiques (`trainDataDC2.csv.gz`, non inclus, voir
[`data/README.md`](data/README.md)). Cible : `post_index_exacerbations365`, le nombre
d'exacerbations sur 365 jours. 88,6 % des patients n'en font aucune.

## Contenu du dépôt

```
.
├── partie1_classification_knn.ipynb     # Partie 1 : exacerbation oui/non (KNN)
├── partie2_regression_poisson.ipynb     # Partie 2 : nombre d'exacerbations (Poisson)
├── partie3_donnees_synthetiques.ipynb   # Partie 3 : données synthétiques (avatars)
├── figures/
├── data/README.md
└── requirements.txt
```

## Partie 1 : classification (KNN)

Objectif : prédire si un patient fera **au moins une exacerbation** (cible binarisée).

- Découpage train / validation / test (64 / 16 / 20 %, stratifié).
- Rééquilibrage des classes par sur-échantillonnage des malades dans le train uniquement.
- Pipeline scikit-learn : imputation (médiane / mode), `StandardScaler`, `OneHotEncoder`,
  `SelectKBest(k=10)`, puis `KNeighborsClassifier(n_neighbors=75)`.
- Seuil de décision choisi sur la validation pour maximiser le F1.

| Métrique (test) | Valeur |
|---|---|
| Seuil retenu | 0,52 |
| F1-score | 0,202 |
| Précision | 0,128 |

Sortie : `predictions.csv` (`patid`, `prediction` ∈ {0, 1}).

## Partie 2 : régression de comptage (Poisson)

Objectif : prédire le **nombre** d'exacerbations, en entiers naturels. Métrique : déviance de Poisson.

![Distribution de la cible](figures/distribution_exacerbations.png)

La cible présente une forte inflation de zéros (88,6 %) et une sur-dispersion (Var/Moy = 2,33).

- Pipeline : imputation, `StandardScaler`, `OneHotEncoder`, puis
  `HistGradientBoostingRegressor(loss='poisson')`.
- Comparaison avec un `DummyRegressor` (moyenne) en holdout et en validation croisée à 5 plis.
- Conversion en entiers : seuil placé au percentile 88,6 des prédictions, pour conserver la
  proportion de zéros observée.

| Déviance de Poisson (CV-5) | Moyenne ± écart-type |
|---|---|
| Dummy (baseline) | 0,8330 ± 0,0654 |
| HistGBR Poisson | 0,8287 ± 0,0605 |

![Validation croisée](figures/cv5_comparaison.png)

Sortie : `predictions_partie2.csv` (`patid`, `prediction` entier).

## Partie 3 : données synthétiques

Objectif : générer un jeu de données artificiel proche du réel, sans permettre de retrouver
les patients.

Méthode « avatars » :
1. Imputation `KNNImputer` et standardisation.
2. Projection par ACP (90 % de variance conservée).
3. Pour chaque patient, interpolation aléatoire vers l'un de ses k = 5 plus proches voisins,
   puis ajout d'un bruit gaussien (10 % de l'écart-type).
4. Retour à l'espace d'origine, puis arrondi et bornage des variables binaires et entières.

| Critère | Valeur | Interprétation |
|---|---|---|
| Distance de Wasserstein normalisée | 0,0794 | distributions bien préservées |
| MAE des corrélations | 0,0248 | relations entre variables préservées |
| DCR (distance au plus proche réel) | 0,8320 | pas de copie des patients réels |

Sortie : `syntheticDataDC2_optimized.csv`.

## Consulter les notebooks

Les notebooks sont enregistrés avec leurs résultats : les tableaux, les graphiques et les scores
s'affichent directement sur GitHub, sans rien exécuter.

Les données du Data Challenge ne sont pas partagées dans ce dépôt (voir
[`data/README.md`](data/README.md)), donc les notebooks ne peuvent pas être réexécutés tels quels.
Ils ont été exécutés sur Google Colab. Les bibliothèques utilisées sont listées dans
[`requirements.txt`](requirements.txt).
