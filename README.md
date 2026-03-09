
# Analyse de l'Accès à l'Énergie à l'Échelle Mondiale

**Master 2 TIDE — Traitement de l'Information et Data-Science en Entreprise**  
Université Paris 1 Panthéon-Sorbonne — Année universitaire 2025/2026
**Date :** 8 mars 2026

---

## Contexte

L'accès à l'énergie constitue un enjeu majeur pour le développement des pays et la qualité de vie de leurs habitants. Ce projet s'intéresse à la classification des pays selon leur niveau d'accès à l'énergie, en s'appuyant sur des indicateurs énergétiques, économiques et géographiques issus de la base de données `global-data-on-sustainable-energy.csv`.

L'analyse se décompose en deux grandes parties. La première repose sur une approche non supervisée par Spectral Clustering, appliquée aux données de l'année 2014, afin d'identifier des profils énergétiques homogènes entre pays. La seconde met en place une classification supervisée pour prédire la catégorie d'accès à l'énergie d'un pays, à l'aide de trois algorithmes de boosting : AdaBoost, XGBoost et Gradient Boosting.

Ce projet s'inscrit dans le cadre du cours d'analyse de données en grande dimension du Master 2 TIDE.

---

## Structure du projet

```
.
├── data/
│   └── raw/
│       └── global-data-on-sustainable-energy.csv
├── code_final.ipynb
└── README.md
```

---

## Données

Le jeu de données brut contient des informations sur des pays sur plusieurs années, avec 21 variables couvrant les dimensions énergétique, économique et géographique. L'analyse est restreinte à la **période 2011–2016** pour limiter les problèmes de valeurs manquantes.

La présence de valeurs manquantes est l'une des principales contraintes du projet. Elles sont concentrées sur certaines variables et souvent consécutives sur plusieurs années pour un même pays, ce qui rend toute imputation difficile et peu fiable. Une imputation par médiane n'est pas adaptée compte tenu de la très grande hétérogénéité entre pays. Le parti pris a donc été de **supprimer les pays présentant des valeurs manquantes**, ce qui ramène l'analyse à **151 pays** et **906 observations**.

### Variables retenues

| Variable | Description |
|---|---|
| Access to electricity (% of population) | Part de la population ayant accès à l'électricité |
| Access to clean fuels for cooking | Part de la population ayant accès à des combustibles propres pour la cuisine |
| Renewable energy share (%) | Part des énergies renouvelables dans la consommation finale |
| Low-carbon electricity (%) | Part de l'électricité produite à partir de sources bas carbone |
| Primary energy consumption per capita (kWh/person) | Consommation d'énergie primaire par habitant |
| Energy intensity (MJ/$2017 PPP GDP) | Intensité énergétique, indicateur d'efficacité |
| GDP per capita | PIB par habitant |
| Distance to Equator | Distance à l'équateur (dérivée de la latitude, en km) |

### Variable cible

Une variable catégorielle `access_category` est construite à partir du minimum entre l'accès à l'électricité et l'accès aux combustibles propres pour la cuisine :

| Catégorie | Règle |
|---|---|
| **Universal** | `min(électricité, cuisine) >= 95 %` |
| **VeryLow** | `min(électricité, cuisine) < 50 %` |
| **High** | sinon |

La distribution sur les 906 observations est la suivante : 334 observations *VeryLow*, 214 *High* et 358 *Universal*. La classe *High* est la plus difficile à prédire car elle correspond à une situation intermédiaire entre les deux autres.

---

## Notebook

### `code_final1.ipynb`

Le notebook couvre l'intégralité de la démarche, de l'exploration des données jusqu'à la comparaison finale des modèles.

**Exploration des données**

L'analyse exploratoire montre que l'accès à l'énergie est fortement corrélé au niveau de développement économique. Le PIB par habitant et la consommation d'énergie par habitant affichent tous les deux un coefficient de Spearman de 0,92 avec le score d'accès. La distance à l'équateur est également associée positivement (0,61), confirmant que les pays les plus éloignés de l'équateur ont en général un meilleur accès à l'énergie. À l'inverse, une forte part d'énergies renouvelables est associée à un score d'accès plus faible (–0,71), souvent liée à des pays sans industrie lourde utilisant des ressources naturelles locales.

L'évolution annuelle du score moyen entre 2011 et 2016 montre une progression régulière, de 71,1 % à 74,4 %, suggérant une amélioration globale mais progressive.

**Spectral Clustering (données 2014)**

Le clustering spectral est appliqué sur les 151 pays disponibles pour l'année 2014. Une première approche par graphe de voisinage à rayon révèle un grand nombre de valeurs propres nulles (jusqu'au 26e indice), ce qui traduit la présence de nombreuses composantes connexes isolées. Cette structure rend les résultats du K-means sur cet espace spectral peu exploitables, avec une concentration massive dans un seul cluster.

Une approche par plus proches voisins (k-NN) donne des résultats plus cohérents, avec 4 clusters équilibrés : les clusters 0, 1 et 3 contiennent chacun environ 40 observations, et le cluster 2 en compte 28. Les profils obtenus sont interprétables :

