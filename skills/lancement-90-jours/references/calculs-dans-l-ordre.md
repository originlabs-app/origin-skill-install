# Calculs dans l'ordre, avec un exemple chiffré

Sommaire : l'exemple, les neuf étapes, les variantes, ce que le texte seul ne donne pas.

Tous les chiffres ci-dessous sont vérifiés par calcul et rejoués par le contrôle de la fiche. Les montants sont hors taxes ; la taxe sur les ventes dépend du pays : demander si le prix annoncé est avec ou sans taxe avant tout calcul.

## L'exemple

Un artisan lance un coffret : prix de vente 40,00 € HT, achat 14,00 €, emballage 2,50 €, frais de paiement 1,50 €, port payé 5,00 €. Dernier lancement : 63 ventes pour 2 800 personnes exposées en 90 jours. Assemblage : 20 coffrets par semaine. Personnes qu'il compte exposer cette fois sans publicité (sa liste, ses réseaux, sa boutique) : 3 000. Fournisseur des composants : réassort en 30 jours. Il veut lire ses premiers résultats après 14 jours. Toutes ces valeurs sont les siennes ; la trésorerie disponible aussi, la fiche ne la suppose pas.

## Les étapes

1. **Le passé.** 63 ventes sur 2 800 : 2,25 %, intervalle de Wilson de 1,76 % à 2,87 %.
2. **La marge par vente.** 40,00 - 14,00 - 2,50 - 1,50 - 5,00 = 17,00 €.
3. **Le coût du lancement.** Argent sorti une fois : photos 600 €, page de vente 300 €, publicité 1 500 € : 2 400 €. S'y ajoutent les charges fixes nouvelles que le lancement crée pendant les 90 jours (loyer d'un local, salaire d'une embauche, abonnement à un outil) ; celles qui existaient déjà ne comptent pas. Temps : 60 heures à 20 € = 1 200 €, à ne compter que si ce temps est pris sur du travail facturable ou si le dirigeant veut se payer.
4. **Les ventes pour être remboursé.** 2 400 ÷ 17 = 141,2, soit 142 ventes avec la publicité ; 900 ÷ 17 = 52,9, soit 53 ventes sans publicité ; 3 600 ÷ 17 = 211,8, soit 212 avec publicité et temps.
5. **La capacité.** 20 par semaine sur 90 jours = 257 coffrets : même 212 y tient. La contrainte est ailleurs : 142 ventes, c'est 2,25 fois les 63 du dernier lancement.
6. **Le taux requis.** Sans publicité, 53 ventes sur 3 000 personnes exposées : 1,77 %. C'est sous le taux passé (2,25 %) et juste au-dessus de sa borne basse (1,76 %) : le plan tient si le public réagit au moins comme au dernier lancement.
7. **Le canal publicitaire.** Test passé : 0,60 € le clic, 6 ventes sur 500 clics : 1,2 % (0,6 % à 2,6 %). Coût par vente : 0,60 ÷ taux, soit 23 € au mieux et 109 € au pire. Même le meilleur cas dépasse la marge de 17 € : la première vente perd de l'argent. Retirer la publicité fait passer l'objectif de 142 à 53 ventes, dans la cadence du passé (63).
8. **Les deux segments sous la moyenne.** Réseau social : 1 sur 250 (0,1 % à 2,2 %). Recherche : 5 sur 250 (0,9 % à 4,6 %). Test exact bilatéral de l'écart : 21,6 % (le sens n'était pas écrit avant le test). Pas de gagnant : un second tour compare les deux.
9. **Stock et trésorerie.**
   - *Réassort possible pendant le lancement* (le cas de l'exemple). La première commande couvre 44 jours (30 de réassort, 14 de lecture) : 1 467 personnes exposées, soit 25,9 à 42,1 ventes (33 au taux passé). Un surplus se vend ensuite et ne coûte que de l'argent immobilisé, alors qu'une rupture perd 17 € par vente manquée : commander la borne haute arrondie, 43 pièces, 709,50 €, si la trésorerie le permet. Le vrai risque est l'arrêt : avec 6 ventes à J+30 (issue « arrêter » du plan), il reste 37 pièces, 610,50 € de stock à solder. Besoin de trésorerie avant la première vente : 900 € + 709,50 € = 1 609,50 €.
   - *Une seule commande pour toute la période* (série unique, produit de saison, périssable, réassort plus long que le lancement). Modèle du vendeur de journaux : proportion critique = marge perdue par vente manquée ÷ (marge perdue + perte par pièce invendue), la perte par invendu étant le coût de la pièce moins ce qu'on en tirera soldée ou rendue. Commander le quantile des ventes à ce niveau : commande ≈ μ + z × σ, avec μ = personnes exposées × taux passé, σ = racine(μ + (personnes exposées × (borne haute - borne basse) ÷ 3,92)²), z le quantile de la loi normale (0,2 : -0,84 ; 0,5 : 0 ; 0,8 : +0,84). Si le coffret était une série unique de fin d'année dont l'invendu est perdu : proportion critique 17 ÷ (17 + 16,50) = 0,51, z = 0,02, μ = 67,5 ventes sur 90 jours, σ = 11,8, commande de 68 pièces, 1 122 €.
   - *Minimum d'achat du fournisseur.* S'il impose 200 pièces : sortie de trésorerie de 3 300 € au lieu de 709,50 €, et à J+90, à la borne basse du taux passé (52,9 ventes), 147 pièces restent en stock, 2 427 € immobilisés. Comparer ces deux montants à la trésorerie disponible avant de signer.

## Variantes à calculer dans le même tableau

- Avec et sans publicité (étapes 4 et 7).
- Avec et sans temps (étape 4).
- Prix de lancement réduit : recalculer la marge, donc N, jamais « on vend plus » sans recalculer.
- Abonnement : marge mensuelle × mois réellement payés chez ses propres abonnés ; sans historique, un seul mois.

## Ce que le texte seul ne donne pas

Les bornes de Wilson, le test exact de l'écart entre deux canaux, l'écart-type des ventes et l'arrondi supérieur de N se calculent exactement, avec les formules de cette annexe ; ne pas les remplacer par une estimation « à l'œil ».
