# Méthode : libérer de la trésorerie

Une méthode possible, au choix de la personne. Elle classe les leviers par euros libérés, puis vérifie qu'ils sont permis.

1. **Mesurer un jour.** Appeler `bfr_calculer` : l'outil rend ce que vaut un jour de délai client et un jour de délai fournisseur. Un jour de délai client vaut le chiffre d'affaires toutes taxes comprises divisé par 365.
2. **Chiffrer le gain voulu.** Donner `gain_delai_clients_jours` (par exemple 10 jours plus tôt) ou `allongement_delai_fournisseurs_jours` : l'outil rend la trésorerie libérée.
3. **Séparer délai convenu et retard.** Donner le délai convenu avec les clients et sa façon de compter : l'outil dit s'il respecte la limite légale (60 jours après la facture, 45 jours fin de mois) et ce que les retards constatés immobilisent. Les retards se traitent par la relance, le délai du contrat par la négociation : ce ne sont pas les mêmes leviers.
4. **Vérifier la loi avant de négocier un délai fournisseur.** Un délai fournisseur au-delà de 60 jours après la facture n'est pas permis entre professionnels.
5. **Comparer au coût du financement.** Donner le taux du découvert ou du crédit court terme : l'outil rend ce que coûte chaque année le besoin à financer, donc ce que vaut de le réduire.

Ce que la personne décide : quels clients relancer, quels contrats renégocier, ce qu'elle peut demander à ses fournisseurs. Ce que l'outil ne fait pas : rédiger un courrier de relance ni négocier à sa place. La relance d'un impayé relève de la fiche `relances-impayes-fr`.
