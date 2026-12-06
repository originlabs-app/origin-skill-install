# Méthode : chiffrer l'intérêt d'une holding

Une méthode possible, au choix de la personne. Elle commence par ce qui décide du régime fiscal (la part du capital), puis suit l'argent.

1. **Les conditions.** Part du capital détenue par la holding (5 % au moins), conservation de deux ans, intégration fiscale à 95 % : appeler `holding_comparer` et lire l'état de chaque condition.
2. **La remontée.** Dividendes reçus par la holding pendant son exercice (annuels pour un exercice de douze mois), part de la personne, date de paiement : calculer l'impôt de la holding (quote-part moins frais déductibles, taux de 15 % jusqu'à 42 500 € si les conditions sont remplies, sinon 25 % ; plafond ramené à la durée d'un exercice plus court, jours restants divisés par 30 ; au-delà de douze mois, calcul par période d'imposition), la trésorerie conservée, ce que la personne garde sans holding (seul ce qui est sorti est imposé). Donner à l'outil les conditions du taux réduit (chiffre d'affaires ramené à douze mois, capital libéré, détention à 75 % : il les prend sur déclaration) et la durée de l'exercice de la holding : sans elles, il rend les deux taux et retient douze mois. Le seuil des coûts fixes reste annuel.
3. **Le coût de la redistribution.** Si la holding redistribue tout, lire la perte par rapport à une distribution directe.
4. **Les coûts fixes.** Donner le devis d'une société de plus : lire le montant de dividendes à partir duquel la trésorerie conservée les couvre.
5. **L'autre voie.** Option pour le barème et, pour un gérant majoritaire de SARL, cotisations sur dividendes au-dessus de 10 % du capital : chiffrer avec le taux marginal et le capital donnés.
6. **Le projet.** Réinvestir dans la holding (immobilier, autre activité), garder la trésorerie, préparer une cession : la décision n'est pas fiscale seule.

Ce que la personne décide : créer ou non la holding, ce qu'elle en fait. Ce que l'outil ne fait pas : valider l'abus de droit ni rédiger les statuts.
