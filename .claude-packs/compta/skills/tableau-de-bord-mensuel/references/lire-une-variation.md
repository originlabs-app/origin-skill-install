# Lire une variation d'un mois à l'autre

Valeurs vérifiées par calcul. Une plage « normale » ne dit pas que le résultat est bon : elle dit qu'un mois seul n'apporte pas d'information nouvelle.

## Prix, volume, calendrier, avant toute plage

- **Volume implicite** = (1 + variation du chiffre d'affaires) ÷ (1 + hausse moyenne des prix) - 1, valable si le mélange des produits n'a pas changé. Exemple : +8 % de chiffre d'affaires avec +4 % de prix : 1,08 ÷ 1,04 - 1 = +3,8 % de volume. Un chiffre d'affaires en hausse de moins que la hausse de prix veut dire un volume en baisse.
- **Calendrier** : compter dans chaque mois comparé les jours d'ouverture, les samedis, dimanches et fériés, les fêtes mobiles et les soldes. Un écart qui disparaît par jour d'ouverture n'est pas un signal.
- **Un seul mois** ne se juge pas seul : variation sur un an, volume, calendrier et segments d'abord ; la plage normale ensuite si la série existe.

## Plage normale de sa série (graphique XmR)

Graphique des valeurs individuelles et des écarts mobiles, créé par W. J. Jennett en 1941 sur les bases de Shewhart (Wheeler, Quality Digest, 27/07/2026, début lu). Calcul (Wheeler, « Good Limits From Bad Data », Quality Digest, mars 1997, lu en entier) :

1. Écarts mobiles : valeur absolue de la différence entre chaque mois et le précédent (n mois donnent n - 1 écarts).
2. Ligne centrale : moyenne des mois.
3. Plage : moyenne ± 2,660 × écart mobile moyen (2,660 = 3 ÷ 1,128, le facteur d'échelle pour des écarts entre deux valeurs).
4. Limite des écarts : 3,268 × écart mobile moyen ; un saut d'un mois sur l'autre au-dessus est un signal.

Wheeler montre que calculer la plage avec l'écart-type de tous les mois (ou l'écart entre le plus haut et le plus bas) gonfle les limites quand la série contient des signaux et les cache : c'est la mauvaise méthode, fréquente selon lui dans les logiciels.

Exemple : 12 mois de commandes (38, 44, 41, 36, 47, 40, 43, 39, 45, 42, 37, 46). Moyenne 41,5 ; écart mobile moyen 62 ÷ 11 = 5,64 ; plage 41,5 ± 15,0 = 26,5 à 56,5 ; limite des écarts 18,4. Exemple en chiffre d'affaires (12 mois de 38 000 à 45 500) : moyenne 41 417, plage 32 229 à 50 604.

**Signaux** (trois règles retenues par Wheeler, d'après Cedric Chin, « Becoming Data Driven, From First Principles », Commoncog, 28/01/2024, lu en entier) : un point hors plage, sur les valeurs ou sur les écarts ; trois points consécutifs sur quatre plus près d'une limite que de la moyenne (dans l'exemple : sous 34,0 ou au-dessus de 49,0) ; huit points de suite du même côté de la moyenne.

**Conditions** (Chin, « Process Behaviour Charts: More Than You Need To Know », Commoncog, 10/05/2023, partie ouverte) : mêmes causes, même méthode de mesure, ordre chronologique ; « des valeurs logiquement comparables » (Wheeler cité par Chin). Un changement de méthode (passage de l'encaissé au facturé, nouveau logiciel) recommence la série.

## Combien de mois : limites molles

Wheeler, « How Much Data Do I Need? », Quality Digest, juin 1997 (lu en entier) : pour un XmR, degrés de liberté ≈ 0,62 × (nombre de valeurs - 1) ; sous 10, les limites sont molles et se recalculent à chaque nouveau mois ; vers 30 à 40, elles sont solides. Il refuse tout minimum arbitraire : avec des limites molles, un point nettement dehors reste un signal probable, un point nettement dedans du bruit probable, seuls les points proches des limites restent incertains.

| Mois de données | Degrés de liberté |
| --- | --- |
| 12 | 6,8 |
| 17 | 9,9 |
| 24 | 14,3 |
| 50 | 30,4 |

Ordre de grandeur de la zone incertaine (calcul de ma méthode à partir de la formule de Wheeler : coefficient de variation des limites = 1 ÷ racine de 2 × degrés de liberté, appliqué à la demi-largeur) : sur les 12 mois de commandes, 27 %, soit environ 22,5 à 30,6 autour de la limite basse et 52,4 à 60,5 autour de la limite haute. Un mois à 28 ne tranche rien ; un mois à 18 est un signal.

## Séries saisonnières

La plage brute d'une série saisonnière mélange des mois qui ne viennent pas du même système de causes. Exemple calculé (commerce, janvier à décembre sur deux ans, pointe en décembre, creux en août) :

- Plage brute sur 24 mois : 24 255 à 55 037. Les deux décembres (58 000 et 59 000) en sortent : fausse alerte, c'est la saison. L'octobre de l'année en cours, 35 600 (-12,1 % sur un an, -11,4 % sur septembre), y reste : signal manqué.
- Plage désaisonnalisée : 36 729 à 42 563. Les mois de l'année en cours y restent, sauf cet octobre, ramené à 34 289 : vrai signal.

Désaisonnaliser (méthode de Wheeler, « Making Sense of Data », chapitre 18, livre non lu, rapportée par Stacey Barr, « How to Find Signals in Your Seasonal KPIs », 20/11/2012) :

1. Pour chaque année complète, la moyenne mensuelle (total ÷ 12).
2. Rapport de chaque mois à la moyenne de son année.
3. Facteur de chaque mois de l'année : moyenne de ses rapports sur les années complètes (dans l'exemple, octobre 1,038, décembre 1,476, août 0,754).
4. Mois désaisonnalisé = mois ÷ son facteur ; tracer la plage XmR sur ces valeurs.

Choix de ma méthode : facteurs tirés des années complètes passées, puis appliqués au mois à juger. Au moins deux années complètes : avec une seule, chaque mois désaisonnalisé égale la moyenne de l'année, saison et bruit ne se séparent pas. Entre 13 et 23 mois : comparer au même mois de l'an passé, à jours d'ouverture égaux, en disant qu'un seul an de recul ne dit pas si l'écart est habituel.

## Moyenne mobile sur 3 mois

Moyenne des trois derniers mois, recalculée chaque mois : elle lisse et retarde d'un mois environ. Sur une série saisonnière, elle mélange des mois de saisons différentes : jamais seule.

## Taux sur peu de cas : intervalle de Wilson à 95 %

| n | 10 % observé | 20 % | 30 % | 50 % |
| --- | --- | --- | --- | --- |
| 10 | 1,8 à 40,4 % | 5,7 à 51,0 % | 10,8 à 60,3 % | 23,7 à 76,3 % |
| 20 | 2,8 à 30,1 % | 8,1 à 41,6 % | 14,5 à 51,9 % | 29,9 à 70,1 % |
| 30 | 3,5 à 25,6 % | 9,5 à 37,3 % | 16,7 à 47,9 % | 33,2 à 66,8 % |
| 50 | 4,3 à 21,4 % | 11,2 à 33,0 % | 19,1 à 43,8 % | 36,6 à 63,4 % |
| 100 | 5,5 à 17,4 % | 13,3 à 28,9 % | 21,9 à 39,6 % | 40,4 à 59,6 % |

Exemple : 3 réservations annulées sur 14 se lisent entre 7,6 % et 47,6 % ; ne pas dire « 21 % d'annulations » seul.

## Zéro sur n

Aucun cas sur n : taux possible jusqu'à 3/n (borne haute unilatérale à 95 % ; exacte : 1 - 0,05 puissance 1/n). n = 10 : 30 % (exacte 25,9 %) ; 20 : 15 % (13,9 %) ; 30 : 10 % (9,5 %) ; 50 : 6 % (5,8 %) ; 100 : 3 % (3,0 %). « Aucun impayé » sur 20 factures n'exclut pas un taux d'impayés de 14 %.

## Plage d'un comptage (loi de Poisson, 95 %)

Si rien n'a changé, un comptage de moyenne λ par période reste dans cette plage : λ = 2 : 0 à 5 ; 4 : 1 à 8 ; 6 : 2 à 11 ; 10 : 4 à 17 ; 15 : 8 à 23 ; 20 : 12 à 29 ; 30 : 20 à 41 ; 50 : 37 à 64. C'est un minimum : les vrais comptages varient souvent davantage (saisons, gros clients) ; préférer la plage XmR de sa série dès qu'elle existe.
