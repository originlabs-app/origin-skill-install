# Blocs par nature d'activité et pièges de terrain

Sommaire : cinq natures, chacune avec l'unité de coût, ce qui consomme la capacité, ce qui n'est pas inclus, et les pièges (donnée à sortir, signal avant-coureur). Aucun repère chiffré : tout seuil se dérive des chiffres du dirigeant.

## Logiciel ou abonnement

- **Unité de coût :** le mois d'abonné. **Capacité :** l'accompagnement (intégration, support), pas l'hébergement. **Non inclus dans le prix :** remboursements, support.
- **Piège :** durée d'abonnement supposée. Donnée : ses propres abonnés et leurs mois payés (pas de moyenne de marché). Signal : un seul mois de recul sert à tout projeter.
- **Piège :** essais gratuits comptés comme ventes. Donnée : essais devenus payants. Signal : l'objectif est exprimé en inscriptions.
- **Repère à ne pas exporter :** un rapport « valeur du client sur coût d'acquisition » trouvé en ligne vient du logiciel par abonnement (voir `plan-acquisition-clients-fr`) ; ne pas l'appliquer à un commerce ou à une prestation. Ici, le seuil est la marge mesurée.

## Prestation en personne

- **Unité :** l'heure vendable. **Capacité :** l'agenda sur 90 jours. **Non inclus :** temps de préparation, déplacements, impayés.
- **Piège :** heures de lancement prises sur du facturable. Donnée : tarif de l'heure facturée ; signal : les journées de lancement remplacent des journées payantes.
- **Piège :** liste de contacts « intéressés ». Donnée : acomptes ou créneaux réservés et payés ; signal : zéro encaissement avant ouverture.

## Commerce (boutique ou point de vente)

- **Unité :** le panier. **Capacité :** heures d'ouverture et personnel. **Non inclus :** loyer, stock immobilisé, démarque.
- **Piège :** nouvelle boutique ou nouveau point de vente dont le loyer et les salaires ne sont pas comptés dans le coût du lancement. Donnée : les charges fixes nouvelles des 90 jours ; signal : N calculé sur les seuls frais d'ouverture.
- **Piège :** compter le passage devant la boutique comme des acheteurs. Donnée : tickets de caisse et compteur de passage sur les dernières semaines ; signal : taux de conversion pris ailleurs.
- **Piège :** ouverture partielle (travaux, horaires réduits) non mise dans la capacité. Signal : le plan suppose des horaires pleins.

## Produit livré (fabriqué ou acheté)

- **Unité :** la pièce vendue. **Capacité :** production ou volume du fournisseur. **Non inclus :** port offert, retours, emballage cassé.
- **Piège :** minimum d'achat qui force le stock au-dessus du besoin. Donnée : le devis daté ; signal : commande fixée avant la précommande.
- **Piège :** délai de réassort plus long que le temps de lecture. Donnée : délai affiché par le fournisseur, relevé daté ; signal : rupture annoncée à J+30.

## Restaurant

- **Unité :** le couvert. **Capacité :** couverts par service. **Non inclus :** matières perdues, absences sans prévenir.
- **Matières périssables :** chaque commande est un cas « une seule commande » du modèle du vendeur de journaux (`calculs-dans-l-ordre`, étape 9), avec la perte d'une portion jetée comme perte par invendu.
- **Piège :** lancement d'une carte ou d'une ouverture sans réservations payées. Donnée : réservations avec acompte, bons cadeaux vendus ; signal : « les gens ont dit qu'ils viendraient ».
- **Piège :** objectif de couverts supérieur à la capacité des services. Donnée : places par service multipliées par le nombre de services ; signal : N au-dessus de ce produit.
