# Méthode : découper puis chiffrer

Une méthode possible, au choix de la personne. Elle suit l'ordre de la paie : les heures d'abord, les montants ensuite, les effets sociaux et fiscaux enfin.

1. **Les heures de chaque semaine.** Demander, semaine par semaine (du lundi au dimanche), les heures réellement travaillées, et la durée du contrat. Un mois de 160 heures ne dit rien tant qu'on ne sait pas comment elles se répartissent.
2. **Le découpage.** Appeler `heures_supplementaires_calculer` : pour chaque semaine, heures normales, heures supplémentaires (huit premières, puis suivantes) et, pour un temps partiel, heures complémentaires (dans le dixième, entre le dixième et le tiers, hors limite).
3. **Le taux.** Demander le taux horaire brut et l'accord applicable. Sans accord, la loi donne 25 % puis 50 % ; avec un accord, le taux est celui de l'accord, au moins 10 %.
4. **Les effets sur la paie.** Lire le montant brut à payer, la réduction de cotisations salariales (ce qui revient au salarié), la déduction patronale (ce qui revient à l'employeur) et la part exonérée d'impôt.
5. **Les alertes.** Une semaine au-delà de 48 heures, une moyenne au-delà de 44 heures sur douze semaines, des heures complémentaires au-delà de la limite ou qui atteignent 35 heures : à corriger avant de payer.

Ce que la personne décide : payer ou donner du repos, appliquer un accord plus favorable, régulariser une durée trop longue. Ce que l'outil ne fait pas : écrire la fiche de paie.

Voix et divergences : certains logiciels de paie lissent les heures sur le mois (mensualisation à 151,67 heures puis heures supplémentaires structurelles) ; l'outil raisonne semaine par semaine, comme le texte.
