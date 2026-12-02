# Formules et mesures

Table des matières : 1. Attrition en clients ; 2. Attrition en revenu ; 3. Rétention brute et nette ; 4. Conversions ; 5. Durée de vie et valeur ; 6. Cohortes ; 7. Cas sans contrat ; 8. Ce que valent un point et un pas.

## 1. Attrition en clients

`attrition = clients de début de période partis pendant la période / clients de début de période`.
Les clients arrivés pendant la période ne comptent pas au dénominateur, et ceux qui sont arrivés puis repartis dans la même période se comptent à part (sinon on gonfle ou on cache le chiffre). Toujours dire la période : mois, trimestre, année.

## 2. Attrition en revenu

`attrition brute en revenu = (revenu perdu par départs + revenu perdu par baisses) / revenu de début de période`.
Elle diffère de l'attrition en clients dès que les clients ne pèsent pas pareil. Exemple : 200 clients, 40 partent (20 %), mais ce sont les plus petits et ils pèsent 12 000 sur 100 000 de revenu : 12 % en revenu. L'inverse est possible et plus grave : perdre 2 gros clients sur 200 (1 % en clients) peut peser 15 % du revenu. Donner les deux.

## 3. Rétention brute et nette du revenu

- Rétention brute = (revenu de début - départs - baisses) / revenu de début. Ne dépasse jamais 100 %.
- Rétention nette = (revenu de début - départs - baisses + montées en gamme des mêmes clients) / revenu de début. Peut dépasser 100 %. Exclut tout revenu de clients nouveaux.
- Exemple : début 100 000, départs 12 000, baisses 4 000, montées 9 000. Brute = 84 000 / 100 000 = 84 %. Nette = 93 000 / 100 000 = 93 %.
- Une rétention nette élevée peut cacher une brute mauvaise (les gros clients montent en gamme, les petits partent) : lire les deux.

## 4. Conversions exactes

- annuelle = 1 - (1 - m)^12 ; mensuelle = 1 - (1 - a)^(1/12).
- Table : 1 % par mois = 11,36 % par an ; 2 % = 21,53 % ; 3 % = 30,62 % ; 5 % = 45,96 %. Le raccourci 12 x m donne 12, 24, 36, 60 % : faux d'autant plus que m est grand.
- Sens inverse : 10 % par an = 0,874 % par mois ; 20 % = 1,842 % ; 30 % = 2,929 %.
- La raison : on ne perd chaque mois que la part des clients restants, pas des clients de départ.

## 5. Durée de vie et valeur

- Durée de vie moyenne ≈ 1 / m (en mois si m est mensuel), exacte si l'attrition est constante.
- Valeur de vie en marge ≈ revenu mensuel x marge brute / m. Avec 250 euros et 70 % : à 2 %, 8 750 euros ; à 1 %, 17 500 euros.
- Avec actualisation mensuelle `d` : revenu mensuel x marge / (m + d). Avec d = 1 % par mois : 5 833 euros à 2 %, 8 750 euros à 1 %. L'écart entre scénarios se réduit (de x2 à x1,5) : dire si l'on actualise.
- Limite : l'attrition n'est jamais constante (les nouveaux partent plus vite). Pour décider, préférer les courbes de cohorte à `1 / m`.

## 6. Cohortes

Regrouper les clients par mois d'arrivée ; relever la part encore présente au mois 1, 3, 6, 12. Une courbe qui chute puis s'aplatit dit « problème de démarrage » ; une courbe qui descend régulièrement dit « usure ou concurrence » ; une courbe qui fait un palier au renouvellement dit « décision annuelle » (agir avant la date).
Piège de la moyenne : 100 jeunes clients à 5 % par mois et 300 anciens à 1 % donnent (5 + 3) / 400 = 2 % de moyenne. Si la base devient 200 jeunes et 200 anciens, la moyenne monte à 3 % sans que personne ait changé de comportement.
À 5 % par mois, il reste 85,7 % des jeunes au bout de 3 mois, 73,5 % à 6 mois, 54,0 % à 12 mois ; à 1 % par mois, 88,6 % des anciens restent à 12 mois.

## 7. Cas sans contrat (achats répétés)

Il n'y a pas de résiliation à observer : fixer une règle (« parti = aucun achat depuis N mois », N lu sur la propre distribution des délais entre deux achats de ses clients : voir `donnees-du-client`) et la garder pour toutes les cohortes. Beaucoup de « partis » ne le sont pas : ils achètent rarement ; aucun N n'est donné d'avance.

## 8. Ce que valent un point et un pas

- Un point d'attrition mensuelle en moins : voir `exemple-chiffre`.
- La valeur d'un point dépend du point de départ : de 2 % à 1 %, la durée de vie x2 ; de 5 % à 4 %, x1,25 (20 à 25 mois) ; de 10 % à 9 %, x1,11.
- Comparer avec le coût du point : programme d'accompagnement, relance de paiement, remises. Un point n'est « rentable » que si son coût annuel est inférieur au gain en marge qu'il apporte.
