# Méthode : contrôler une CA3 déjà remplie

Pour un cabinet ou un DAF qui relit une déclaration préparée par un logiciel ou un
collaborateur. La structure suit le décompte de la notice 3310-NOT-CA3-SD : on recalcule
indépendamment, puis on compare.

1. **Reprendre les montants sources**, pas ceux de la CA3 : bases par taux, achats
   autoliquidés, TVA déductible, crédit reporté de la déclaration précédente.
2. **Passer à `tva_ca3` les totaux saisis** (TVA brute, TVA déductible,
   TVA due, crédit, crédit à reporter) et, si on les a, la TVA lue par vente.
3. **Lire d'abord ce qui est à corriger et les écarts de calcul.** Chaque écart donne la ligne du
   formulaire et la différence entre le montant lu et le montant attendu (positif : montant saisi trop élevé). Quand
   l'écart vaut exactement la TVA autoliquidée, la cause est nommée (autoliquidation non déduite
   ou non collectée). Autres écarts
   fréquents : crédit précédent oublié, ancien taux, remboursement sous le minimum.
4. **Remonter à la cause** : un écart sur la TVA brute vient souvent d'un compte de TVA
   mal paramétré ou d'une opération déclarée dans le mauvais mois (exigibilité).
5. **Faire corriger avant le dépôt** ; après le dépôt, une erreur se régularise sur une
   déclaration suivante ou par une déclaration rectificative, selon le cas (à faire
   confirmer par l'expert-comptable).

Approche concurrente : le **rapprochement annuel** entre le chiffre d'affaires déclaré
en TVA et celui des comptes (contrôle de cohérence de fin d'exercice). Il attrape les
écarts cumulés, mais tard. Les deux se complètent.
