# Méthode : noter les chantiers (RICE, ICE, coût du retard)

## Étapes

1. Lister les chantiers, un par ligne, dits comme un problème ou un résultat plutôt que comme une fonction.
2. Choisir le score selon la situation (voir `choisir-sa-methode`). Écrire les échelles avant de noter.
3. Faire noter chaque facteur par la personne la mieux placée (la portée par celui qui voit les données, l'effort par celui qui construit), et si possible par deux personnes séparément.
4. Calculer, classer, puis comparer avec l'intuition : pour chaque écart, chercher lequel des deux a tort. Documenter la raison.
5. Faire un second classement par une autre méthode quand une date compte (coût du retard divisé par la durée) et regarder ce qui bouge.
6. Énumérer les combinaisons de chantiers qui tiennent dans la capacité donnée et les chiffrer toutes : capacité consommée, marge restante, valeur attendue. Ne jamais dépasser la capacité sans le dire et le chiffrer.
7. Trancher à voix haute : ce que le score ne voit pas (dépendances, date butoir, stratégie, risque). Si un fait décisif manque, donner la décision pour chaque cas puis poser la question.

## RICE (Sean McBride, Intercom, 5 janvier 2018)

Score = Portée x Impact x Confiance / Effort. La formule est dans l'article sous forme d'image ; le texte dit que l'impact est multiplié et que l'effort divise.

| Facteur | Échelle d'origine |
| --- | --- |
| Portée | Nombre de personnes ou d'événements par période ; l'équipe de l'auteur compte les clients touchés en un trimestre |
| Impact | 3 massif, 2 fort, 1 moyen, 0,5 faible, 0,25 minimal |
| Confiance | 100 % haute, 80 % moyenne, 50 % basse ; en dessous de 50 % c'est un coup de dé |
| Effort | Personnes-mois, nombres entiers, 0,5 si bien moins d'un mois |

Exemple de l'article, refait : portée 450, impact 3, confiance 100 %, effort 2 donne 450 x 3 x 1 / 2 = 675. Deuxième projet : 2 000 x 1 x 0,8 / 4 = 400. Troisième : 800 x 2 x 0,5 / 1 = 800. Le troisième passe devant, malgré une confiance basse, parce que l'effort est d'un mois.

Réserves de l'auteur : l'impact se mesure mal ; les échelles sont les siennes, la personne peut changer d'objectif (par exemple chercher des clients gagnés plutôt que des clients touchés) ; le score n'est pas une règle absolue (dépendances, fonctions indispensables). Les échelles d'origine ne sont pas à changer sans le dire.

Pièges du calcul : la portée de deux chantiers doit porter sur la même période et la même unité ; l'impact d'un chantier à fort effet sur peu de clients se note par client ; la confiance sanctionne l'ignorance, ce qui favorise les chantiers déjà connus et défavorise les paris.

## ICE (Sean Ellis)

Impact, Confiance, Facilité, chacune de 1 à 10. Les pages lues sont secondaires et ne s'accordent pas : une fait la moyenne des trois notes, une autre les multiplie, une troisième ne fixe pas d'échelle et conseille des plages courtes (1 à 3 ou 1 à 5). L'original d'Ellis n'est pas lu. Réserves relevées dans ces pages : deux personnes notent différemment ; la facilité n'est pas définie sans règle écrite ; la première note dite influence les suivantes ; aucune portée. Bonne pratique : définir par écrit ce que vaut un 3 et un 8 pour chaque facteur, noter à l'aveugle, puis comparer.

À retenir : ICE note une facilité (plus c'est facile, plus c'est haut), RICE divise par un effort (plus c'est dur, plus le score baisse) et ajoute la portée. Les scores des deux ne sont pas comparables entre eux.

## Coût du retard et WSJF

- **Coût du retard** (Reinertsen, livre non lu ; la citation « si vous ne quantifiez qu'une chose, quantifiez le coût du retard » est donnée par une page de Scaled Agile) : l'argent perdu par unité de temps de retard. Une page lue donne la forme : coût par unité de temps x temps de retard (par exemple une équipe de six à 2 000 € par personne et par semaine retardée de quatre semaines coûte 2 000 x 6 x 4 = 48 000 €).
- **Coût du retard divisé par la durée** : on classe par le quotient décroissant. Exemple d'une page d'Emergn : trois fonctions à 1, 4 et 5 € par semaine pour 5, 1 et 2 semaines donnent 0,2, 4 et 2,5 ; l'ordre 4, 5, 1 coûte 8 € de retard cumulé contre 50 € dans l'ordre d'arrivée.
- **WSJF de SAFe** : coût du retard relatif / durée relative ; le coût du retard réunit valeur pour l'utilisateur et l'entreprise, criticité dans le temps, réduction de risque ou ouverture d'opportunité. Notation en points relatifs (échelle de SAFe non relue). Différence avec Reinertsen : des points au lieu d'euros.
- **Profils de coût du retard** : certains chantiers coûtent autant chaque semaine, d'autres rien jusqu'à une date puis beaucoup (contrat, salon, loi). Le quotient ne vaut que pour les premiers ; les seconds se placent par leur date de début au plus tard.
- Limite : un coût du retard en euros est une estimation. Deux personnes diront des chiffres très différents. L'utile est de les obliger à dire pourquoi, et de voir si le classement résiste à des chiffres changés de moitié.
