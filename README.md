# Qualité de données – Dataset NYC Taxi

Projet de **Qualité de données** réalisé en **M2** – Master Informatique : Données, Connaissances et Intelligences (Université Paris Cité, UFR Maths-Info, 2025-2026).

**Étudiants :** Achiahame Joseph HOULAPE, Thibhan Ponnampalam

## Objectif

Évaluer et améliorer la qualité d'un jeu de données réel sur les taxis de New York (environ 800 lignes) en suivant une démarche complète :

1. **Profiling** du dataset initial
2. **Injection d'erreurs réalistes** (valeurs manquantes, doublons, incohérences, etc.)
3. **Évaluation de la qualité** (Data Quality Assessment)
4. **Nettoyage / amélioration** des données (Data Quality Improvement)
5. **Échange inter-groupes** : évaluation du dataset corrompu d'un autre groupe (groupe 8)

La qualité est analysée sous l'angle du *fitness for use*, selon deux scénarios métier :

- **Taxi Driver** : revenus, rentabilité des courses, temps de travail
- **Taxi Passenger** : justesse du prix, cohérence du trajet, durée de la course

## Structure du dépôt

| Fichier | Description |
|---|---|
| `Data_Quality_Assessment.ipynb` | Évaluation de notre dataset corrompu (`nyc_taxi_with_errors.csv`) |
| `Data_Quality_Assessment_Groupe8.ipynb` | Évaluation du dataset corrompu du groupe 8 (`dataset_with_errors_groupe8.csv`) |
| `Data-Quality_Improvement_nyc.ipynb` | Nettoyage de notre dataset (correction des dates, validation géographique via les frontières des boroughs, etc.) |
| `Data-Quality_Improvement_groupe8.ipynb` | Nettoyage du dataset du groupe 8 |
| `images/` | Captures utilisées dans le README et le rapport |
| `rapport.tex` | Rapport final (LaTeX) |
| `injection_erreurs.tex` | Document décrivant les erreurs injectées (LaTeX) |

## Description du dataset

Colonnes : `pickup_datetime`, `dropoff_datetime`, `pickup_latitude`, `pickup_longitude`, `dropoff_latitude`, `dropoff_longitude`, `trip_distance_miles`, `fare_amount`, `passenger_count`, `payment_type`.

## Erreurs injectées

| Type d'erreur | Colonnes | Proportion |
|---|---|---|
| Valeurs manquantes | `payment_type` | 3 % |
| | `passenger_count` | 2 % |
| | `trip_distance_miles` | 1,5 % |
| | `fare_amount` | 2 % |
| Doublons exacts | toutes | 2 % |
| Distances nulles | `trip_distance_miles` | 1 % |
| Montants négatifs | `fare_amount` | 1,5 % |
| Incohérences temporelles (dropoff < pickup) | dates | 2,5 % |
| Erreurs géographiques | coordonnées GPS | 2 % |
| Incohérences tarif / distance | `fare_amount`, `trip_distance_miles` | 3 % |
| Nombres de passagers invalides | `passenger_count` | 1,5 % |

## Dimensions évaluées

- **Completeness** : taux de valeurs renseignées par colonne
- **Accuracy** : montants, distances, nombre de passagers (1 à 5), format des dates, coordonnées dans la zone de New York
- **Consistency** : ordre des dates, durée positive, cohérence tarif/distance, doublons, durées anormalement longues
- **Timeliness** : absence de dates futures, dates dans la période attendue

## Aperçu des résultats

### Complétude (Completeness)

Les colonnes `payment_type`, `passenger_count`, `fare_amount` et `trip_distance_miles` présentent des valeurs manquantes (taux de complétude entre 96,9 % et 98,5 %). Les autres colonnes sont complètes à 100 %.

![Résultats valeurs manquantes](images/Resultat_valeurs_manquantes.png)

### Cohérence géographique

Validation des points de prise en charge (`pickup`) par rapport aux frontières des boroughs de New York. Les points valides sont en bleu, les points hors zone sont signalés comme erreurs.

![Carte de validation des coordonnées](images/carte_validation_coordonnees.png)

## Méthodes d'amélioration appliquées

- **Valeurs manquantes** : `payment_type` → `"Unknown"`, `passenger_count` → `1`, `fare_amount` et `trip_distance_miles` → médiane des valeurs strictement positives
- **Coordonnées / dates manquantes ou non convertibles** : suppression des lignes (pas d'imputation fiable possible)
- **Doublons** : suppression
- **Passagers invalides** : valeurs ≤ 0 → `1`, valeurs > 5 → `5`
- **Tarifs négatifs** (ou hors de [0, 50] pour le groupe 8) : suppression
- **Incohérences temporelles** : inversion de `pickup`/`dropoff` (notebook `nyc`) ou suppression des durées ≤ 0
- **Erreurs géographiques** : validation par rapport aux frontières officielles des boroughs de NYC (fichier GeoJSON) ou par bounding box (lat 40.5–40.95, lon −74.3 – −73.7)

## Prérequis

- Python 3 (les notebooks ont été exécutés sur **Google Colab**)
- Bibliothèques : `pandas`, `numpy`, `ydata-profiling`, `plotly`, `geopandas`, `shapely`

```bash
pip install pandas numpy ydata-profiling plotly geopandas shapely
```

## Utilisation

1. Placer les fichiers de données dans `MyDrive/DataQuality/dataset/` (ou adapter les chemins dans les notebooks) :
   - `nyc_taxi_with_errors.csv`
   - `dataset_with_errors_groupe8.csv`
   - `Borough_Boundaries_20260110.geojson` (à placer dans `MyDrive/DataQuality/`)
2. Ouvrir les notebooks dans Google Colab et monter Google Drive (première cellule).
3. Exécuter dans l'ordre : **Assessment** puis **Improvement**.

> Les chemins sont actuellement codés en dur pour Google Colab / Google Drive (`/content/drive/MyDrive/DataQuality/...`). Pour une exécution locale, remplacez-les par vos chemins et supprimez la cellule `drive.mount`.

## Compiler le rapport

Le rapport utilise `biblatex`, un fichier `style.tex`, `biblio.bib` et un dossier `images/` (logo + figures).

```bash
pdflatex rapport.tex
biber rapport
pdflatex rapport.tex
```

## Licence

Projet académique – usage pédagogique.
