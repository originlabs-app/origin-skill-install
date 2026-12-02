# Exemple chiffré complet

Entreprise fictive de services récurrents (monnaie quelconque, ici l'euro). Tous les nombres sont des hypothèses de l'exemple, calculés à la main et vérifiés.

## Données

- 400 clients au 1er janvier, 250 euros par mois chacun, marge brute 70 % (coût de service 75 euros par client et par mois, donc marge 175 euros).
- 10 nouveaux clients par mois. Départs : 2 % des clients présents chaque mois (8 le premier mois).

## 1. Mesure

- Attrition mensuelle 2 % ; annuelle 1 - 0,98^12. 0,98^12 = 0,784717, donc **21,53 %** (le raccourci 12 x 2 % donne 24 %, faux).
- Durée de vie moyenne 1 / 0,02 = **50 mois**. Valeur d'un client en marge : 250 x 0,70 x 50 = **8 750 euros**.
- Sans nouveaux clients, 400 clients deviendraient 400 x 0,784717 = 313,9 au bout d'un an.

## 2. Un point en moins (2 % vers 1 %)

- Durée de vie : 100 mois. Valeur d'un client : 250 x 0,70 x 100 = **17 500 euros** (le double).
- Base de clients après 12 mois, avec 10 arrivées par mois : formule n(t+1) = n(t) x (1 - m) + 10.
  - À 2 % : 400 x 0,784717 + 10 x (1 - 0,784717) / 0,02 = 313,89 + 107,64 = **421,53 clients**.
  - À 1 % : 400 x 0,886385 + 10 x (1 - 0,886385) / 0,01 = 354,55 + 113,61 = **468,17 clients**.
- Écart : **46,64 clients**, soit 46,64 x 250 = environ **11 660 euros de revenu mensuel** en plus, 8 162 euros de marge mensuelle (x 0,70), après un an, et l'écart continue de grandir.

## 3. L'acquisition qui donnerait le même résultat

- À 2 % d'attrition, combien de ventes par mois pour atteindre 468,17 clients en un an ? 313,89 + v x 10,764 = 468,17, donc v = 154,28 / 10,764 = **14,33 ventes par mois**, soit 4,33 de plus que les 10 actuelles (+43 %).
- Lecture : un point d'attrition en moins équivaut ici à 43 % d'effort commercial en plus. Ce qui coûte moins cher dépend du coût de chaque voie dans l'entreprise : c'est la question de fond entre fidéliser et acquérir. L'exemple ne la tranche pas.

## 4. Effet cohorte (moyenne trompeuse)

- 100 clients de moins de six mois à 5 % par mois et 300 anciens à 1 % : (100 x 5 % + 300 x 1 %) / 400 = 8 / 400 = **2 %** de moyenne.
- Si la base devient 200 jeunes et 200 anciens : (10 + 2) / 400 = **3 %**, sans changement de comportement. Le vrai levier est le démarrage des nouveaux (54,0 % restants à 12 mois à 5 % par mois, contre 88,6 % à 1 %).

## 5. Départs involontaires (hypothèses à mesurer)

- Supposons 3 des 8 départs mensuels dus à des paiements refusés, et 60 % de ces paiements récupérés par des relances : 3 x 0,60 = 1,8 client sauvé par mois. Départs : 8 - 1,8 = 6,2 sur 400 = **1,55 %** par mois (annuel : 1 - 0,9845^12 = 17,1 %, durée de vie 64,5 mois).
- Les 3 sur 8 et les 60 % sont des hypothèses de l'exemple, pas des résultats : la fiche ne relève aucun taux de récupération confirmé.

## 6. Offre de sauvegarde

- Remise de 30 % pendant 3 mois à un client qui veut résilier : prix 175 euros, marge 175 - 75 = 100 euros par mois au lieu de 175 : coût 3 x 75 = **225 euros** de marge.
- Sur 10 demandes de résiliation, 4 acceptent l'offre : coût 900 euros. Si un seul des 4 serait vraiment parti et reste 12 mois de plus (12 x 175 = 2 100 euros de marge), gain net 1 200 euros ; si aucun des 4 ne serait parti, perte de 900 euros. Le gain dépend de la part de clients réellement partants : à mesurer avec un groupe sans offre.
- Et le coût caché : les clients apprennent que menacer de partir donne une remise.

## 7. Cause présentée comme hypothèse

Une cohorte arrivée par une offre d'entrée, par un canal précis et à une saison précise perd plus vite que les autres. Les trois sont confondus : écrire « hypothèse : l'offre attire des clients sensibles au prix ; test : proposer la même offre par un autre canal, ou le même canal sans offre, et comparer à la même fenêtre ». Tant que le test n'est pas fait, on ne dit pas « l'offre attire des gens venus pour le prix ».

## 8. Fait décisif manquant : énumérer et chiffrer les cas

480 contrats annuels à 120 euros, 96 non renouvelés cette année : 96 / 480 = **20 %**, soit 96 x 120 = **11 520 euros** par an. Fait manquant : la part des 96 qui sont des paiements refusés (hypothèse de récupération : 60 % par relance, à confirmer).
- Cas A, 0 involontaire : 0 contrat sauvé, 0 euro ; levier : démarrage, raisons de départ.
- Cas B, 25 % involontaires : 96 x 0,25 = 24 ; 24 x 0,60 = 14,4 sauvés ; 14,4 x 120 = **1 728 euros** par an ; attrition (96 - 14,4) / 480 = 81,6 / 480 = **17 %**.
- Cas C, 50 % involontaires : 48 ; 48 x 0,60 = 28,8 sauvés ; 28,8 x 120 = **3 456 euros** ; (96 - 28,8) / 480 = 67,2 / 480 = **14 %**.
Dans les cas B et C la relance passe en premier ; dans le cas A, non. Question unique : « Parmi les 96, combien sont des paiements refusés ? »

## Vérification

Chaque chiffre a été recalculé en Python le 11/10/2026 (0,98^12 = 0,7847167 ; 421,528 ; 468,169 ; 14,333 ; 1,55 %).