- **Cluster 0** : pays en développement, à faible revenu (PIB médian de 5 755), proches de l'équateur, avec un mix énergétique encore largement carboné. Ce groupe comprend notamment des pays d'Afrique subsaharienne.
- **Cluster 1** : pays à faible PIB par habitant mais avec une part élevée d'énergies renouvelables (70 %) et d'électricité bas carbone (70 %). Ces pays s'appuient fortement sur leurs ressources naturelles locales.
- **Cluster 2** : pays riches et très énergivores, avec la consommation d'énergie primaire par habitant la plus élevée (79 296 kWh) et le PIB par habitant le plus fort (53 700). Ce groupe correspond à des pays occidentaux développés en cours de transition énergétique.
- **Cluster 3** : pays intermédiaires à revenu modéré (PIB médian de 11 623), plus éloignés de l'équateur, avec un profil de transition entre développement et industrialisation avancée.

**ACP**

L'ACP est appliquée sur les 906 observations et 6 variables. Les trois premières composantes conservent 88,3 % de la variance totale (PC1 : 51 %, PC2 : 20,9 %, PC3 : 16,4 %). PC1 oppose les pays riches et gros consommateurs d'énergie aux pays à forte part de renouvelables. PC2 capture principalement les différences dans le type d'électricité produite (bas carbone vs fossile). PC3 est liée à l'intensité énergétique et reflète les écarts d'efficacité entre pays. Le biplot PC1–PC2 montre une séparation nette des catégories d'accès à l'énergie, confirmant que les variables retenues sont pertinentes pour la classification.

---

## Méthodologie de modélisation

**Split train / test par pays**

Le découpage est réalisé avec un `GroupShuffleSplit` en regroupant les observations par pays : 120 pays en train (720 observations) et 31 pays en test (186 observations). Aucun pays n'est présent dans les deux ensembles, ce qui oblige les modèles à généraliser à des pays non vus pendant l'apprentissage.

**Validation croisée**

Pour chaque modèle, une validation croisée `GroupKFold` à 5 plis est réalisée sur l'ensemble d'entraînement, en regroupant les données par pays.

**Pipeline**

Chaque modèle est encapsulé dans un pipeline scikit-learn incluant une standardisation (`StandardScaler`) suivie du classifieur. Les trois algorithmes testés sont AdaBoost, XGBoost et Gradient Boosting.

---

## Résultats

### Performances sur le test

| Modèle | Accuracy | Classe High — F1 | Classe Universal — F1 | Classe VeryLow — F1 |
|---|---|---|---|---|
| **AdaBoost** | **0,87** | 0,72 | 0,90 | 0,92 |
| XGBoost | 0,84 | 0,69 | 0,89 | 0,89 |
| Gradient Boosting | 0,82 | 0,64 | 0,89 | 0,86 |

### Comparaison en validation croisée (GroupKFold, 5 plis)

| Modèle | Moyenne | Écart-type |
|---|---|---|
| AdaBoost | 0,790 | 0,071 |
| XGBoost | 0,794 | 0,052 |
| **Gradient Boosting** | **0,811** | 0,062 |

AdaBoost obtient la meilleure précision sur le test (87 %), mais Gradient Boosting est le meilleur en validation croisée (81,1 %). Les trois modèles s'accordent sur le fait que la classe *High* est la plus difficile à prédire, car elle correspond à une situation énergétique intermédiaire sans signal aussi net que les deux autres classes.

Les variables les plus importantes sont cohérentes entre les modèles : le PIB par habitant et la consommation d'énergie par habitant dominent nettement, en ligne avec les résultats de l'ACP et de l'exploration.

### Erreurs communes aux trois modèles

Les trois modèles se trompent simultanément sur 16 observations. Deux cas récurrents ressortent. D'abord, plusieurs pays réellement *Universal* sont classés *High* (Belarus 2015, Brésil 2013–2016, Irak 2012–2013, Malaisie 2014–2016) : pour le Brésil, le minimum d'accès est juste au-dessus du seuil de 95 %, ce qui rend l'erreur compréhensible ; pour les autres, le profil global du pays ressemble davantage à *High* malgré des valeurs confortables. Ensuite, les Fidji sont classées *VeryLow* par la règle (minimum d'accès inférieur à 50 %) mais les trois modèles les prédisent systématiquement *High*, ce qui est cohérent avec un score d'accès moyen plus élevé (61,7 à 69,5 %).

---

## Limites

L'analyse est restreinte à 151 pays sur la période 2011–2016, en raison des valeurs manquantes qui n'ont pas pu être imputées de façon fiable. Cette restriction limite la robustesse temporelle des modèles et exclut certains pays pour lesquels des données partielles auraient pu être exploitées avec une stratégie d'imputation plus avancée. L'ajout de variables contextuelles supplémentaires (stabilité politique, infrastructure, données climatiques) pourrait améliorer la précision des modèles, notamment sur la classe *High* qui reste la plus ambiguë.

---

## Environnement

Le projet utilise **Python 3.12**. L'environnement conda peut être reproduit avec le fichier `environment.yml` fourni :

```bash
conda env create -f environment.yml
conda activate innhotels
```

Dépendances principales :

```
pandas
numpy
matplotlib
seaborn
scikit-learn
scipy
plotly
scikit-optimize
xgboost
```