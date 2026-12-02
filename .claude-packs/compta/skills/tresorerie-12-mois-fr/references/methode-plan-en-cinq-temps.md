# Méthode : le plan en cinq temps

La structure est la nôtre ; les chiffres viennent du calcul de `tresorerie_plan`. Elle s'appuie sur ce que les voix relevées
partagent (ranger chaque flux au mois où l'argent bouge, suivre un solde qui doit rester positif), sans reprendre le tableau d'un auteur.
Aucune promesse de résultat : la méthode fait voir le creux à l'avance, elle ne le comble pas.

## Principe

Un plan de trésorerie répond à une seule question : à quel mois l'argent manque-t-il, et de combien ? Il ne juge ni la rentabilité ni le
prix de vente. Il est sensible à peu de faits : le solde de départ, le délai de paiement des clients, le régime de TVA, les cotisations et les
prêts. On les pose dans cet ordre, on fait calculer, on lit.

## Les cinq temps

1. **Poser le point de départ.** Le solde du compte bancaire au premier jour du plan (pas le résultat comptable), le mois de départ, l'horizon
   (12 mois par défaut) et le régime de TVA avec sa périodicité. Sans régime, le plan est donné quand même, la TVA est mise de côté et la question est
   posée.
2. **Poser les encaissements avec leur délai.** Une ligne par type de client ou d'offre : montant HT par mois (ou mois par mois pour une montée en
   charge), taux de TVA, biens ou services, délai de paiement. Les apports, aides et déblocages de prêt se donnent à leur mois. Le délai est le
   fait qui déplace le plus souvent le premier mois négatif : le demander avant de conclure.
3. **Poser les décaissements.** Dépenses récurrentes (hors taxes ou TTC, avec le taux de TVA), achats qui suivent le chiffre d'affaires
   (en pourcentage du chiffre d'affaires hors taxes), salaires nets et cotisations (qui partent le mois suivant), cotisations du dirigeant, mensualités d'emprunt et frais de
   dossier, dépenses ponctuelles (matériel, dépôt de garantie). Ne rien oublier de ce qui revient chaque trimestre ou chaque année.
4. **Faire calculer.** Un appel de `tresorerie_plan` avec tout ce qui est connu. Les faits absents ne bloquent pas : l'hypothèse retenue est
   dite et la question posée. Le calcul est complet : l'assistant présente le tableau de l'outil (`en_clair`, `echeances_datees`), sans rien recalculer ni dater de tête.
5. **Lire, puis décider.** Dans l'ordre : le premier mois négatif et le point le plus bas ; le besoin de financement et le mois avant lequel il
   faut l'avoir ; la sensibilité au délai des clients ; la TVA qui part avant l'encaissement ; les alertes. La personne décide : financer (emprunt,
   apport, crédit de trésorerie), décaler une dépense, négocier un délai, demander un acompte à un client. Le plan chiffre chaque option, il n'en recommande aucune.

## Ce qu'elle ne fait pas

Elle ne dit pas quel financement choisir, ne prévoit pas les ventes (la personne les donne, avec ses raisons) et n'invente aucun taux de
conversion ni aucune saisonnalité. Elle ne voit pas le creux de mi-mois (TVA le 19, paie le 30) : si le solde de fin de mois est proche de zéro, passer à
un suivi à la semaine.

## Limite assumée

Convient au démarrage et aux décisions d'investissement. Pour une entreprise en route avec des flux nombreux, la méthode « suivi mensuel avec
recalage » prend le relais, et un suivi à la semaine (13 semaines) est plus fin à court terme : voir les désaccords.

Approche concurrente : le **budget annuel** (un tableau de résultat mensuel) ; il dit si l'entreprise gagne de l'argent, pas quand le compte se vide.
