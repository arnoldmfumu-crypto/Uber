# Uber Pickups — Détection de Hot-Zones (NYC, 2014)

Projet de clustering non-supervisé visant à identifier des zones de forte demande
("hot-zones") de pickups Uber à New York, afin de recommander aux chauffeurs où se
positionner selon le jour de la semaine et l'heure.

## Contenu du dépôt

| Fichier | Description |
|---|---|
| `Uber_HotZones_Final.ipynb` | Notebook principal : nettoyage, KMeans, DBSCAN, comparaison, carte interactive |
| `requirements.txt` | Dépendances Python |
| `uberrawdataapr14.csv` | Données brutes (avril 2014) — non fourni dans ce dépôt, à placer à la racine |
| `cartes_par_jour/` | Cartes HTML interactives générées (une par jour de semaine) — générées à l'exécution |

## Données attendues

Le notebook lit `uberrawdataapr14.csv` (colonnes : `Date/Time`, `Lat`, `Lon`, `Base`).
Le pipeline est réutilisable tel quel sur `uberrawdatamay14.csv` et
`uberrawdatajun14.csv` (mêmes colonnes) — changer simplement le nom du fichier
chargé en première cellule.

## Installation

```bash
python3 -m venv venv
source venv/bin/activate        # Windows : venv\Scripts\activate
pip install -r requirements.txt
```

## Utilisation

```bash
jupyter notebook Uber_HotZones_Final.ipynb
```

Exécuter les cellules dans l'ordre. La dernière section (carte interactive) génère
un fichier HTML par jour de semaine dans `cartes_par_jour/` — à ouvrir directement
dans un navigateur (slider en bas de carte pour naviguer heure par heure).

## Méthodologie résumée

1. **Nettoyage** : filtrage IQR (1.5×IQR) sur `Lat`/`Lon`, indépendamment. Compromis
   documenté : exclut certaines zones réelles mais excentrées (JFK, LaGuardia) en
   échange d'un seuil statistique reproductible plutôt qu'une bounding box arbitraire.
2. **KMeans** : choix de k=8, arbitré entre l'optimum statistique (k=3, silhouette
   score maximal) et la granularité nécessaire pour une recommandation actionnable.
3. **DBSCAN** : paramétrage par recherche en grille (`eps`, `min_samples`). Limite
   structurelle identifiée sur ce dataset : effet de chaînage — la densité de
   Manhattan est trop continue pour être séparée en plusieurs clusters distincts.
4. **Comparaison** : KMeans retenu comme méthode principale ; DBSCAN documenté comme
   piste de prétraitement (détection de bruit) plutôt qu'alternative.
5. **Généralisation** : fonctions réutilisables (`get_hotzones`,
   `get_hotzones_multi_hours`) pour étendre l'analyse à n'importe quel jour/heure,
   et à mai/juin 2014.

## Pistes d'amélioration

- Étendre le pipeline à mai et juin 2014.
- Réassigner les labels de clusters par proximité géographique entre exécutions,
  pour permettre un suivi temporel d'une même zone.
- Tester un pipeline hybride DBSCAN (détection du bruit) → KMeans (clustering).
- Affiner le filtrage des outliers pour ne plus exclure des hot-zones réelles
  (ex : IQR élargi à 3×IQR, ou bounding box métier validée).

## Auteur

Projet réalisé dans le cadre d'une formation Data Science (module IA, 150h).
