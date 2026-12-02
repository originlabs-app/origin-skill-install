# Méthode : contrôle de cohérence d'une liasse 2033 avant télétransmission

Source de la structure : la notice 2033-NOT-SD (millésime 2026) et le BOFiP
(BOI-BIC-DECLA-30-20-10, § 90 et 230 ; BOI-BIC-DECLA-10-10-10, § 102 et 103), qui fixent
les tableaux, le régime et la date de dépôt. La méthode est la nôtre : elle fait passer
ce qui se calcule avant ce qui se juge, pour que les questions posées soient les seules
qui restent.

1. **Situer l'exercice.** Dates de début et de clôture, IS ou IR, société ou entreprise
   individuelle. Ce qu'on ignore reste inconnu : l'outil le dira.
2. **Vérifier le régime et la date.** Chiffre d'affaires HT de N-1 (et de N-2 s'il y a eu
   dépassement), activité, changement d'activité. Si l'outil répond « réel normal » ou
   « micro-BIC », s'arrêter : la 2033 n'est pas la bonne déclaration.
3. **Faire passer `liasse_2033` sur les tableaux remplis.** Il rend les écarts : total d'un
   côté du bilan, actif ≠ passif, résultat différent entre 2033-A et 2033-B, résultat fiscal
   mal calculé, déficits au-delà du plafond, 2033-D qui ne boucle pas, immobilisations du
   2033-A différentes du 2033-C.
4. **Corriger d'abord les écarts mécaniques.** Un écart d'équilibre vient souvent du
   résultat (fiscal porté à la place du comptable) ou d'un poste oublié.
5. **Juger ensuite, sur pièces** : classement des comptes, charges non déductibles
   (amendes et pénalités, par exemple), provisions, retraitements. C'est là que la
   relecture d'un expert-comptable apporte le plus.
6. **Repasser l'outil** après correction, puis garder la date de télétransmission en tête.

Approche concurrente : les **contrôles intégrés du logiciel de liasse** (logiciels
comptables, partenaires EDI), qui bloquent certaines incohérences au moment de l'envoi.
Ils arrivent tard et ne disent pas pourquoi le régime ou la date seraient faux ; les deux
se complètent.

Aucune promesse de résultat : la méthode réduit les rejets et les oublis, elle ne remplace
ni la responsabilité de l'entreprise ni la signature du professionnel qui établit la liasse.
