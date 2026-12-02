# Enquête de prix à quatre questions (Van Westendorp), avec un exemple calculé

## Ce que c'est, et ce que ça n'est pas

Peter Van Westendorp, économiste néerlandais, a proposé ce « Price Sensitivity Meter » en 1976 (date donnée par la page de Koji ; l'article d'origine n'est pas lu). On interroge des clients possibles sur un produit décrit de façon identique pour tous. Les deux pages ouvertes disent la même limite : la méthode mesure ce que les gens **déclarent trouver acceptable**, pas ce qu'ils achèteraient. Koji ajoute : la formulation des questions change sensiblement les courbes, un produit inconnu donne des réponses incohérentes, des courbes mélangées de segments différents cachent leurs écarts, et les devises et pays rendent les comparaisons difficiles. La méthode sert de point de départ à tester, pas de réponse finale.

## Les quatre questions (formulation de la page de l'université d'État de Pennsylvanie)

1. À partir de quel prix le produit vous paraîtrait-il trop cher pour que vous l'envisagiez ?
2. À partir de quel prix vous paraîtrait-il si bon marché que vous douteriez de sa qualité et ne l'envisageriez pas ?
3. À partir de quel prix commencerait-il à être cher, tout en restant envisageable ?
4. À partir de quel prix serait-ce une affaire, un très bon achat pour l'argent ?

Chaque répondant donne quatre prix, dans l'ordre logique : trop bas < affaire < cher < trop cher. Écarter ou reprendre les réponses qui ne respectent pas cet ordre.

## Construire les courbes

On compte, pour chaque prix de la grille, la part des répondants dont la réponse est :
- « trop bas » : supérieure ou égale au prix (courbe descendante) ;
- « affaire » : supérieure ou égale au prix (descendante) ;
- « cher » : inférieure ou égale au prix (montante) ;
- « trop cher » : inférieure ou égale au prix (montante).
On utilise aussi les courbes inverses : « pas une affaire » = 1 moins « affaire » ; « pas cher » = 1 moins « cher ».

## Lire les croisements : deux conventions

| Point | Convention de la page de l'université de Pennsylvanie | Convention de la page de Koji |
| --- | --- | --- |
| Prix plancher acceptable (point de bon marché limite) | « trop bas » croise « pas une affaire » | « trop bas » croise « cher » |
| Prix plafond acceptable (point de cherté limite) | « trop cher » croise « pas cher » | « affaire » croise « trop cher » |
| Prix où le moins de gens refusent (point optimal) | « trop bas » croise « trop cher » | idem |
| Point d'indifférence | non défini par la page | « affaire » croise « cher » |

La page de Pennsylvanie est elle-même ambiguë sur le plancher (son texte écrit « trop bas » croise « cher », sa description du graphique « pas une affaire » croise « trop bas ») : la colonne de gauche suit la description du graphique. Les deux pages ne donnent pas la même lecture du plancher et du plafond ; on ne sait pas laquelle suit l'article de 1976. Dire laquelle on utilise, ou donner les deux.

## Exemple calculé à la main : 10 répondants, formule « Pro » d'un logiciel (euros par mois)

| N° | Trop bas | Affaire | Cher | Trop cher |
| --- | --- | --- | --- | --- |
| 1 | 15 | 30 | 50 | 60 |
| 2 | 20 | 35 | 55 | 70 |
| 3 | 25 | 40 | 60 | 75 |
| 4 | 30 | 45 | 65 | 80 |
| 5 | 35 | 50 | 70 | 90 |
| 6 | 40 | 55 | 80 | 100 |
| 7 | 45 | 60 | 90 | 110 |
| 8 | 50 | 70 | 100 | 120 |
| 9 | 60 | 80 | 110 | 130 |
| 10 | 70 | 90 | 120 | 150 |

Extraits des courbes (parts de 10 répondants) :

| Prix | Trop bas | Pas une affaire | Affaire | Cher | Pas cher | Trop cher |
| --- | --- | --- | --- | --- | --- | --- |
| 45 | 40 % | 30 % | 70 % | 0 % | 100 % | 0 % |
| 50 | 30 % | 40 % | 60 % | 10 % | 90 % | 0 % |
| 55 | 20 % | 50 % | 50 % | 20 % | 80 % | 0 % |
| 60 | 20 % | 60 % | 40 % | 30 % | 70 % | 10 % |
| 65 | 10 % | 70 % | 30 % | 40 % | 60 % | 10 % |
| 70 | 10 % | 70 % | 30 % | 50 % | 50 % | 20 % |
| 75 | 0 % | 80 % | 20 % | 50 % | 50 % | 30 % |
| 80 | 0 % | 80 % | 20 % | 60 % | 40 % | 40 % |

Croisements (interpolation linéaire quand l'égalité tombe entre deux prix) :
- « trop bas » x « trop cher » : à 60, 20 % contre 10 % ; à 65, 10 % contre 10 % : **65 euros** (prix optimal).
- Convention Pennsylvanie, plancher : « trop bas » x « pas une affaire » : à 45, 40 % contre 30 % ; à 50, 30 % contre 40 % : **47,5 euros**. Plafond : « trop cher » x « pas cher » : à 75, 30 % contre 50 % ; à 80, 40 % contre 40 % : **80 euros**. Plage : 47,5 à 80.
- Convention Koji, plancher : « trop bas » x « cher » : à 55, 20 % contre 20 % : **55 euros**. Plafond : « affaire » x « trop cher » : à 70, 30 % contre 20 % ; à 75, 20 % contre 30 % : **72,5 euros**. Plage : 55 à 72,5.
- Indifférence (« affaire » x « cher ») : à 60, 40 % contre 30 % ; à 65, 30 % contre 40 % : **62,5 euros**.

Lecture : avec dix réponses, c'est une illustration de calcul, pas une étude (la taille d'échantillon utile n'est pas sourcée ici). Un prix prévu de 79 euros tombe dans la plage de la première convention (de justesse) et hors de la seconde. Conclusion honnête : le prix est sur le haut de la zone acceptable ; le tester par de vraies ventes, ou par des conversations qui demandent ce que le client perdrait en n'achetant pas, avant d'y tenir.

## Ce que disent les autres auteurs de cette démarche

Ramanujam et Tacke (d'après la fiche de lecture de Brikman) citent plusieurs façons d'interroger sur le prix (question directe, probabilité d'achat sur une échelle, choix entre ensembles de fonctions, simulation d'achat) et mettent en garde, par la voix du lecteur, contre les réponses sur un comportement futur. Campbell cite son propre travail sur la disposition à payer. Aucune de ces sources ne compare la méthode de Van Westendorp aux autres sur des données.
