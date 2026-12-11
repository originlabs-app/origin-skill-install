# Méthode : clôturer dans l'ordre

Détail chargé seulement si la personne suit la méthode. Principe : on avance du plus mécanique (rapprochements) au plus jugé (provisions), parce que chaque étape alimente la suivante et que le résultat de l'impôt ne se calcule qu'à la fin. Source des règles : plan comptable général, version consolidée au 01/01/2026 (anc.gouv.fr), relue le 18/11/2026 ; Code de commerce L123-12 et L123-14.

Approches voisines, à connaître : l'expert-comptable travaille souvent par cycles (ventes et clients, achats et fournisseurs, trésorerie, stocks, immobilisations, personnel, capitaux et provisions, impôts) plutôt que par écritures, avec une feuille de travail par cycle ; le dirigeant seul gagne à suivre l'ordre ci-dessous. Les deux mènent aux mêmes comptes ; le choix dépend de qui saisit.

## Étape 1 : arrêter la période

- Demander la date de clôture, la durée de l'exercice et si un comptable tient les comptes.
- Vérifier que toutes les factures datées de l'exercice sont saisies, que le dernier relevé de banque de l'exercice est pointé, que la TVA du dernier mois est déclarée.

## Étape 2 : rapprochements

- Banque : écart entre solde du relevé et solde comptable = chèques émis non débités, remises non créditées, frais non saisis. L'écart restant se cherche, il ne se passe pas en résultat.
- Clients et fournisseurs : comparer chaque solde au relevé du tiers ; les écarts viennent d'avoirs, de factures de janvier et de règlements en transit.
- Compte courant d'associé : confirmer le solde avec l'associé, car il sert aussi à l'approbation des comptes.

## Étape 3 : inventaire

- Stocks : comptage physique au dernier jour, ou à une date proche corrigée des mouvements. Feuilles signées par la personne qui compte et par celle qui valorise. Valorisation au coût d'entrée ; pour des articles interchangeables, coût moyen pondéré (à chaque entrée ou sur une période qui ne dépasse pas la durée moyenne de stockage) ou premier entré, premier sorti (code de commerce, L123-18 ; plan comptable, article 213-34).
- Immobilisations : présence, mises au rebut, ventes, biens mis en service dans l'exercice.
- Le Code de commerce (L123-12) impose ce contrôle au moins une fois tous les douze mois.

## Étape 4 : rattachement à la période

Pour chaque contrat, chaque facture reçue après la clôture, chaque prestation non facturée :

1. Quelle période couvre-t-il ? (date de début et de fin)
2. Quelle part est avant la clôture, quelle part est après ?
3. Quel montant, hors taxes ou taxes comprises selon le compte ?

| Situation | Compte | Sens de l'écriture |
| --- | --- | --- |
| Charge payée ou facturée qui couvre l'exercice suivant | 486 (charges constatées d'avance) | Débit 486, crédit du compte de charge |
| Produit facturé ou encaissé qui couvre l'exercice suivant | 487 (produits constatés d'avance) | Débit du compte de produit, crédit 487 |
| Bien reçu ou service rendu, facture pas arrivée | 408 (fournisseurs, factures non parvenues) | Débit charge (HT) et TVA 44586, crédit 408 (TTC) |
| Prestation faite, facture pas émise | 418 (clients, produits non encore facturés), sous-compte 4181 | Débit 418 (TTC), crédit produit (HT) et TVA 44587 |
| Intérêts d'emprunt bancaire courus depuis la dernière échéance | 1648 (1688 pour les autres emprunts et dettes) | Débit 6611, crédit 1648 |
| Congés payés, primes, charges sociales dus à la clôture | 4282, 4286, 4382, 4386 | Débit charge de personnel, crédit charge à payer |

Les écritures de 408, 418, 486 et 487 sont contre-passées à l'ouverture de l'exercice suivant (plan comptable, comptes 408, 418, 486, 487).

## Étape 5 : amortissements

- Plan par immobilisation : valeur, durée, mode linéaire (par défaut), date de mise en service.
- Première année : annuité réduite au temps écoulé depuis la mise en service, compté en jours (Bofip BOI-BIC-AMT-20-10, § 240) ; en pratique, mois de 30 jours sur 360.
- Durée : durée réelle d'utilisation ; une petite entreprise peut retenir dans ses comptes individuels la durée d'usage fiscale (article 214-13). Choix de la durée : fiche `amortir-un-achat-fr`.
- Si un amortissement fiscal plus rapide est utilisé, la différence est un amortissement dérogatoire en résultat exceptionnel (article 214-8).

## Étape 6 : dépréciations

- Créances : lister les clients à risque, justifier chacun (événement précis, relances), calculer la perte probable hors taxe, reclasser la créance au compte 416, constater la dépréciation (68174 / 491).
- Stocks : comparer coût et valeur de vente nette ou cours du jour, article par article ; dépréciation par 68173 / 397 (marchandises).
- Immobilisations : un test seulement s'il existe un indice de perte de valeur (obsolescence, performances inférieures aux prévisions, article 214-15 et 214-16).

## Étape 7 : provisions

Pour chaque risque, poser trois questions : l'obligation existe-t-elle à la clôture ? Est-il probable que cela coûte ? Peut-on estimer le montant avec une fiabilité suffisante ? Trois oui : provision ; le risque seulement possible est mentionné dans l'annexe (articles 322-2, 322-4, 322-5, 322-8). Une provision n'est jamais passée pour une perte d'exploitation future (322-12).

## Étape 8 à 10 : impôt, contrôles, arrêté

- Impôt : après toutes les écritures (fiche `is-acomptes-solde-fr`).
- Contrôles : comptes d'attente soldés, TVA cohérente avec les déclarations, comptes de tiers sans solde anormal, variation de résultat expliquée par rapport à l'exercice précédent.
- Arrêté des comptes, puis liasse, approbation, dépôt (fiches `liasse-2033-fr`, `ag-annuelle-fr`, `depot-comptes-annuels-fr`).

## Ce que le comptable fait et ce que le dirigeant fournit

Quand un expert-comptable tient les comptes, le dirigeant fournit les pièces et les décisions que lui seul peut prendre : valeur de l'inventaire physique, jugement sur les clients douteux, estimation des litiges, intention sur les engagements de l'année suivante. Les écritures sont celles du comptable, la responsabilité de l'arrêté des comptes reste celle de la direction.
