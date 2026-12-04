# Bond Future : données consolidées

Source : Data_Bond_Future.zip (dossier ENSAE, 29 fichiers : 12 captures PNG de description, 12 séries de prix xlsx, 2 classeurs). Consolidé le 2026-12-04.

## Contenu du classeur

| Feuille | Fichier | Description | Nb de lignes |
|---|---|---|---|
| Obligations | `csv/Bonds.csv` | Les 12 titres (1 ligne par titre) : identifiants, dates, coupon, montants, SOMA, adjudications, métadonnées des séries. Issu des 12 captures PNG. | 12 |
| Panier | `csv/Basket.csv` | Panier des titres livrables à l'échéance du future (12 titres) : prix, facteur de conversion, base, repo. Issu de « Bond Future - Basket.xlsx ». | 12 |
| Future_SEPT25 | `csv/Future_SEP25.csv` | Série quotidienne du future SEPT 25 (CTD, base, repo…), du 2024-12-20 au 2025-09-19. Issu de « Bond Future - SEPT 25.xlsx ». | 187 |
| Prix_Large | `csv/Prices_Wide.csv` | PX_BID quotidien des 12 titres, 1 colonne par titre (vide = pas de donnée). Issu de Bond Price Time Series/bond1…12.xlsx. | 553 |
| Prix_Long | `csv/Prices_Long.csv` | Mêmes prix que Prix_Large, format long (une ligne par date et par titre). | 5309 |
| Anomalies | `md/Anomalies.md` | Toutes les anomalies et décisions de traitement, classées par importance. | 18 |
| Dictionnaire | `md/Data_Dictionary.md` | Libellé d'origine, unité et remarque pour chaque colonne. | 38 |

## Conventions

- Dates au format AAAA-MM-JJ (les sources sont en MM/JJ/AA, format américain). Tous les tableaux sont triés par date croissante.
- Prix en % du nominal, cotation « clean » en décimal (97,1875 = 97-06). Bases en 32èmes de point. Taux en %.
- Cellule vide = donnée absente de la source. Aucune valeur n'a été imputée, interpolée ni corrigée.
- Bond_ID (1 à 12) = numéro du fichier bondN. Il relie Obligations, Panier, Future_SEPT25, Prix_Large et Prix_Long.
- En-têtes bleu foncé = données de la source ; ocre = clés de jointure ajoutées (formules) ; vert = colonnes calculées (formules).

## Ce qu'il faut savoir avant de faire des statistiques (détail dans Anomalies)

- Trous de couverture : pour 74 des 187 dates du future, la série de prix du CTD du jour n'existe pas (surtout T 2 ⅞ 05/15/32, CTD du 2024-12-20 au 2025-03-27, dont la série démarre le 2025-05-20).
- Jours fériés : 23 dates des séries de prix répètent les prix de la veille. Elles sont signalées par une colonne (1/0) ; à exclure pour des rendements ou une volatilité.
- La base du fichier future ne se retrouve pas avec les PX_BID des séries (écarts de plusieurs 32èmes, probablement des horaires de cotation différents). Ne pas mélanger les deux sources sans le savoir.
- Les séries de prix vont jusqu'au 2026-11-26, bien après la fin du future (2025-09-19). Le panier n'est pas daté (2025-09-19 déduit).
- Montants en circulation, SOMA et facteur risque des captures sont un instantané (capture probablement du 2026-11-26), pas des données historiques.

## Éléments non repris des sources

- PX_VOLUME (« N/A N/A », erreur Bloomberg, sur 100 % des lignes des 12 séries).
- Colonne « Custom Bond » du panier (vide) et champ « Série » des captures (vide).
- Formules Bloomberg _xll.BDH des séries (valeur en cache utilisée).

_Les feuilles Lisez-moi, Anomalies et Dictionnaire sont ici en Markdown ; les autres feuilles sont en CSV (UTF-8 avec BOM, séparateur virgule, point décimal, dates AAAA-MM-JJ)._
