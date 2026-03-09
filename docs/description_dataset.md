# Description du Dataset — Indicateurs d’énergie durable (2000–2020)

## Contexte

Ce jeu de données regroupe des indicateurs énergétiques, climatiques, économiques et géographiques **par pays (ou région) et par année**, sur la période **2000 à 2020**. Il permet notamment d’analyser l’accès à l’énergie (électricité + combustibles propres), la place des renouvelables, les émissions de CO₂ et les liens avec l’économie.

**Source : description du dataset que tu as fournie (texte “Uncover this dataset…” + liste “Key Features”).**

---

## Informations générales

| Élément | Valeur |
|---|---|
| Nombre d’observations | **3 649** |
| Nombre de variables | **21 colonnes** |
| Granularité | **Entity × Year** (1 ligne = un pays/région pour une année) |
| Période | **2000–2020** |
| Use case retenu | **Classification du niveau d’accès à l’énergie + profils + prédiction de catégorie** |


---

## Description des variables

> Les types proviennent de tes sorties `dtypes`.  
> Les valeurs manquantes proviennent de tes sorties `isnull().sum()`.


### Identifiants

| Variable | Type | Valeurs manquantes | Description |
|---|---:|---:|---|
| `Entity` | str | 0 | Nom du pays ou de la région |
| `Year` | int64 | 0 | Année (2000 à 2020) |

---

### Variables liées à l’accès à l’énergie (cœur du use case)

| Variable | Type | Valeurs manquantes | Description |
|---|---:|---:|---|
| `Access to electricity (% of population)` | float64 | 10 | % de population ayant accès à l’électricité |
| `Access to clean fuels for cooking` | float64 | 169 | Accès aux combustibles propres pour la cuisson *(la description initiale mentionne un % de population)* |


---

### Variables énergie (mix, capacités, consommation, intensité)

| Variable | Type | Valeurs manquantes | Description |
|---|---:|---:|---|
| `Renewable-electricity-generating-capacity-per-capita` | float64 | 931 | Capacité renouvelable installée par habitant |
| `Renewable energy share in the total final energy consumption (%)` | float64 | 194 | Part des renouvelables dans la consommation finale (%) |
| `Electricity from fossil fuels (TWh)` | float64 | 21 | Électricité produite à partir de fossiles (TWh) |
| `Electricity from nuclear (TWh)` | float64 | 126 | Électricité produite à partir du nucléaire (TWh) |
| `Electricity from renewables (TWh)` | float64 | 21 | Électricité produite à partir des renouvelables (TWh) |
| `Low-carbon electricity (% electricity)` | float64 | 42 | Part d’électricité bas-carbone (nucléaire + renouvelables) |
| `Primary energy consumption per capita (kWh/person)` | float64 | 0 | Consommation d’énergie primaire par habitant (kWh/person) |
| `Energy intensity level of primary energy (MJ/$2017 PPP GDP)` | float64 | 207 | Intensité énergétique (MJ par $ de PIB en PPA 2017) |
| `Renewables (% equivalent primary energy)` | float64 | 2 137 | Part des renouvelables (équivalent énergie primaire) |


---

### Variables environnement / économie

| Variable | Type | Valeurs manquantes | Description |
|---|---:|---:|---|
| `Value_co2_emissions_kt_by_country` | float64 | 428 | Indicateur CO₂ *(le nom suggère “kt”; je ne peux pas confirmer l’unité exacte sans dictionnaire officiel)* |
| `gdp_growth` | float64 | 317 | Croissance du PIB (annuelle, %) |
| `gdp_per_capita` | float64 | 282 | PIB par habitant |
| `Financial flows to developing countries (US $)` | float64 | 2 089 | Flux financiers vers pays en développement pour énergie propre (US$) |

**Source : “Key Features” + tes NA/dtypes.**

---

### Géographie / démographie

| Variable | Type | Valeurs manquantes | Description |
|---|---:|---:|---|
| `Land Area(Km2)` | float64 | 1 | Surface (km²) |
| `Latitude` | float64 | 1 | Latitude |
| `Longitude` | float64 | 1 | Longitude |
| `Density\n(P/Km2)` | str | 1 | Densité (pers/km²) mais stockée en texte dans tes sorties → conversion à prévoir |


---

## Valeurs manquantes (synthèse factuelle)

Colonnes les plus incomplètes (NA élevés) :
- `Renewables (% equivalent primary energy)` : **2 137 NA**
- `Financial flows to developing countries (US $)` : **2 089 NA**
- `Renewable-electricity-generating-capacity-per-capita` : **931 NA**
- `Value_co2_emissions_kt_by_country` : **428 NA**
- `gdp_growth` : **317 NA**
- `gdp_per_capita` : **282 NA**
- `Energy intensity level of primary energy (MJ/$2017 PPP GDP)` : **207 NA**
- `Renewable energy share in the total final energy consumption (%)` : **194 NA**
- `Access to clean fuels for cooking` : **169 NA**


---

# Use case retenu — Accès à l’énergie : classification + profils + prédiction

## Objectifs

1. **Classer** les pays selon leur niveau d’accès à l’énergie, en combinant :
   - `Access to electricity (% of population)`
   - `Access to clean fuels for cooking`
2. **Identifier** des profils énergétiques associés (ex. mix fossile/renouvelable, intensité énergétique, etc.)
3. **Prédire** la **catégorie d’accès** (variable cible construite) à partir des autres indicateurs


## Type de problème

- **Classification** (la cible est une **catégorie**, construite à partir des deux variables d’accès).
- **Segmentation / profils** (analyse non supervisée possible sur les indicateurs énergie : mix, intensité, renouvelables, etc.)

