# Anomalies et décisions de traitement

## 1. Important : Future SEPT 25 + séries de prix

**Constat.** Les séries de prix ne couvrent pas toute la période où un titre est CTD dans le fichier future. Sur 187 dates, 74 n'ont pas de PX_BID pour le CTD du jour. Détail : T 2 ⅞ 05/15/32 (Bond_ID 4) : 66 date(s) sans prix du 2024-12-20 au 2025-03-27; T 4 ⅛ 03/31/32 (Bond_ID 3) : 6 date(s) sans prix du 2025-03-28 au 2025-04-04; T 4 04/30/32 (Bond_ID 2) : 2 date(s) sans prix du 2025-05-01 au 2025-05-02. Le titre T 2 ⅞ 05/15/32 est CTD du 2024-12-20 au 2025-03-27 mais sa série ne démarre que le 2025-05-20. Séquence des CTD dans le fichier : 2024-12-20 → T 2 ⅞ 05/15/32 ; 2025-03-28 → T 4 ⅛ 03/31/32 ; 2025-05-01 → T 4 04/30/32 ; 2025-05-30 → T 4 ⅛ 05/31/32.

**Traitement / décision.** Rien n'a été imputé ni interpolé : cellules laissées vides. Colonne « Prix de la série du CTD disponible ? » ajoutée dans Future_SEPT25 (formule). Séries manquantes à fournir si besoin (voir questions).

**Précision.** Les historiques de prix incomplets sont un trait connu des données : certains titres n'ont pas tout l'historique. Ici l'absence tient à la source et non à une émission récente, puisque le Bond_ID 4 est émis en 2022 mais sa série ne démarre qu'au 2025-05-20.

## 2. Important : Future SEPT 25 + séries de prix

**Constat.** La « Base b. (32è) » du fichier future n'est pas reproductible à partir des PX_BID des séries : sur les 113 dates où les deux existent, (PX_BID du CTD − facteur de conversion × prix du future) × 32 diffère de la base fournie de -0.86 en moyenne (médiane -1.00, écart-type 2.60, extrêmes -9.5 / 10.0 trente-deuxièmes). Hypothèse non vérifiable : horodatages différents entre le prix cash utilisé par Bloomberg pour la base et le PX_BID de clôture.

**Traitement / décision.** Les deux sources sont conservées telles quelles, sans correction ni fusion. À garder en tête avant de recalculer une base ou un repo à partir des séries.

## 3. Attention : Panier vs séries de prix

**Constat.** Le fichier panier ne porte aucune date. Ses prix sont inférieurs de 0,5 à 2 trente-deuxièmes au PX_BID du 2025-09-19 pour les 12 titres (aucune autre date ne colle mieux). Sa base brute (−2,532) et son repo implicite (7,412) pour T 4 ⅛ 05/31/32 sont presque ceux de la ligne du 2025-09-19 du fichier future (−2,533 et 7,413).

**Traitement / décision.** Date de référence du panier = 2025-09-19 (déduite, pas écrite dans la source). Panier et séries traités comme deux sources distinctes, non réconciliées.

**Précision.** Le panier est celui des titres livrables à l'échéance de septembre 2025. C'est cohérent avec la date déduite : 6 des 12 titres (Bond_ID 1, 2, 3, 5, 6, 7) sont émis après le 2024-12-20, début du future, et le dernier le 2025-09-02. Le panier ne peut donc pas être celui du début du contrat : c'est la composition finale, et l'ensemble des titres existants était plus restreint en début de période.

## 4. Attention : Séries de prix

**Constat.** 23 dates sont des jours fériés américains où les prix de tous les titres sont identiques à ceux de la veille (valeur reportée par Bloomberg) : 2024-11-11 (Veterans Day) ; 2024-11-28 (Thanksgiving) ; 2024-12-25 (Noël) ; 2025-01-01 (Jour de l'An) ; 2025-01-20 (Martin Luther King Day) ; 2025-02-17 (Presidents' Day) ; 2025-04-18 (Vendredi saint (fermeture SIFMA)) ; 2025-06-19 (Juneteenth) ; 2025-07-04 (Independence Day) ; 2025-09-01 (Labor Day) ; 2025-10-13 (Columbus Day) ; 2025-11-11 (Veterans Day) ; 2025-11-27 (Thanksgiving) ; 2025-12-25 (Noël) ; 2026-01-01 (Jour de l'An) ; 2026-01-19 (Martin Luther King Day) ; 2026-02-16 (Presidents' Day) ; 2026-06-19 (Juneteenth) ; 2026-07-03 (Independence Day (observé)) ; 2026-09-07 (Labor Day) ; 2026-10-12 (Columbus Day) ; 2026-11-11 (Veterans Day) ; 2026-11-26 (Thanksgiving). En revanche Memorial Day (2025-05-26 et 2026-05-25) est absent des séries : le traitement des jours fériés n'est donc pas homogène.

**Traitement / décision.** Lignes conservées, signalées par la colonne « Prix identiques à la veille » (formule, règle : au moins 3 titres cotés les deux jours et tous inchangés). À exclure pour des rendements ou une volatilité, sous peine de rendements nuls artificiels.

## 5. Attention : Séries de prix vs future

**Constat.** Les séries courent du 2024-10-11 au 2026-11-26, bien au-delà du future (du 2024-12-20 au 2025-09-19, 187 dates, sans jours fériés). Dernière date : 2026-11-26 (Thanksgiving, prix reporté).

