# Exemple chiffré complet : économie unitaire d'un abonnement

Atelier Cadran vend un logiciel de planification pour petits ateliers. Trois formules : Essentiel 39, Pro 79, Premium 149 euros par mois. Répartition des clients : 30 %, 50 %, 20 %. Coût de servir un client (hébergement, support, frais de paiement) : 24,30 euros par mois. Attrition : 3 % des clients par mois. Dépenses de vente et de marketing du dernier mois, salaires compris : 18 900 euros ; nouveaux clients du même mois : 21.

## Étape par étape

1. Revenu mensuel moyen par client : 0,30 x 39 = 11,70 ; 0,50 x 79 = 39,50 ; 0,20 x 149 = 29,80. Somme : **81,00**.
2. Profit brut mensuel par client : 81,00 - 24,30 = **56,70**. Marge brute : 56,70 / 81,00 = **70 %**.
3. Durée de vie moyenne : 1 / 0,03 = **33,3 mois**.
4. Valeur vie client : 56,70 / 0,03 = **1 890**. Sans la marge : 81 / 0,03 = 2 700 ; l'écart est 810 de trop, soit 810 / 1 890 = 42,9 %.
5. Coût d'acquisition : 18 900 / 21 = **900**.
6. Délai de retour : 900 / 56,70 = **15,87 mois**. Sans la marge : 900 / 81 = 11,1 mois.
7. Ratio valeur vie / coût d'acquisition : 1 890 / 900 = **2,1**. Sans la marge : 2 700 / 900 = 3,0.
8. Attrition annuelle équivalente : 1 - 0,97^12 = 1 - 0,6938 = **30,6 %**.

Repères de Skok (pages ouvertes) : ratio supérieur à 3, retour en moins de 12 mois, attrition mensuelle du revenu au plus 2 %. Verdict : ratio 2,1 et retour 15,9 mois, l'économie ne tient pas selon ces repères ; l'erreur « sans marge » aurait donné 3,0 et 11,1 mois, c'est-à-dire un faux feu vert.

## Leviers, un par un (les autres faits ne bougent pas)

| Levier | Calcul | Résultat |
| --- | --- | --- |
| Attrition à 2 % | 56,70 / 0,02 = 2 835 ; 2 835 / 900 | valeur vie 2 835, ratio 3,15, retour inchangé 15,9 mois |
| Attrition qui donne exactement 3 pour 1 | 56,70 / (3 x 900) | 2,1 % par mois |
| Coût d'acquisition pour un retour de 12 mois | 12 x 56,70 | 680,40, soit 24,4 % de moins |
| Hausse de 10 % des prix, mêmes coûts | revenu 89,10 ; profit brut 64,80 ; marge 72,7 % | profit brut par client +14,3 %, retour 900 / 64,80 = 13,9 mois |
| Même hausse, attrition inchangée | 64,80 / 0,03 = 2 160 ; 2 160 / 900 | valeur vie 2 160, ratio 2,4 |
| Même hausse, attrition à 3,3 % | 64,80 / 0,033 | valeur vie 1 964, ratio 2,18 |
| Attrition maximale pour ne pas perdre de valeur vie après la hausse | 64,80 / 1 890 | 3,43 % par mois |
| Pertes immédiates tolérables sur la base existante après la hausse | 1 - 56,70 / 64,80 | 12,5 % des clients (le profit brut total est alors inchangé) |
| Hausse de 10 % et attrition à 2,5 % | 64,80 / 0,025 = 2 592 ; 2 592 / 900 | ratio 2,88, retour 13,9 mois |

Lecture : aucun levier seul ne règle les deux repères ; il faut combiner (prix, attrition, coût d'acquisition). La hausse de prix agit plus fort que son pourcentage parce que les coûts de servir ne montent pas : 10 % de prix donne 14,3 % de profit brut (c'est l'idée de Simon, d'après des fiches de lecture, que le prix pèse plus que le volume).

## Remise annuelle sur la formule Pro

« 2 mois offerts » : 10 x 79 = 790 payés d'avance au lieu de 12 x 79 = 948, soit 1 - 10/12 = 16,7 % de remise.
Un abonné mensuel à 3 % d'attrition par mois paie le mois 1 à coup sûr, le mois 2 s'il est resté, etc. Mois payés sur 12 : 1 + 0,97 + 0,97^2 + ... + 0,97^11 = (1 - 0,97^12) / 0,03 = 0,3062 / 0,03 = 10,205 mois, soit 79 x 10,205 = 806 euros. Le client annuel paie 790 : 16 euros de moins que l'espérance du mensuel, mais encaissés le premier jour et sans départ possible dans l'année. À 1 % d'attrition mensuelle, le mensuel paie (1 - 0,99^12) / 0,01 = 11,36 mois (898 euros) : la même remise coûterait alors 108 euros de plus par client. Conclusion : la remise annuelle est peu chère quand l'attrition mensuelle est forte, plus chère quand elle est faible ; l'avantage est la trésorerie et la fidélité sur l'année.
Profit brut de la première année annuelle sur la formule Pro : 790 - 12 x 24,30 = 498,40, inférieur au coût d'acquisition de 900 : le retour demande le renouvellement.

## Pièges à vérifier sur ses propres chiffres

- Attrition donnée sur un an alors que le calcul est mensuel : 30 % par an = 1 - 0,7^(1/12) = 2,93 % par mois (et non 2,5 % ni 30 %). Lue comme mensuelle, elle donnerait 1 / 0,30 = 3,3 mois de vie.
- Le chiffre de Skok sur l'attrition (2 % par mois) vise le revenu net ; l'attrition de clients et l'attrition de revenu diffèrent dès qu'il y a des montées en gamme ou des baisses (Skok : un client de 5 000 qui passe à 7 000 compense le départ d'un client de 1 000 ; l'attrition de clients reste à 50 % alors que celle de revenu devient négative).
- Valeur vie sans actualisation : Skok indique que l'actualisation (taux de 10 % à 25 % selon le stade) la réduit et qu'il n'a pas de nouveau repère pour le ratio dans ce cas. L'exemple ci-dessus est non actualisé.
