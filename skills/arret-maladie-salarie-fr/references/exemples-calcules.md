# Exemples chiffrés

**Exemple 1. Arrêt du 5 octobre au 3 novembre 2026, 2 500 € brut, entré en 2020, maladie ordinaire.**
SMIC retenu : celui du 30 septembre 2026, 1 867,02 € ; plafond de salaire 2 613,82 € (non atteint). Indemnité journalière : 7 500 € / 91,25 / 2 = 41,10 €. Carence : 3 jours ; 27 jours indemnisés : 1 109,70 €.
Complément : six ans d'ancienneté, soit 40 jours par palier ; départ le 12 octobre ; maintien de 75,00 € par jour (90 % de 2 500 € / 30) moins 41,10 € = 33,90 € par jour pendant 23 jours : 779,70 €.

**Exemple 2. Salaire de 4 000 € brut, arrêt à partir du 1er juillet 2026, 60 jours, 16 ans d'ancienneté.**
Le salaire dépasse 1,4 SMIC : chaque paie est retenue à 2 613,82 € ; indemnité de 42,97 € par jour, le maximum publié pour les arrêts de juillet 2026. 57 jours indemnisés : 2 449,29 €.
Complément : 60 jours par palier, départ le 8 juillet, 53 jours à 120,00 € de maintien moins 42,97 € = 77,03 € par jour : 4 082,59 €.

**Exemple 3. Arrêt commencé le 10 juin 2026, salaire de 3 000 €.**
Le SMIC retenu est celui du 31 mai (1 823,03 €), plafond de salaire 2 552,25 € : indemnité de 41,95 € par jour, le maximum publié pour juin 2026.

**Exemple 4. Moins d'un an d'ancienneté.** Embauche le 1er mars 2026, arrêt le 5 octobre : pas de complément légal ; indemnité de 32,88 € par jour pour un salaire de 2 000 €.

**Exemple 5. Jours déjà versés.** Avec 40 jours de complément déjà versés sur douze mois (salarié de six ans), seul le palier des deux tiers reste : 55,56 € de maintien moins 41,10 € = 14,46 € par jour.

**Exemple 6. Deux arrêts séparés par un jour de travail.** Salaire de 2 200 € brut, entré le 1er mars 2016 (dix ans, 40 jours par palier), maladie ordinaire. Premier arrêt du lundi 2 au jeudi 12 novembre 2026 (11 jours), reprise le vendredi 13, second arrêt du samedi 14 au vendredi 27 novembre (14 jours). Indemnité : 2 200 € x 3 / 91,25 / 2 = 36,16 € par jour ; maintien de 90 % : 66,00 € par jour, soit 29,84 € de complément par jour.
Premier arrêt : trois jours de carence, 8 jours indemnisés : 289,28 € ; complément à partir du 9 novembre, 4 jours : 119,36 €. Second arrêt : la reprise n'a pas dépassé 48 heures, donc pas de nouvelle carence de la caisse : 14 jours indemnisés, 506,24 € (avec l'entrée `suite_d_un_arret_de_48h_au_plus`, l'outil compte ces 14 jours ; sans elle, il en compte 11 : 397,76 €). La carence de l'employeur recommence : complément à partir du 21 novembre, 7 jours (il reste 36 jours de palier après les 4 déjà versés) : 208,88 €.
Total : 795,52 € de la caisse et 328,24 € de complément. Fusionner les deux arrêts en un seul, ou réappliquer trois jours de carence de la caisse au second, donne un résultat faux.
