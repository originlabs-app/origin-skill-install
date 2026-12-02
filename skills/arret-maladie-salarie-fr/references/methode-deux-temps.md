# Méthode : chiffrer l'arrêt en deux temps

Une méthode possible, au choix de la personne. Elle commence par la question qui décide de tout (l'ancienneté, donc le droit au complément), puis suit l'ordre dans lequel l'argent circule : la caisse, ensuite l'employeur.

1. **Ce qui décide d'abord : l'ancienneté.** Demander depuis quand le salarié est dans l'entreprise, avant le salaire. Moins d'un an au premier jour de l'arrêt : pas de complément légal, seule la caisse paie (après la carence). Un an ou plus : le complément est dû sous conditions. Si la personne ne le sait pas encore, donner les deux cas.
2. **La part de la Sécurité sociale.** Demander la date de début de l'arrêt et le salaire brut (les trois dernières paies si on les a). Appeler `arret_maladie_calculer` : lire la carence, le SMIC retenu, le plafond, l'indemnité par jour,
   les jours indemnisés et le total. Si le droit aux indemnités n'est pas certain (moins de 150 heures sur trois mois), dire que la caisse décide et poser la question des cotisations.
3. **La part de l'employeur.** Vérifier les conditions du complément légal (un an d'ancienneté au premier jour, justification sous 48 heures, pas de statut exclu), puis lire les paliers : début (huitième jour en maladie,
   premier jour en accident du travail), jours à 90 % puis aux deux tiers, jours déjà consommés sur douze mois, montant par jour et total.
4. **Le maintien reconstitué.** Pour la paie, additionner par période : indemnité de la caisse (si subrogation, elle revient à l'entreprise) et complément. Vérifier que le total par jour est bien 90 % puis deux tiers du brut.
5. **Le texte plus favorable.** Demander la convention collective et son régime de maintien de salaire : elle peut prévoir mieux que le minimum légal ; le calcul sert alors de plancher.

6. **Plusieurs arrêts rapprochés.** Chiffrer chaque arrêt séparément, dans l'ordre : sept jours de carence d'employeur à chaque arrêt, jours de complément déjà versés retranchés des paliers (D1226-4). Côté caisse, trois jours de carence à chaque arrêt, sauf si la reprise du travail entre les deux a duré 48 heures ou moins : dire à l'outil que l'arrêt suit un arrêt de 48 heures au plus (`suite_d_un_arret_de_48h_au_plus`), sinon il applique la carence. Ne jamais fusionner les deux arrêts.
7. **Accident du travail ou de trajet.** L'outil donne les paliers et les dates, pas le montant de la caisse : le calculer à la main avec la formule de la fiche (60 % puis 80 % du salaire journalier de référence, plafonnés), le présenter comme une estimation, et distinguer l'accident de trajet (sept jours de carence d'employeur).

Ce que la personne décide : la subrogation, l'application d'une convention plus favorable, la suite à donner à un arrêt long. Ce que l'outil ne fait pas : écrire l'attestation de salaire ou contacter la caisse.

Voix et divergences : les logiciels de paie comptent souvent le maintien sur un mois de 30 jours, d'autres sur les jours ouvrés ; le texte ne tranche pas. L'outil retient 30 jours et le dit. Le plafond de salaire (2 613,82 € pour les arrêts de juillet à décembre 2026) est arrondi une seule fois, à la fin ; l'exemple de la page de Service-Public affiche 32,87 € pour 2 000 € brut, le calcul des textes arrondi au centime le plus proche donne 32,88 € : un écart d'un centime, la caisse faisant foi pour le montant versé.
