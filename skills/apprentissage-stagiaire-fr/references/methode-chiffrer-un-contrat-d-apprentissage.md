# Méthode : chiffrer un contrat d'apprentissage

Une méthode possible, au choix de la personne. Elle suit les questions dans l'ordre où elles changent le chiffre.

0. **Le type de contrat.** « Alternance » peut être un contrat d'apprentissage ou de professionnalisation : si le type n'est pas dit, donner les deux minimums et le demander (grille de professionnalisation dans la fiche).
1. **L'éligibilité.** Date de naissance et début du contrat : seize ans au moins et vingt-neuf ans révolus au plus au début ; durée de six mois à trois ans (ou indéterminée avec une période d'apprentissage). Hors de ces limites, des dérogations existent : l'outil les signale sans les calculer.
2. **Le pourcentage du mois.** Appeler `apprentissage_stage_calculer` avec `type_contrat: apprentissage`. Lire l'année d'exécution (comptée depuis le début du contrat, pas depuis l'année de formation), la tranche d'âge retenue pour le mois (la hausse d'âge prend effet le premier jour du mois qui suit l'anniversaire), le pourcentage et le salaire minimum mensuel brut. Le taux horaire est le Smic horaire du mois multiplié par ce pourcentage : le recalculer, jamais le reprendre d'un exemple.
3. **Le minimum conventionnel.** À partir de 21 ans, demander la convention collective et son minimum pour l'emploi : le pourcentage s'applique au plus élevé du SMIC et du minimum conventionnel ; avant 21 ans, au SMIC seul. Les outils de convention collective du connecteur aident à identifier la convention ; la grille se lit dans le texte.
4. **Le calendrier.** Lire les périodes de pourcentage sur toute la durée : changements d'année du contrat et d'âge. Prévoir les hausses dans le budget.
5. **L'aide.** Donner la date de signature, l'effectif, le niveau du diplôme ; lire le montant et ses conditions. L'aide est versée mensuellement la première année.

Ce que la personne décide : une rémunération supérieure au minimum, la durée du contrat. Ce que l'outil ne fait pas : le net de l'apprenti (les exonérations de cotisations ne sont pas relevées) ni le contrat. Les limites d'exonération de l'apprenti (50 % du SMIC pour les cotisations salariales, la CSG et la CRDS ; impôt sur le revenu jusqu'au SMIC annuel) sont dans la fiche.

Voix et divergences : certaines conventions collectives fixent des rémunérations d'apprentis plus élevées que le minimum légal ; l'outil donne le plancher légal et le minimum conventionnel s'il est transmis.
