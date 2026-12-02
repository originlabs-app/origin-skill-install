# Méthode : échéancier d'une procédure

Une façon de procéder, pas une obligation.

1. **Lister les étapes** de la procédure et, pour chacune, le délai qui la sépare de la suivante
   (durées lues dans le texte applicable, jamais devinées).
2. **Partir de la date réelle** de la première étape (remise de la lettre, signature).
3. **Calculer l'étape suivante à partir de la date obtenue**, en tenant compte de la zone et de la
   nature de chaque délai : les reports ne sont pas les mêmes d'une étape à l'autre.
4. **Ne pas attendre le dernier jour** pour les délais sans report automatique.
5. **Écrire l'échéancier en clair** : étape, date, jour de la semaine, jours écartés.
6. **Le refaire si une date bouge** : le retard d'une étape décale toutes les suivantes.

Pour les procédures de droit du travail côté employeur (essai, rupture conventionnelle,
licenciement, CDD), l'enchaînement complet se calcule d'un coup avec `originskill_delais_rh_calculer`,
zone comprise.

Exemple : rétractation d'une rupture conventionnelle signée le 29 avril 2026. Quinze jours
calendaires : dernier jour le jeudi 14 mai (Ascension), report au vendredi 15 mai. L'étape suivante
se calcule à partir de cette date reportée, pas du 14 mai.
