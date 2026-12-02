# Tables d'incertitude et exemples chiffrés

Produit par un calcul vérifié (bibliothèque standard seule, rejouable). Formules :

- **une part** : intervalle de Wilson à 95 % (z = 1,96) ;
- **zéro cas sur n** : règle des trois (3/n), prudente sous 30 clients, et borne exacte 1 - 0,05^(1/n) ;
- **l'écart entre deux parts** : intervalle hybride de Newcombe (1998), construit à partir des deux intervalles de Wilson : bas = écart - racine((p1 - bas1)² + (haut2 - p2)²), haut = écart + racine((haut1 - p1)² + (p2 - bas2)²). Valeurs recoupées avec la bibliothèque statsmodels (méthode « newcomb ») ; couverture simulée 95,1 % ;
- **la taille de groupe** : approximation normale classique, test bilatéral à 5 %, puissance 80 % ; vérifiée par simulation pour les petits groupes (15 par groupe : 81,8 %).

Lecture : « 9 clients sur 30 atteignent le résultat » se dit « 30 %, entre 17 % et 48 % avec 95 % de confiance ». Deux parts ne se comparent que par l'intervalle de leur écart : s'il contient zéro, « écart non démontrable avec ce nombre de clients ». Deux intervalles qui se chevauchent ne suffisent pas à conclure qu'il n'y a pas d'écart (exemple A ci-dessous).

## Table 1 : intervalle de Wilson à 95 % pour k clients sur n

| n | k | part observée | intervalle |
| --- | --- | --- | --- |
| 10 | 3 | 30,0 % | 10,8 % à 60,3 % |
| 10 | 5 | 50,0 % | 23,7 % à 76,3 % |
| 10 | 7 | 70,0 % | 39,7 % à 89,2 % |
| 20 | 6 | 30,0 % | 14,5 % à 51,9 % |
| 20 | 10 | 50,0 % | 29,9 % à 70,1 % |
| 20 | 14 | 70,0 % | 48,1 % à 85,5 % |
| 30 | 9 | 30,0 % | 16,7 % à 47,9 % |
| 30 | 15 | 50,0 % | 33,2 % à 66,8 % |
| 30 | 21 | 70,0 % | 52,1 % à 83,3 % |
| 50 | 15 | 30,0 % | 19,1 % à 43,8 % |
| 50 | 25 | 50,0 % | 36,6 % à 63,4 % |
| 50 | 35 | 70,0 % | 56,2 % à 80,9 % |
| 100 | 30 | 30,0 % | 21,9 % à 39,6 % |
| 100 | 50 | 50,0 % | 40,4 % à 59,6 % |
| 100 | 70 | 70,0 % | 60,4 % à 78,1 % |
| 200 | 60 | 30,0 % | 24,1 % à 36,7 % |
| 200 | 100 | 50,0 % | 43,1 % à 56,9 % |
| 200 | 140 | 70,0 % | 63,3 % à 75,9 % |

## Table 2 : zéro départ (ou zéro succès) sur n, borne haute à 95 %

| n | règle des trois (3/n) | borne exacte (1 - 0,05^(1/n)) |
| --- | --- | --- |
| 10 | 30,0 % | 25,9 % |
| 20 | 15,0 % | 13,9 % |
| 30 | 10,0 % | 9,5 % |
| 50 | 6,0 % | 5,8 % |
| 100 | 3,0 % | 3,0 % |
| 200 | 1,5 % | 1,5 % |

## Table 3 : clients par groupe pour distinguer deux parts (bilatéral 5 %, puissance 80 %)

| part du groupe de comparaison | part visée | clients par groupe |
| --- | --- | --- |
| 50 % | 60 % | 388 |
| 50 % | 70 % | 93 |
| 60 % | 75 % | 152 |
| 60 % | 80 % | 82 |
| 80 % | 90 % | 199 |
| 20 % | 10 % | 199 |
| 30 % | 20 % | 294 |
| 15 % | 10 % | 686 |
| 30 % | 70 % | 24 |
| 40 % | 80 % | 23 |
| 30 % | 80 % | 15 |
| 20 % | 80 % | 10 |

Les huit premières lignes montrent qu'un écart de 10 points demande des centaines de clients par groupe ; les quatre dernières, qu'une petite entreprise ne peut démontrer qu'un changement fort, sur un résultat proche que l'action vise directement (pièces remises, premier rendez-vous tenu), jamais sur les départs.

## Exemple A : service par abonnement à distance, 150 nouveaux clients sur 6 mois

