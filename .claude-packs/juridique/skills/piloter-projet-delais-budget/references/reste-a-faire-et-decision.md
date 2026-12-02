# Reste à faire, date probable et décision

## Mesurer l'avancement

- Un livrable est terminé quand le client ou l'utilisateur pourrait s'en servir et l'a accepté. Un livrable en cours compte zéro, ce qui rend la mesure prudente quand beaucoup de livrables sont entamés : refaire le calcul à chaque livrable terminé.
- Poids d'un livrable : ses jours prévus à l'origine. Avancement = jours prévus des livrables terminés / jours prévus totaux. Le budget consommé n'est pas un avancement.
- Principe commun aux courants agiles (principes du Manifeste lus le 18/11/2026 : « le logiciel qui fonctionne est la mesure principale de l'avancement ») et au Scrum Guide 2020 (« seul ce qui s'est déjà produit peut servir aux décisions tournées vers l'avenir ») : les prévisions se fondent sur ce qui est terminé.

## Calcul

1. Rendement = jours prévus terminés / jours réels consommés.
2. Reste en jours réels = jours prévus restants / rendement.
3. Durée restante = reste en jours / jours réellement disponibles par semaine sur ce projet (somme de l'équipe). Poser la date sur un calendrier réel.
4. Donner deux dates : celle du rendement observé et celle du ratio historique de la classe de référence ; l'écart entre les deux est l'incertitude.
5. Jours réels maximaux avant de perdre de l'argent sur le reste = reste à facturer / coût du jour.

## Options, toutes dans le même tableau

| Option | Recette restante | Coût restant | Futur net |
| --- | --- | --- | --- |
| Continuer | reste à facturer | reste en jours × coût du jour | différence |
| Réduire le périmètre | reste à facturer moins la remise | jours prévus des livrables conservés / rendement × coût du jour | différence |
| Renforcer | reste à facturer | (reste + jours perdus à former et coordonner) × coût du jour | différence, et durée |
| Repousser | reste à facturer, pénalités éventuelles en moins | idem continuer | différence, et date |
| Arrêter | 0, moins un remboursement dû | pénalité éventuelle | différence |

Le déjà dépensé et le déjà facturé n'entrent dans aucune ligne. Le coût d'un jour de salarié disponible sans autre emploi est son coût en plus (proche de zéro) ; celui d'un salarié pris sur du travail facturé est la marge perdue sur ce travail. Dire lequel.

Résultat de l'exemple : continuer −7 200 ; réduire 24 jours prévus avec 4 000 de remise +320 ; arrêter 0 moins la pénalité. Si l'équipe n'a aucun autre travail pour ces jours, continuer rapporte jusqu'à 21 600. Les faits décisifs sont la pénalité de sortie, l'accord du client sur la réduction et l'emploi des jours de l'équipe.

## Changement demandé par le client

Coût = jours prévus de la demande × ratio (observé sur ce projet s'il a des livrables terminés, sinon celui de la classe) × coût du jour ; prix pour une marge cible m : coût / (1 − m). Exemple : 6 jours × 1,6 × 300 = 2 880, prix à 25 % de marge 3 840. Trois sorties offertes au client : ajouter, échanger, renoncer. Accord écrit avant de commencer.
