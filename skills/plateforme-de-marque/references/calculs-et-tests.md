# Calculs, tables et test

Tous les nombres de cette annexe ont été calculés puis vérifiés.

## Intervalle de Wilson, 95 %, bilatéral

Pour k succès sur n essais, p = k/n, z = 1,96 :
- centre = (p + z^2/(2n)) / (1 + z^2/n)
- demi-largeur = z x racine(p(1-p)/n + z^2/(4n^2)) / (1 + z^2/n)

On le préfère à « p plus ou moins 1,96 x racine(p(1-p)/n) », qui donne des bornes négatives ou nulles à petit effectif.

| Observé | Intervalle |
| --- | --- |
| 0 sur 20 | 0 % à 16,1 % |
| 0 sur 30 | 0 % à 11,4 % |
| 0 sur 50 | 0 % à 7,1 % |
| 0 sur 100 | 0 % à 3,7 % |
| 1 sur 20 | 0,9 % à 23,6 % |
| 3 sur 20 | 5,2 % à 36,0 % |
| 5 sur 30 | 7,3 % à 33,6 % |
| 10 sur 30 | 19,2 % à 51,2 % |
| 2 sur 50 | 1,1 % à 13,5 % |
| 6 sur 50 | 5,6 % à 23,8 % |
| 12 sur 50 | 14,3 % à 37,4 % |
| 20 sur 50 | 27,6 % à 53,8 % |
| 10 sur 100 | 5,5 % à 17,4 % |
| 20 sur 100 | 13,3 % à 28,9 % |

## Zéro succès sur n

Borne haute unilatérale à 95 % : 1 - 0,05^(1/n), proche de 3/n. 0 sur 10 : 25,9 % ; sur 20 : 13,9 % ; sur 50 : 5,8 % ; sur 100 : 3,0 % ; sur 200 : 1,5 %. Lecture : « 0 réponse sur 50 » exclut seulement un vrai taux au-dessus d'environ 6 %.

## Comparer deux versions

Test exact de Fisher, bilatéral (sens du test : bilatéral, car on ne sait pas d'avance que la nouvelle version est meilleure ; un test unilatéral n'est permis que si le sens est écrit avant). Exemples :
- 6 sur 50 contre 12 sur 50 : p = 0,192, intervalles qui se chevauchent : pas de conclusion.
- 4 sur 30 contre 9 sur 30 : p = 0,209 : pas de conclusion.
- 6 sur 100 contre 15 sur 100 : p = 0,063 : indice, second tour.

Taille par version pour distinguer deux taux (erreur de 5 %, puissance de 80 %, approximation normale, conventions usuelles à dire) : 1,5 % contre 2 % : environ 10 800 ; 1,5 % contre 3 % : environ 1 530 ; 1,5 % contre 1,575 % (hausse de 5 %) : environ 422 000. Diviser par les visites mensuelles pour obtenir la durée : à 1 200 visites par mois partagées entre deux versions, 422 000 par version font 704 mois (près de 59 ans). Si le trafic du dirigeant ne le permet pas, le test sur le site est inadapté : choisir un geste plus fréquent (réponse à un message court) ou des entretiens.

## Trois issues, seuils tirés du point mort

Écart nécessaire = demandes en plus par mois (calcul de refonte) / volume mensuel prévu sur le canal testé.
- Continuer : borne basse de la nouvelle version moins borne haute de l'ancienne au moins égale à l'écart nécessaire.
- Arrêter : borne haute de la nouvelle moins borne basse de l'ancienne en dessous de l'écart nécessaire.
- Second tour : sinon, une seule variable changée.

Exemple : 0,87 demande en plus par mois, 40 envois par mois, écart nécessaire 2,2 points. 6 sur 50 contre 12 sur 50 : 14,3 - 23,8 < 0 et 37,4 - 5,6 = 31,8 : second tour. 2 sur 50 contre 20 sur 50 : 27,6 - 13,5 = 14,1 : continuer. Avec 50 envois par version, seul un très grand écart permet de continuer.

## Refonte : ordre et exemple

Voir la fiche. Exemple rejoué : coût 8 760 €, marge à gagner 365 € par mois, 0,26 client en plus par mois, 0,87 demande en plus par mois, 4,8 % de 18 demandes. Agenda plein : 5,4 clients par mois, 68 € de marge en plus par client (4,8 % de 1 400 €).

## Moyenne qui cache deux segments

Avant : mobile 9/900 (1,00 %, Wilson 0,5 à 1,9 %), ordinateur 45/1 100 (4,09 %, 3,1 à 5,4 %), global 2,70 %. Après : mobile 14/1 500 (0,93 %, 0,6 à 1,6 %), ordinateur 36/500 (7,20 %, 5,2 à 9,8 %), global 2,50 %. Fisher : ordinateur p = 0,013, mobile p = 1,0. Le global baisse, l'ordinateur monte, le mobile ne bouge pas : le mélange du trafic a changé.
