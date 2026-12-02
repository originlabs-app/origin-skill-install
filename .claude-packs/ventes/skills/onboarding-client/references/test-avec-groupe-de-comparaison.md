# Tester une amélioration du démarrage avec un groupe de comparaison

## Avant tout test : l'action peut-elle se payer ?

Calculer l'écart d'équilibre (coût par client divisé par la valeur d'un client gardé), puis le convertir dans l'unité que le test mesure : points de part qui atteint le résultat = écart d'équilibre / écart de départs entre ceux qui n'atteignent pas et ceux qui atteignent (sur ses cohortes passées). Si ce nombre de points dépasse ce qui reste possible (100 % moins la part actuelle), l'action ne se paie pas même dans le meilleur cas : ne pas la tester, chercher une version moins chère (exemple A de `tables-et-exemple-chiffre` : un appel d'une heure et demie demande +87 points, impossible ; un appel de 10 minutes demande +9,7 points).

## Pourquoi un groupe de comparaison

Les clients d'une période ne ressemblent pas à ceux de la suivante : une saison, un canal d'arrivée, un changement de prix ou d'offre peuvent expliquer un écart sans que l'action y soit pour rien. Seuls des clients arrivés **en même temps** et répartis **au hasard** (pile ou face, ou alternance stricte par ordre d'arrivée après un premier tirage, jamais « ceux qui semblent le plus en difficulté ») donnent une comparaison honnête. Un groupe choisi par le vendeur ou par le client lui-même est biaisé : les clients motivés choisissent l'appel.

## Fiche d'un test (à écrire avant)

| Ligne | Contenu |
| --- | --- |
| Hypothèse | Pour [segment], [action] fait passer la part qui atteint le résultat de [x] % à [y] % |
| Geste observable | L'événement daté qui définit le résultat (pas un avis) |
| Groupes | Qui reçoit l'action, qui ne la reçoit pas, comment le hasard est tiré, sur quelles semaines |
| Taille | Clients par groupe d'après la table 3 ; durée pour les réunir au rythme d'arrivée réel, plus l'horizon de lecture des départs |
| Mesures | Part qui atteint le résultat au délai ; départs à l'horizon choisi ; coût réel de l'action |
| Seuil d'équilibre | L'écart d'équilibre converti en points de part qui atteint le résultat (section 1) |
| Issues | Voir ci-dessous |

## Trois issues, seuils écrits avant

L'écart se lit en points de part qui atteint le résultat (groupe action moins groupe de comparaison), avec l'intervalle de Newcombe.

- **Continuer** : l'intervalle exclut zéro et l'écart observé dépasse le seuil d'équilibre.
- **Arrêter** : tout l'intervalle est sous le seuil d'équilibre : même au mieux, l'action ne se paie pas.
- **Second tour** : dans tous les autres cas (intervalle qui contient zéro ou le seuil), un seul changement (la durée, la cible ou la forme de l'action, jamais deux ensemble) et le nombre de clients supplémentaires imposé par la table 3.

Quand les départs du groupe action sont lus à leur tour, la même règle s'applique en points de départs, avec l'écart d'équilibre non converti.

## Petite entreprise : peu de nouveaux clients

Calculer d'abord la durée : clients par groupe (table 3) x 2, divisés par le nombre de nouveaux clients par mois. Un écart de 10 points demande des centaines de clients par groupe ; à quelques clients par mois, c'est hors de portée. Le test réaliste (exemple B) :

1. **Mesurer le résultat proche que l'action vise directement**, pas les départs : pièces et accès complets à 7 jours, premier rendez-vous tenu, première livraison validée. Un écart de départs demande beaucoup plus de clients (table 3 : 30 % contre 20 % de départs, 294 clients par groupe).
2. **Viser un changement fort** : de 30 % à 80 % se démontre avec 15 clients par groupe, de 40 % à 80 % avec 23 (table 3). Si l'action ne peut pas viser un changement de cette taille, ne pas tester : décider sur l'écart d'équilibre.
3. **Alternance stricte par ordre d'arrivée**, sur les mêmes semaines, écrite avant le premier client.
4. **Les départs se lisent client par client** à ce volume, jamais comme une part comparée.
5. **La décision finale est un pari chiffré** quand l'effet sur les départs n'est pas mesurable : « il suffit de garder un client sur 72 pour payer l'action, et l'effet sur les pièces est démontré ». Elle s'écrit comme un pari, pas comme une preuve.

En dernier recours, avant contre après, avec la réserve écrite que la saison et le canal ne sont pas contrôlés : comparer au même mois de l'année précédente si l'activité est saisonnière. Dans tous les cas, ne jamais déclarer un effet dont l'intervalle d'écart contient zéro.

## Saison

Un lancement de test juste avant une période où des clients reviennent d'eux-mêmes gonfle le résultat apparent : le groupe de comparaison l'absorbe, un avant/après non. Dater le test sur le calendrier réel de l'activité.
