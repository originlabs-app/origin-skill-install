# Méthode : comparer au coût réel

Une méthode possible, au choix de la personne. Elle met toutes les options sur la même base : ce que chacune coûte, par mois d'usage.

1. **La durée d'usage.** Combien de mois l'équipement servira-t-il avant d'être revendu ou rendu ? C'est le fait qui décide de tout : appeler `acheter_ou_louer_comparer` avec `duree_utilisation_mois`.
2. **Les options.** Donner pour chacune ses chiffres : prix d'achat, taux et durée du crédit (apport, frais, assurance), loyer et durée du crédit-bail (premier loyer majoré, prix de l'option d'achat), loyer et durée de la location (entretien inclus ou non).
3. **Ce que le bien vaut à la fin.** Une valeur de revente prudente, hors taxes. Sans elle, le bien est supposé sans valeur.
4. **L'impôt.** Pour une société à l'impôt sur les sociétés : `impot` = is, la durée d'amortissement usuelle du bien et, si le bénéfice est faible, le taux de 15 % sous conditions. L'outil rend alors le coût après impôt avec un taux unique : si le bénéfice est proche de 42 500 euros, recalculer l'économie en deux tranches (15 % puis 25 %) à la main et le dire.
5. **Le temps.** Donner un taux d'actualisation (ce que rapporterait l'argent placé) fait apparaître l'avantage de payer plus tard ou de déduire plus tôt.
6. **Lire le classement.** Le coût net par mois d'usage, l'argent sorti le premier jour, les intérêts payés, l'impôt économisé.

Ce que la personne décide : l'option qu'elle retient, la durée d'usage, la valeur de revente. Ce que l'outil ne fait pas : valider le traitement fiscal d'une voiture particulière ni négocier le contrat.
