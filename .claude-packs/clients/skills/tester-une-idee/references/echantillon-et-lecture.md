# Taille d'échantillon et lecture d'un résultat

Sommaire : pourquoi le hasard compte, intervalle exact, règle des trois, table de lecture, pouvoir de détection, erreurs de lecture.

Aucun des auteurs lus ne donne de formule d'échantillon. Ce qui suit est du calcul de probabilités standard (loi binomiale), refait à la main pour la fiche. Les chiffres sont des ordres de grandeur pour des tests de pré-vente ou de clic, pas des garanties.

## Le principe

Si vous contactez 200 personnes et que 5 paient, votre taux observé est 2,5 %. Le vrai taux, celui que vous auriez en contactant tout le marché, est inconnu : le hasard de qui a répondu décale le résultat. Plus l'échantillon est petit, plus la fourchette plausible est large. On la donne par un intervalle exact à 95 % (méthode de Clopper et Pearson).

## Table de lecture (taux observé, intervalle exact à 95 %)

| Résultat | Taux observé | Fourchette plausible du vrai taux |
| --- | --- | --- |
| 2 sur 50 | 4,0 % | 0,5 % à 13,7 % |
| 3 sur 40 | 7,5 % | 1,6 % à 20,4 % |
| 5 sur 200 | 2,5 % | 0,8 % à 5,7 % |
| 8 sur 200 | 4,0 % | 1,7 % à 7,7 % |
| 7 sur 100 | 7,0 % | 2,9 % à 13,9 % |
| 12 sur 200 | 6,0 % | 3,1 % à 10,2 % |
| 15 sur 300 | 5,0 % | 2,8 % à 8,1 % |

Lecture : avec 50 personnes, 2 paiements ne disent presque rien : le vrai taux peut aussi bien être 1 % que 13 %. Pour être sérieux sur un taux de quelques pour cent, viser au moins 150 à 200 personnes réellement contactées.

## Règle des trois : zéro réussite

Si personne n'agit sur n personnes, le vrai taux est, au niveau de confiance de 95 %, au plus d'environ 3 divisé par n. Valeurs exactes : n = 30, 11,6 % (la règle donne 10 %) ; n = 100, 3,6 % (3 %) ; n = 200, 1,8 % (1,5 %). Zéro sur 30 ne ferme donc pas la porte à un taux de 10 % ; zéro sur 200 la ferme pour un seuil de succès de 3 % ou plus.

## Le piège du seuil égal à l'espérance

Un test à 200 personnes avec seuil de succès de 8 (4 %). Si le vrai taux est exactement 4 %, la probabilité d'atteindre 8 ou plus est de 55 % : une pièce à pile ou face. S'il est de 6 %, elle monte à 92 %. S'il est de 2,5 %, elle tombe à 13 %. Conséquence : un seuil de succès doit être le minimum qui rend l'offre viable, et il ne faut pas lire un résultat proche du seuil comme net. Un seuil d'arrêt bas (ici 2 sur 200, soit 1 %) protège contre l'illusion inverse : si le vrai taux est de 4 %, la probabilité de n'avoir que 2 ou moins est de 1,2 %.

## Entretiens : un autre calcul

Un entretien n'estime pas un taux. Il sert à trouver ce qui existe. Probabilité de ne jamais rencontrer un problème qui touche 30 % du public : 16,8 % avec 5 entretiens, 5,8 % avec 8, 2,8 % avec 10. Ce calcul suppose des personnes tirées au hasard : avec des proches, il ne vaut plus. Voir `entretiens-qui-ne-mentent-pas`.

## Erreurs de lecture fréquentes

- **Chercher le segment gagnant après coup.** Si 4 des 5 acheteurs viennent d'un groupe de 80 contactés sur 200, la probabilité que 4 acheteurs sur 5 au moins tombent dans ce groupe par pur hasard (il pèse 40 % de l'échantillon) est de 8,7 %, environ une fois sur onze. Un tel tri ne prouve rien : il fournit une hypothèse à tester sur de nouvelles personnes, avec un seuil écrit d'avance.
- **Baisser le seuil après coup.** Le seuil se fixe avant ; sinon tout résultat « réussit ».
- **Compter des gens qui ne sont pas la cible** (proches, collègues, curieux).
- **Mélanger les canaux** et conclure sur la moyenne.
- **Comparer à un chiffre de référence sans source.** Des taux de conversion moyens circulent ; aucune source primaire n'a été relevée pour la fiche. Calculer son propre seuil à partir de son économie.
- **Confondre résultat statistique et décision.** Un intervalle étroit ne dit pas qu'il faut lancer : cela dépend des coûts et de l'alternative (voir `prix-et-marge`).
