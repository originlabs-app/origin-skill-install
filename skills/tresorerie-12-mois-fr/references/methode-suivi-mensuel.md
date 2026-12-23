# Méthode : le suivi mensuel avec recalage

La structure est la nôtre ; le calcul des écarts vient de `tresorerie_plan` (`soldes_reels`). Elle reprend l'idée, commune aux voix relevées, qu'un plan
n'a de valeur que comparé au réel, sans en copier le tableau.

## Principe

Un plan vieillit vite : un client paie plus tard, une dépense arrive, un prêt est débloqué un mois après. Chaque mois, on met le plan en face de
la banque, on comprend l'écart, on corrige l'hypothèse qui a dévié, puis on repart du dernier solde réel.

## Les étapes

1. **Donner les soldes réels** de fin de mois déjà constatés (mois par mois, au format AAAA-MM). Le plan rend, pour chaque mois, le solde prévu,
   le solde réel et l'écart.
2. **Lire l'écart mois par mois.** Un écart négatif qui grandit pointe une hypothèse fausse (délai plus long, ventes plus basses, dépense oubliée) ;
   un écart stable après un mois pointe un décalage ponctuel (un paiement arrivé le mois suivant).
3. **Chercher la cause avant de corriger.** Demander à la personne : quel client a payé plus tard ? quelle dépense n'était pas dans le plan ? Ne
   jamais combler un écart en forçant un chiffre sans cause.
4. **Repartir du réel.** Refaire le plan avec le dernier solde réel comme solde de départ, le mois suivant comme début, et seulement les flux à
   venir ; conserver le délai des clients observé plutôt que celui espéré.
5. **Relire le premier mois négatif.** S'il a avancé, dire de combien de mois et ce qui le ferait reculer.

## Garder les hypothèses

Les hypothèses du plan (délais, taux, régime, dépenses) ne sont pas des faits de la liste fermée de la mémoire d'entreprise. Pour ne pas les
redemander chaque mois, l'assistant peut les déposer comme texte dans la mémoire brute (type `autre`). Sauf réglage
contraire, ce que la personne affirme y est noté automatiquement, avec son origine ; elle peut le corriger ou le retirer à tout moment. Ne jamais y noter de donnée de santé ni de secret. Les faits d'entreprise (`regime_tva`, `periodicite_tva`, `tva_ca3_jour_limite`, `effectif`) se lisent, eux, dans la mémoire.

## Ce qu'elle ne fait pas

Elle ne détecte pas une fraude ni une erreur bancaire, ne rapproche pas les mouvements un par un et ne juge pas l'écart acceptable : seuil et décision
restent à la personne.

## Limite assumée

Un suivi mensuel réagit avec un mois de retard. Une entreprise dont le solde de fin de mois frôle zéro gagne à un suivi à la semaine (13 semaines,
chaque flux rangé à la semaine de paiement réel) ; c'est le désaccord décrit dans les pratiques.
