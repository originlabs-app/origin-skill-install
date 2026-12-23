# Méthode : prioriser un portefeuille d'impayés

Pour un cabinet comptable ou un credit manager qui suit des dizaines de factures en retard.
Classer avant de relancer évite de passer du temps sur les petites sommes pendant qu'une grosse
créance approche de la prescription.

## Étapes

1. Passer toutes les factures d'un même client en une fois à `penalites_retard` (`factures`) :
   l'outil rend le reste dû, le total réclamable et la date de prescription de chacune.
   L'outil compte cette date depuis l'échéance, le dit dans sa réponse et ne lit pas de date
   d'achèvement : pour des travaux ou un service achevés avant
   l'échéance, la recompter depuis l'achèvement, donc plus tôt, avant de classer.
2. Classer les clients selon trois critères, dans l'ordre choisi par la personne :
   - **montant** restant dû ;
   - **ancienneté** du retard (nombre de jours) ;
   - **prescription** proche (moins d'un an restant : priorité absolue).
3. Choisir l'étape de la relance graduée pour chaque client (voir la méthode « relance graduée »).
4. Revoir le classement à chaque paiement reçu : les pénalités courent sur le reste dû.

## Variante

Certains segmentent d'abord l'encours : les plus gros clients suivis un par un, les autres par
relances automatiques. La priorisation ci-dessus reste valable à l'intérieur de chaque groupe.
