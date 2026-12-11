# Explaining Cheapest-to-Deliver (CTD) Bond Transitions in Government Bond Futures

## Contexte

Un future obligataire est adossé à un panier d'obligations livrables. À l'échéance, le vendeur livre en pratique le titre qui minimise son coût de livraison : le **Cheapest-to-Deliver (CTD)**. Son identité n'est pas figée : elle évolue avec le niveau des taux, la forme de la courbe, les spreads entre titres et les conditions de financement (repo).

Une couverture construite sur un future s'appuie sur le CTD. Quand il change, le titre détenu n'est plus le bon : il faut vendre l'ancien CTD et acheter le nouveau. Ces bascules sont fréquentes sur le marché américain et pourraient bientôt concerner les Bunds allemands.

## Objectifs

1. **Prévoir les bascules de CTD** d'un future sur obligations d'État.
2. **Identifier les facteurs de marché** qui expliquent le passage d'un CTD à un autre (taux, forme de la courbe, spreads, repo, volatilité).
3. **Mesurer l'impact d'une bascule** sur le prix (et d'autres indicateurs) de l'ancien CTD, et sur une position short de future et sa couverture.

Le périmètre initial est le **future Treasury américain échéance septembre 2025 (SEPT 25)**, avec des données Bloomberg.

## Données

Tout est dans `data/`. Les CSV sont en UTF-8 avec BOM, séparés par des virgules, avec un point décimal et des dates `AAAA-MM-JJ`. Une cellule vide signifie que la donnée est absente de la source : rien n'a été imputé, interpolé ni corrigé.

```
data/
└── data_row/
    ├── bonds.csv            # description des 12 titres
    ├── basket.csv           # panier livrable du future
    ├── future_SEP25.csv     # série quotidienne du future et de son CTD
    ├── prices_wide.csv      # prix quotidiens, une colonne par titre
    ├── prices_long.csv      # mêmes prix, une ligne par date et par titre
    ├── README.md            # présentation du jeu de données consolidé
    ├── decision_journal.md  # anomalies détectées et traitements retenus
    └── data_dictionary.md   # libellé d'origine, unité et remarque pour chaque colonne
```

### Contenu des fichiers

| Fichier | Contenu | Lignes | Période |
|---|---|---|---|
| `bonds.csv` | Un titre par ligne : identifiants (CUSIP, ISIN, SEDOL, FIGI), dates (émission, 1er coupon, maturité), coupon, montants émis et en circulation, détentions SOMA, adjudications et réouvertures, métadonnées des séries de prix (52 colonnes). | 12 | n/a |
| `basket.csv` | Panier des titres livrables à l'échéance (composition finale) : prix, rendement, facteur de conversion, base brute et nette (32èmes), repo implicite et repo réel. | 12 | cotation non datée (≈ 2025-09-19) |
| `future_SEP25.csv` | Prix du future, CTD du jour, facteur de conversion, prix et rendement forward du CTD, risque, base brute, repo implicite. | 187 | 2024-12-20 → 2025-09-19 |
| `prices_wide.csv` | PX_BID de clôture des 12 titres (colonnes `B01` à `B12`) et indicateur de jour férié. | 553 | 2024-10-11 → 2026-11-26 |
| `prices_long.csv` | Même contenu que `prices_wide.csv` en format long, pratique pour pandas ou R. | 5 309 | idem |

`prices_long.csv` est redondant avec `prices_wide.csv` : on peut n'en garder qu'un selon l'usage.

### Clés et conventions

- **`Bond_ID` (1 à 12)** relie `bonds`, `basket`, `future_SEP25`, `prices_wide` et `prices_long`. Dans `prices_wide`, `B01` à `B12` correspondent à `Bond_ID` 1 à 12.
- Prix en % du nominal, cotation clean en décimal (97,1875 = 97-06). Bases en 32èmes de point. Taux en %.
- Les fractions des noms de titres (⅛, ¼…) sont converties en décimal dans la colonne `Coupon (%)`.

### Lecture rapide

```python
import pandas as pd

bonds  = pd.read_csv("data/data_row/bonds.csv", parse_dates=["Date émission", "Date maturité"])
future = pd.read_csv("data/data_row/future_SEP25.csv", parse_dates=["Date de transaction"])
prices = pd.read_csv("data/data_row/prices_long.csv", parse_dates=["Date"])

# Exemple : joindre le prix du CTD du jour au future
df = future.merge(
    prices, left_on=["Date de transaction", "Bond_ID du CTD"],
    right_on=["Date", "Bond_ID"], how="left",
)
```

### Points d'attention

Le détail est dans `data/data_row/decision_journal.md`. À garder en tête avant toute statistique :

- **Trous de couverture** : pour 74 des 187 dates du future, il n'y a pas de prix pour le CTD du jour. Le titre T 2 ⅞ 05/15/32 est CTD du 2024-12-20 au 2025-03-27, mais sa série ne démarre que le 2025-05-20.
- **Jours fériés** : 23 dates des séries répètent les prix de la veille (colonne indicatrice 1/0) et sont à exclure pour les rendements ou la volatilité. Memorial Day est absent des séries, le traitement n'est donc pas homogène.
- **Deux sources de base non réconciliées** : la base brute de `future_SEP25` ne se retrouve pas à partir des PX_BID (écart moyen de -0,86 trente-deuxième sur les 113 dates comparables), probablement à cause d'horaires de cotation différents. Les deux sources sont conservées telles quelles.
- **Composition du panier** : `basket.csv` donne les titres livrables à l'échéance. 6 des 12 titres sont émis après le début du future (2024-12-20), donc à chaque date l'ensemble des candidats au CTD est plus restreint que le panier complet.
- **Fenêtres différentes** : les séries de prix dépassent largement la vie du future (jusqu'au 2026-11-26) et démarrent à des dates hétérogènes selon les titres.
- **Instantanés** : montants en circulation, SOMA et facteur risque (`bonds.csv`) sont un cliché à la date de capture, pas des données historiques. Le panier n'est pas daté.
- **Valeurs manquantes** : `Risque CTD` est vide aux dates 2025-08-19 et 2025-09-03.

## Travail à réaliser

### 1. Construire la base de données unique
- Consolider tous les fichiers en une base exploitable (panel quotidien avec jointures par `Bond_ID` et par date).
- Décider du traitement des trous de couverture, des jours fériés et des historiques partiels (certains titres ont des séries courtes ou des prix d'émission peu pertinents).

### 2. Statistiques descriptives
- Types de titres du panier.
- Maturités et dates d'émission représentées.
- Séquence des CTD, durée de chaque épisode et fréquence des bascules.

### 3. Intégrer les données complémentaires
- Taux et volatilité : doivent être fournis ultérieurement et enrichiront la base.

### 4. Modélisation de la bascule de CTD
- Tester plusieurs approches (régressions, puis modèles non linéaires comme random forest ou XGBoost) et retenir celle qui donne des résultats raisonnables.
- Variables candidates : niveau des taux, forme de la courbe, spreads entre titres, base et repo (implicite et réel), volatilité.

### 5. Impact d'une bascule
- Effet sur le prix (et d'autres indicateurs) de l'ancien CTD.
- Conséquences pour une position short de future : coût de réajustement de la couverture (vendre l'ancien CTD, acheter le nouveau).

### Remarques
- La littérature sur les futures obligataires et le CTD est limitée. Les articles servent surtout à comprendre le trading d'instruments de taux ; il n'est pas nécessaire d'en répliquer un.
- Pour le marché européen, une approximation de la prédiction du CTD est envisagée à un stade ultérieur.

## Points à clarifier

- Décider s'il faut demander les séries de prix manquantes de T 2 ⅞ 05/15/32 avant 2025-05-20 (le titre est émis en 2022 : le manque vient de la source), ou s'en passer.
- Unité de `Risque fwd future` et `Risque CTD` (probablement une duration modifiée en années).
- Sens exact de `Rendement convention (%)` dans `basket.csv` et signification d'« Increase Price » dans `bonds.csv`.
