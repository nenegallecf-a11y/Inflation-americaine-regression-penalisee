# Les déterminants de l'inflation américaine : une approche par régressions pénalisées

Néné Gallé Ly, Master 2 Économétrie Appliquée (ECAP), IAE Nantes, Nantes Université

## Présentation

Ce projet identifie, parmi 111 séries macroéconomiques mensuelles de la base FRED-MD, celles qui accompagnent les variations de l'inflation américaine entre janvier 1990 et juin 2026 (438 observations).

La variable expliquée est la différence seconde du logarithme de l'indice des prix à la consommation (CPIAUCSL, code de transformation 6 de McCracken et Ng). Elle mesure la variation mensuelle du taux d'inflation : une valeur positive indique une accélération, une valeur négative un ralentissement.

Face à un grand nombre de variables fortement corrélées, les moindres carrés ordinaires (MCO) surajustent. Six estimateurs pénalisés sont donc comparés, avec une validation croisée à 10 blocs et la règle de l'erreur-type (`lambda.1se`) pour privilégier la parcimonie.

## Résultats principaux

| | Ridge | Lasso | EN fixé | EN grille | SCAD | Lasso adaptatif | MCO |
|---|---|---|---|---|---|---|---|
| Variables retenues | 111 | 3 | 3 | 3 | 2 | 2 | 111 |
| CV MSE | 0,637 | 0,548 | 0,549 | 0,568 | 0,555 | 0,557 | 1,554 |
| R² (dans l'échantillon) | 0,448 | 0,465 | 0,460 | 0,444 | 0,446 | 0,460 | 0,682 |

- Les MCO ont le R² le plus élevé mais la pire erreur de validation croisée (1,554, supérieure à la variance de la variable expliquée) : c'est un surajustement.
- Toutes les méthodes de sélection retiennent le même noyau : les indices de prix à la production (PPI), d'abord celui des biens intermédiaires, puis celui des biens finis.
- Le modèle retenu est le Lasso : CV MSE de 0,548, soit environ 45 % de réduction de l'erreur par rapport au modèle sans variable explicative.
- Ces résultats sont cohérents avec une transmission des coûts de production aux prix à la consommation. Ils décrivent une association contemporaine, pas une relation causale.

## Données

- Source : base FRED-MD (McCracken et Ng, 2016), version 2026-08, disponible sur https://research.stlouisfed.org/econ/mccracken/fred-databases/
- Période retenue : 1990M1 à 2026M6, soit 438 observations mensuelles.
- Traitements appliqués :
  1. application des codes de transformation (`tcodes`) à toutes les séries ;
  2. retrait de 13 variables de prix à la consommation (sous-indices de l'IPC, indice PCE et prix de la consommation en biens durables, non durables et services), qui sont des composantes ou des quasi-doublons de la variable expliquée ;
  3. retrait de la série commandes de biens de consommation (26 valeurs manquantes) ;
  4. imputation des 30 valeurs manquantes restantes par lissage de Kalman (`imputeTS::na_kalman`, modèle `StructTS`).
- Base finale : 438 observations, 111 variables explicatives, variables centrées et réduites pour l'estimation.

## Méthodes

- Ridge, Lasso, Elastic-Net (α = 0,5 fixé, puis α choisi sur une grille de 0,1 à 0,9) et Lasso adaptatif : package `glmnet`.
- SCAD (a = 3,7) : package `ncvreg`.
- Lasso adaptatif : poids issus du Ridge, γ = 0,5.
- Choix de λ : validation croisée à 10 blocs, règle `lambda.1se`, graine fixée à 1.
- Détection des valeurs atypiques : package `tsoutliers` (aucune valeur détectée).

## Structure du dépôt

À adapter aux noms réels des fichiers.

```
.
├── README.md
├── data/
│   └── fred_md_2026-08.csv
├── R/
│   ├── 01_preparation.R
│   ├── 02_descriptif.R
│   ├── 03_penalisees.R
│   └── 04_comparaison.R
├── figures/
└── rapport/
    └── Ly_Determinants_inflation_americaine.pdf
```

## Reproduire l'analyse

Packages R nécessaires :

```r
install.packages(c("glmnet", "ncvreg", "imputeTS", "tsoutliers", "tidyverse", "corrplot"))
```

Ordre d'exécution :

```r
source("R/01_preparation.R")
source("R/02_descriptif.R")
source("R/03_penalisees.R")
source("R/04_comparaison.R")
```

Fixer `set.seed(1)` avant chaque validation croisée pour retrouver les valeurs du rapport.

## Limites

- Association contemporaine, non causale : les PPI et l'IPC réagissent aux mêmes chocs, notamment énergétiques.
- Les coefficients pénalisés sont biaisés vers zéro, et l'inférence classique n'est pas valide après sélection de variables.
- La validation croisée aléatoire ignore la dépendance temporelle ; une validation à fenêtre glissante serait plus exigeante.
- Un seul jeu de coefficients est estimé sur une période qui couvre plusieurs régimes d'inflation.

## Référence principale

McCracken, M. W. et Ng, S. (2016). FRED-MD: A monthly database for macroeconomic research. *Journal of Business & Economic Statistics*, 34(4), 574-589.

## Contact

Néné Gallé Ly : https://github.com/nenegallecf-a11y
