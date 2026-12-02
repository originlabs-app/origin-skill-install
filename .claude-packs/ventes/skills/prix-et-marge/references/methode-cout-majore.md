# Méthode : coût de revient majoré (cost-plus)

La méthode la plus répandue chez les TPE et artisans français : additionner le coût de revient
(achat, matière, temps passé valorisé) et une marge cible, exprimée en taux de marge, en taux de
marque ou en coefficient. C'est une pratique de gestion courante, pas la méthode d'un auteur en
particulier. Elle sert ici de point de comparaison assumé face aux deux méthodes ci-dessus.

## Principe

1. Calculer le coût de revient unitaire complet (achat ou matière, main-d'œuvre, quote-part de
   charges fixes si elle est incluse dans le coût de revient retenu).
2. Choisir une cible : taux de marge, taux de marque ou coefficient (`prix_marge_calculer` calcule
   le prix de vente HT et TTC depuis n'importe laquelle des trois, sans jamais confondre taux de
   marge et taux de marque).
3. Vérifier avec le seuil de rentabilité que le volume prévisible couvre les charges fixes à ce
   prix.

## Avantage et limite

Rapide, défendable devant un client qui demande à voir les coûts, adapté à une offre standard ou
à une prestation facturée au temps passé. Limite assumée par Simon et par Ramanujam et Tacke : la
méthode ignore ce que le client est prêt à payer. Sur une offre différenciée ou un nouveau
produit, elle peut laisser de la marge sur la table (le client aurait payé plus) ou, à l'inverse,
fixer un prix hors marché si le coût est mal maîtrisé.

## Ce qui les rapproche

Les trois méthodes se retrouvent sur un point : quel que soit le prix visé, il doit être vérifié
contre le coût réel et une marge plancher avant d'être proposé. C'est ce que fait
`prix_marge_calculer` dans tous les cas, indépendamment de la méthode choisie pour viser le prix.
