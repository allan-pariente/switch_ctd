# Dictionnaire des colonnes

| Feuille | Colonne | Libellé d'origine | Unité / format | Remarque |
|---|---|---|---|---|
| Obligations | Bond_ID | (ajouté) | entier 1-12 | Numéro du fichier bondN (png et xlsx) ; identique à l'ordre du panier. Clé de jointure. |
| Obligations | Nom, CUSIP, ISIN, SEDOL, FIGI | Titre / CUSIP / ISIN / SEDOL 1 / FIGI | texte | Identifiants relevés sur les captures. |
| Obligations | Ticker série prix | Security (cellule B1 du fichier série) | texte | CUSIP à 8 caractères + « Govt ». |
| Obligations | Date émission | Emission | date | Date de règlement de l'émission. |
| Obligations | Date début intérêts | Intérêts courus | date | Date à partir de laquelle courent les intérêts (le libellé Bloomberg prête à confusion). |
| Obligations | Date 1er coupon / maturité / workout | Date 1er coupon / Maturité / Date workout | date |  |
| Obligations | Coupon (%) | Coupon | % annuel | Les fractions des noms (⅛, ¼…) sont converties ici en décimal. |
| Obligations | Prix affiché | Prix émission ou Increase Price | % du nominal (clean) | Voir colonne « Libellé du prix affiché ». |
| Obligations | Facteur risque (capture) | Facteur risque | années (probable) | Instantané à la date de capture. |
| Obligations | Montants émis / en circulation | Mnt émis / Mnt en circ | millions USD | Instantané à la date de capture. |
| Obligations | SOMA | SOMA Holdings % / Amt | % / millions USD | Détentions du portefeuille de la Fed (System Open Market Account). |
| Obligations | Adjudication / réouvertures | TENDERS ACCEPTED… ISS'D AS A REOPENING EFF… | millions USD / date | Extraits du texte brut, conservé dans la colonne « Texte TENDERS ». |
| Obligations | Écran – … | En-tête de cotation visible | prix décimal / % / texte | Seuls bond1 et bond2. Notation 32èmes convertie : 97-08+ = 97 + 8,5/32 = 97,265625. |
| Obligations | Série prix – nb observations | (calculé) | entier | Formule COUNT sur Prix_Large. |
| Panier | Bond_ID, CUSIP | (ajoutés) |  | Clés de jointure (formules, par le nom du titre). |
| Panier | Titre cash | Titre cash | texte |  |
| Panier | Prix | Prix | % du nominal | Cotation du panier (≈ 2025-09-19, voir Anomalies n°3). |
| Panier | Source du prix | Source | texte | « BBT3 » pour les 12 lignes. |
| Panier | Rendement convention (%) | Conven Rdmt | % | Interprétation du libellé à confirmer. |
| Panier | Facteur de conversion | Conver Facteur | sans unité |  |
| Panier | Base brute (32èmes) | Brut/Base (32è) | 32èmes de point |  |
| Panier | Repo implicite (%) | Implicite Repo% | % |  |
| Panier | Repo réel (%) | Réel Repo% | % | 4,157 sur les 12 lignes. |
| Panier | Base nette (32èmes) | Net/Base (32è) | 32èmes de point |  |
| Future_SEPT25 | Date de transaction | Date de transac | date | Texte MM/JJ/AA converti. |
| Future_SEPT25 | Prix du future | Prix du futures | points (prix décimal) |  |
| Future_SEPT25 | Rendement fwd CTD (%) | Rdt fwd CTD | % | Rendement forward du CTD. |
| Future_SEPT25 | Risque fwd future / Risque CTD | Risque fwd fut / Risque CTD | non précisée | Valeurs de 5,8 à 6,6 : duration modifiée en années (probable). |
| Future_SEPT25 | Facteur de conversion | Facteur conv. | sans unité |  |
| Future_SEPT25 | CTD | Emission moins chère | texte | Cheapest-to-deliver du jour. |
| Future_SEPT25 | Bond_ID du CTD, CUSIP du CTD | (ajoutés) |  | Clés de jointure vers Obligations et Prix_Large (formules). |
| Future_SEPT25 | Prix fwd CTD | Prix fwd CTD | % du nominal | Égal au prix du future × facteur de conversion. |
| Future_SEPT25 | Base brute (32èmes) | Base b. (32è) | 32èmes de point |  |
| Future_SEPT25 | Repo implicite (%) | Repo impl | % |  |
| Future_SEPT25 | Prix de la série du CTD disponible ? | (calculé) | Oui / Non | Oui si Prix_Large contient un prix du CTD à cette date. |
| Prix_Large | B01…B12 | PX_BID (un fichier par titre) | % du nominal (clean) | Cours de clôture. Cellule vide = pas de donnée à cette date pour ce titre. |
| Prix_Large | Prix identiques à la veille | (calculé) | 1 / 0 | 1 si au moins 3 titres sont cotés les deux jours et que tous sont inchangés. |
| Prix_Long | Toutes les colonnes | Mêmes données que Prix_Large |  | Format « tidy » (une ligne par date et par titre), pratique pour pandas, R ou un tableau croisé. |
