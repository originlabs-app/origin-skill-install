# Méthode : la note de frais en cinq temps

La structure est la nôtre ; les chiffres viennent du calcul de `notes_de_frais_calculer`. Elle ne reprend le tableau d'aucun auteur. Aucune promesse de résultat : la méthode fait voir
ce qui serait requalifié avant de payer, elle ne change pas les règles.

## Principe

Une note de frais répond à trois questions : combien peut-on rembourser sans cotisations, qu'est-ce qui deviendrait du salaire, et quelle TVA l'entreprise récupère. Elle est sensible à peu de
faits : le statut de la personne, le véhicule (puissance, électrique), le cumul de kilomètres de l'année, le justificatif de chaque frais. On les pose dans cet ordre, on fait calculer, on lit.

## Les étapes

1. **Poser le cadre** : statut (salarié, dirigeant assimilé salarié, dirigeant non salarié), régime de TVA (franchise en base ou non), véhicules (type, puissance fiscale, électrique, personnel ou de l'entreprise),
   effectif et mois de paie si l'on veut dater les cotisations. Si le statut est inconnu, le dire : c'est la première question.
2. **Poser les déplacements** : date (AAAA-MM-JJ), kilomètres, véhicule. Indiquer les kilomètres déjà faits dans l'année avant la liste et ce que l'entreprise verse au kilomètre. Mettre à part les trajets
   domicile-travail.
3. **Poser les frais** : nature (repas, hébergement, carburant d'un véhicule de l'entreprise, péage, stationnement), montant TTC, taux de TVA lu sur le justificatif, situation du repas, zone et rang du mois de
   séjour pour une nuit, justificatif oui ou non, facture au nom de l'entreprise oui ou non.
4. **Faire calculer**, puis lire dans cet ordre : le total non soumis à cotisations, le total requalifié, le reste à confirmer, la TVA récupérable (et ce qu'elle deviendrait avec les justificatifs), puis le détail
   ligne par ligne.
5. **Décider** : retrouver les justificatifs qui manquent (l'outil dit combien ils exonèrent), baisser un taux au kilomètre ou verser la part au-dessus du barème comme un salaire, faire mettre les factures au nom de
   l'entreprise, dater le paiement des cotisations sur la part requalifiée. La décision reste à la personne.

## Ce qu'elle ne fait pas

Elle ne juge pas qu'un déplacement est professionnel, ne vérifie pas les 50 km et 1 h 30 d'un grand déplacement, ne calcule ni le montant des cotisations ni l'impôt sur le revenu, et ne rédige aucune note de frais.

## Limite assumée

Les valeurs sont celles de 2026 (limites de l'Urssaf) et du barème des dépenses de 2025. Un frais daté d'une autre année n'est pas calculé ; une revalorisation du barème ou de nouvelles limites changeraient les
chiffres : la réponse le dit dans `prudence` quand elle le sait.
