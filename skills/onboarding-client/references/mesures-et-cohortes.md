# Définir le premier résultat, mesurer, lire par cohorte et par segment

## 1. Définir le premier résultat

1. Demander au client ce qu'il voulait obtenir en achetant (ses mots, pas les nôtres).
2. Le traduire en un événement daté que l'on peut sortir de ses données : une ligne par client, une date.
3. Écrire le délai comme un objectif : « pour [segment], [résultat] en [jours] ». Le délai se règle sur les délais passés de la personne (voir 3), ou à défaut sur le délai promis à la vente.
4. Le statut « démarré » ne change que sur l'événement, jamais sur l'écoulement du délai.
5. Un événement facile (connexion, profil rempli) est écarté sauf s'il passe le test de la section 4.

## 2. Le fichier minimal

Une ligne par client arrivé : identifiant, date d'arrivée, segment, canal, date du premier résultat (vide si pas encore), date de départ (vide si toujours là), date de la première échéance de paiement. Contrôler : doublons, comptes d'essai internes, clients arrivés trop récemment pour être observés au délai voulu (les sortir du calcul et le dire).

## 3. Ordre des calculs

1. Cohorte : tous les clients arrivés pendant le mois (ou la période regroupée) ; c'est le dénominateur.
2. Clients observables : ceux arrivés depuis plus longtemps que le délai étudié (délai de résultat, puis horizon de lecture des départs).

   L'horizon de lecture des départs se choisit une fois : la fin de la première période payée ou de l'engagement ; sans engagement, la durée que la personne choisit (par exemple 90 jours), la même pour toutes les cohortes.
3. Part qui atteint le résultat au délai : atteints dans le délai / observables.
4. Délai de chaque client qui atteint ; le milieu (médiane) et le délai des trois quarts d'entre eux ; dire aussi la part qui n'y est jamais arrivée.
5. Départs avant l'horizon, en deux lignes : parmi ceux qui ont atteint le résultat, parmi ceux qui ne l'ont pas atteint.
6. Intervalle de Wilson de chaque part (table 1), intervalle de Newcombe de chaque écart.
7. Recomposer le total : somme des segments égale le total, sinon une erreur est cachée.
8. Contrefactuel : les départs actuels sont la référence ; tout gain se calcule contre eux, jamais contre zéro départ.
9. Durée : pour atteindre un volume (clients gardés en plus, clients d'un test), diviser le volume par le rythme d'arrivée réel du segment, et convertir en mois sur le calendrier.

## 4. Le premier résultat est-il bien choisi ?

Croiser « atteint le résultat / non » avec « parti avant l'horizon / resté » sur les cohortes passées. Si l'intervalle de Newcombe de l'écart de départs entre les deux lignes exclut zéro, le résultat est un bon indicateur sur ce métier (deux intervalles qui se chevauchent ne suffisent pas à l'écarter). Sinon : avec beaucoup de clients, en choisir un plus proche de ce que le client veut ; avec peu, l'indicateur n'est ni confirmé ni écarté. Un lien n'est pas une cause : les clients motivés atteignent le résultat plus vite et restent plus longtemps pour la même raison.

## 5. Le délai d'alerte

Regrouper les clients passés par délai écoulé depuis l'arrivée (par exemple par semaine). Pour chaque palier, comparer les départs ultérieurs de ceux qui n'ont pas encore atteint le résultat et de ceux qui l'ont atteint. Le premier palier où l'intervalle de l'écart exclut zéro est le délai d'alerte ; le confirmer sur des cohortes qui n'ont pas servi à le choisir, car tester palier après palier finit par trouver un écart par hasard. Si aucun palier ne passe faute de clients, le dire et prendre le délai promis à la vente.

## 6. Une moyenne qui cache deux segments

Exemple A de `tables-et-exemple-chiffre` : 64 % de clients atteignent le résultat au total ; 52 % chez les petits comptes, 88 % chez les grands. Agir « sur le démarrage » en général serait une erreur : c'est le segment des petits comptes qui échoue, et la question devient ce qui diffère entre les deux (accompagnement, taille, canal, formule).

## 7. Peu de clients

Quand l'intervalle de Wilson est plus large que l'écart qui changerait la décision (à 20 clients, environ 20 points de chaque côté, table 1), les parts sont des indications. Regrouper les cohortes sur une période plus longue ; passer à la lecture client par client (une ligne par client, la date de chaque étape, le point de ralentissement) ; ne rien conclure qui change une décision d'investissement.