**Traitement / décision.** Tout est conservé. Restreindre les séries à la fenêtre du future si l'analyse porte sur ce contrat.

## 6. Attention : Future SEPT 25

**Constat.** Deux valeurs manquantes dans « Risque CTD » : 2025-08-19 et 2025-09-03 (cellules H24 et H14 du fichier source).

**Traitement / décision.** Laissées vides, non imputées.

## 7. Attention : Future SEPT 25

**Constat.** Les dates sont du texte au format américain MM/JJ/AA et triées de la plus récente à la plus ancienne.

**Traitement / décision.** Converties en vraies dates (affichage AAAA-MM-JJ) et triées par ordre croissant dans toutes les feuilles.

## 8. Info : Captures Bloomberg

**Constat.** Facteur risque, montants en circulation et SOMA sont un instantané à la date de la capture, pas une donnée fixe. La date n'est pas lisible ; les en-têtes visibles de bond1 (bid 97-06) et bond2 (bid 96-21+) égalent le PX_BID du 2026-11-26 (97,1875 et 96,671875), d'où une capture probablement du 2026-11-26.

**Traitement / décision.** Valeurs reprises telles qu'affichées. Date de capture non écrite dans le classeur car déduite.

## 9. Info : Captures Bloomberg

**Constat.** Retranscription faite par lecture des 12 images, vérifiée par OCR (tous les champs numériques concordent). Contrôles : chiffres de contrôle CUSIP et ISIN valides pour les 12 titres, CUSIP égaux à ceux des séries de prix, SOMA % = SOMA Amt / montant en circulation pour les 12, noms identiques à ceux du panier.

**Traitement / décision.** Aucune valeur illisible ni douteuse. Seuls bond1 et bond2 montrent un en-tête de cotation (feuille Obligations, colonnes « Écran »).

## 10. Info : Captures Bloomberg

**Constat.** Le libellé du prix est « Prix émission » pour 6 titres (bond1, 2, 3, 5, 6, 7) et « Increase Price » pour les 6 autres (bond4, 8, 9, 10, 11, 12), tous réouverts. La signification exacte d'« Increase Price » n'est pas précisée (probablement le prix de la dernière réouverture).

**Traitement / décision.** Libellé conservé dans une colonne dédiée : ne pas comparer ces prix sans en tenir compte.

## 11. Info : Captures Bloomberg

**Constat.** Montant en circulation inférieur au montant émis pour 7 titres : bond3 (−500), bond4 (−596), bond6 (−80), bond8 (−1 713), bond10 (−185), bond11 (−305), bond12 (−595). Cause probable : titres démembrés en STRIPS (hypothèse).

**Traitement / décision.** Valeurs reprises telles quelles.

## 12. Info : Séries de prix

**Constat.** PX_VOLUME vaut « N/A N/A » (erreur Bloomberg) sur 100 % des lignes des 12 fichiers.

**Traitement / décision.** Colonne non reprise.

## 13. Info : Séries de prix

**Constat.** La première ligne de données de chaque fichier (2026-11-26) contient une formule Bloomberg _xll.BDH à la place de la date. Les paramètres de la requête indiquent : cours de clôture (Quote=C), prix (QtTyp=P), jours de trading (Days=T), périodicité D.

**Traitement / décision.** Valeur en cache utilisée (2026-11-26) ; formule non reprise.

## 14. Info : Séries de prix

**Constat.** Les séries démarrent à des dates hétérogènes (2024-10-11 à 2025-08-28). Pour bond1, 5, 6 et 7 elles démarrent avant la date d'émission (négociation « when-issued » probable). Aucun doublon de date, aucune date de week-end, aucun prix hors grille de 1/256. Plus forte variation quotidienne : 1,30 point (bond12, 2025-04-07), cohérente avec la volatilité d'avril 2025.

**Traitement / décision.** Aucune valeur supprimée ni corrigée.

## 15. Info : Panier

**Constat.** La colonne « Custom Bond » est vide pour les 12 lignes.

**Traitement / décision.** Colonne non reprise.

## 16. Info : Future SEPT 25 + panier

**Constat.** Précision des prix hétérogène : 78 des 187 prix du future et 5 des 12 prix du panier sont arrondis à 4 ou 5 décimales (ex. 112,2031 pour 112 + 6,5/32), écart maximal 0,00005 par rapport à la valeur exacte.

**Traitement / décision.** Valeurs conservées telles que fournies : l'effet est négligeable pour des statistiques descriptives.

## 17. Info : Future SEPT 25

**Constat.** « Prix fwd CTD » = prix du future × facteur de conversion (écart maximal 0,0005 sur les 187 lignes) : c'est une grandeur dérivée, pas une cotation indépendante. Le facteur de conversion est constant pour un CTD donné. Aucun doublon, aucun jour ouvré manquant hors jours fériés.

**Traitement / décision.** Conservée telle quelle.

## 18. Info : Future SEPT 25 / Panier

**Constat.** Unité de « Risque fwd fut » et « Risque CTD » non précisée dans la source (valeurs de 5,8 à 6,6, compatibles avec une duration modifiée en années). Sens exact de « Conven Rdmt » du panier non précisé (rendement à maturité selon la convention du marché, probablement).

**Traitement / décision.** Libellés d'origine repris dans la feuille Dictionnaire ; interprétations signalées comme telles.

