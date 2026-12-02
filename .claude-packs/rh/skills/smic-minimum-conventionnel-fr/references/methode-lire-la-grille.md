# Méthode : lire la grille de salaires de la convention collective

1. **Identifier la convention.** Avec le SIREN de l'entreprise, l'outil `convention_collective` rend le numéro (IDCC) déclaré. Sinon, le numéro figure sur le contrat de travail ou la fiche de paie.
2. **Trouver le texte des salaires minima.** L'outil `convention_article` lit, quand il est ouvert, les articles de la convention sur le thème des salaires minima avec leur date de version ; à défaut, la grille se lit sur Légifrance (base des conventions collectives) ou dans l'avenant de salaires le plus récent.
3. **Repérer le niveau du salarié.** Coefficient, échelon, classification : ils figurent sur la fiche de paie et dans le contrat.
4. **Relever le minimum et sa durée de référence.** Mensuel ou horaire, pour 35 heures ou pour une autre durée (39 heures, 169 heures par mois) ; l'outil proratise.
5. **Vérifier la date.** Les grilles sont revalorisées par avenant, parfois en retard : retenir la dernière version applicable au mois contrôlé.
6. **Noter ce que la convention compte.** Primes incluses ou exclues du minimum : à donner à l'outil prime par prime.

Ce que la personne décide : l'interprétation d'une clause de classification ambiguë. Ce que l'outil ne fait pas : choisir la classification d'un salarié.
