# Méthode : contrôle d'un lot de factures par sondage

Source : la norme d'exercice professionnel NEP 530 « Sélection des éléments à contrôler
et sondages en audit » (homologuée par arrêté, reprise de la norme internationale ISA 530).
Nous en reprenons l'idée, en nos mots, pour un cabinet ou un service comptable qui ne
peut pas relire chaque facture.

1. **Définir le lot** : un client, une période, un sens (émises ou reçues).
2. **Tout contrôler là où le risque est fort** : factures de gros montant, nouveaux
   fournisseurs, avoirs, autoliquidation, factures sans TVA.
3. **Sonder le reste** : un échantillon tiré au hasard ou à intervalle régulier.
4. **Passer chaque facture retenue dans `facture_verifier`** et noter les verdicts.
5. **Extrapoler prudemment** : une erreur répétée sur l'échantillon (par exemple
   l'indemnité de 40 EUR absente) signale un modèle de facture à corriger à la source,
   chez l'émetteur.

Approche concurrente : le **contrôle exhaustif automatisé** (tout passer dans l'outil).
Possible quand les factures arrivent déjà structurées, ce que la réforme de la facture
électronique généralise ; le sondage reste utile pour les pièces papier ou PDF.

La taille de l'échantillon relève du jugement professionnel ; la méthode ne fixe aucun
chiffre.