Premier résultat : premier rapport lu dans les 30 jours. Départs lus à 90 jours (tous les clients ont plus de 90 jours d'ancienneté).

| Segment | Atteignent le résultat | Départs chez ceux qui l'atteignent | Départs chez les autres |
| --- | --- | --- | --- |
| Petits comptes (sans accompagnement) | 52/100 = 52,0 % (42,3 % à 61,5 %) | 9/52 = 17,3 % | 17/48 = 35,4 % |
| Grands comptes (lancement accompagné) | 44/50 = 88,0 % (76,2 % à 94,4 %) | 1/44 = 2,3 % | 2/6 = 33,3 % |
| Ensemble | 96/150 = 64,0 % (56,1 % à 71,2 %) | 10/96 = 10,4 % | 19/54 = 35,2 % |

- Départs totaux avant 90 jours : 29/150 = 19,3 % ; contrôle 26 + 3 = 29.
- La moyenne de 64 % cache 52 % et 88 %.
- Petits comptes, n'atteint pas contre atteint : 17/48 contre 9/52, écart 18,1 points, intervalle 0,8 à 34,3 points : le premier résultat choisi sépare de justesse ceux qui partent.
- Parmi ceux qui atteignent le résultat, petits contre grands comptes : 9/52 contre 1/44, écart 15,0 points, intervalle 2,6 à 27,6 points : écart démontrable malgré un seul départ chez les grands comptes, alors que leurs deux intervalles de Wilson (9,4 % à 29,7 % et 0,4 % à 11,8 %) se chevauchent.

### Jusqu'où investir (petits comptes)

Hypothèses : marge 40 par mois hors taxe, horizon observé 12 mois, départs lus à 3 mois.

1. Valeur d'un client gardé : 40 x 9 mois restants = 360.
2. Plafond : si une action ramenait les départs de 26 % à 21 %, 5 clients gardés x 360 = 1 800 pour 100 clients, soit au plus 18 de dépense par client.
3. Appel de lancement d'une heure et demie à 38 de l'heure = 57 par client. Écart d'équilibre : 57 / 360 = 15,8 % des clients à garder en plus.
4. Conversion dans l'unité que l'on mesure (la part qui atteint le résultat) : 15,8 / 18,1 = 0,87, soit 87 points de plus. Impossible depuis 52 % (au plus 48 points) : l'appel ne se paie pas pour ce segment, même si le lien était entièrement causal. **Inutile de le tester.** Vérification : à +18 points, départs évités 0,18 x 0,181 = 3,3 % des clients, soit 11,7 par client contre 57.
5. Version moins chère, appel de 10 minutes : 6,3 par client. Écart d'équilibre 6,3 / 360 = 1,8 % ; converti : 1,8 / 18,1 = 9,7 points de part qui atteint le résultat. Hypothèse favorable : un client amené au résultat par l'appel part comme ceux qui l'atteignent seuls ; c'est pourquoi le test mesure aussi les départs.

### Test de l'appel de 10 minutes (répartition au hasard, seuil d'équilibre 9,7 points)

Pour distinguer 52 % de 70 % : 115 clients par groupe, 230 clients ; à 100 nouveaux petits comptes par semestre, 13,8 mois, plus 90 jours pour lire les départs. Lectures possibles avec 50 clients par groupe :

| Avec l'appel | Sans | Écart | Intervalle de Newcombe | Issue |
| --- | --- | --- | --- | --- |
| 33/50 | 26/50 | 14,0 points | -5,1 à 31,8 | second tour (contient zéro) |
| 35/50 | 26/50 | 18,0 points | -1,1 à 35,3 | second tour (contient zéro) |
| 38/50 | 26/50 | 24,0 points | 5,2 à 40,6 | continuer (exclut zéro, au-dessus de 9,7) |
| 21/50 | 26/50 | -10,0 points | -28,3 à 9,3 | arrêter (tout l'intervalle sous 9,7) |

## Exemple B : petite entreprise (cabinet, agence, prestation en personne), 4 nouveaux clients par mois

1. Six derniers mois : 24 clients ; première livraison validée dans les 30 jours : 14/24 = 58,3 % (38,8 % à 75,5 %).
2. Départs avant la fin du premier trimestre : 4/10 chez ceux qui n'ont pas eu la livraison, 2/14 chez les autres ; écart 25,7 points, intervalle -8,9 à 56,2 : non démontrable avec 24 clients. On lit les départs client par client.
3. Hypothèses : marge 400 par mois hors taxe, horizon observé 12 mois, valeur d'un client gardé 400 x 9 = 3 600. Action : préparer le lancement avec la liste des pièces et accès, 1 heure à 50 = 50 par client.
4. Écart d'équilibre : 50 / 3 600 = 1,4 %, soit un client gardé en plus sur 72 nouveaux (18 mois au rythme actuel) suffit à payer l'action.
5. Test réaliste : alternance stricte par ordre d'arrivée (pile ou face pour le premier, puis un sur deux), mesure du résultat proche que l'action vise (pièces et accès complets à 7 jours), changement fort visé de 30 % à 80 % : 15 clients par groupe, 30 clients, 7,5 mois.
6. Lecture : 12/15 avec la préparation contre 4/15 sans, écart 53,3 points, intervalle 17,6 à 73,7 : effet sur les pièces démontré. Effet sur les départs non mesurable à ce volume : la décision de garder l'action est un pari chiffré (il suffit d'un client gardé sur 72), écrit comme tel, pas une preuve.
