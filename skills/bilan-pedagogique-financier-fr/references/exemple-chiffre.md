# Ce que la fiche calcule et contrôle - BPF France

Le calcul se limite aux contrôles qui s'appuient sur une source.

## Couvert par le calcul

- Vérifier la présence minimale du nom de l'organisme, de son numéro de déclaration d'activité,
  de son SIRET, de l'année du bilan et des dates de début et de fin de période.
- Vérifier avant calcul que produits, charges, F1/F3/F4, comptabilité, stagiaires et
  heures par stagiaire sont numériques et finis. Les nombres écrits avec
  des espaces entre les milliers restent acceptés, et une case vide vaut zéro.
- Reporter le Cerfa BPF n° 10443*17 et sa notice n° 50199#17.
- Calculer la date limite indicative (30 avril de l'année suivante) à partir de l'année du bilan.
- Calculer le total de la ligne 2 : somme des lignes 2a à 2h.
- Calculer le total des produits : somme des lignes 1 à 11, avec la ligne 2 égale au total de 2a à 2h.
- Calculer les heures-stagiaires uniquement depuis les valeurs fournies :
  nombre de stagiaires multiplié par les heures par stagiaire.
- Regrouper les actions fournies par type de stagiaire, objectif et specialite.
- Signaler « totaux F1, F3 et F4 incohérents » si les totaux déclarés F1, F3 et F4 fournis
  ne sont pas identiques.
- Signaler « actions et totaux F1, F3, F4 incohérents » quand le total de stagiaires dérive des
  actions fournies diffère d'un total F1, F3 ou F4 déclaré.
- Signaler « commissaire aux comptes à vérifier » si les données fournies dépassent au
  moins deux des trois seuils: 3 salariés, 153000 EUR HT, 230000 EUR total bilan.

## Alerte interne de rapprochement

L'alerte « actions et totaux F1, F3, F4 incohérents » est un contrôle interne entre deux
representations des mêmes données utilisateur. Il invite a rapprocher les exports
d'actions et les totaux déclarés. Il ne constitue pas une obligation réglementaire
autonome, ne conclut pas que le BPF est illégal ou invalide et ne corrige aucune valeur
silencieusement. Les exigences Cerfa et notice restent distinctes et portent leurs sources
ci-dessous.

## Non couvert

- Inventer une ventilation comptable ou pédagogique.
- Décider à la place du comptable en cas de classement ambigu.
- Déposer sur MAF/EFP Connect, signer ou transmettre à la DREETS.
- Garantir que les données sources sont exhaustives.
- Remplacer la notice officielle ou le formulaire en vigueur.

## Sources de l’exemple

- Service-Public R53727/R73152: BPF annuel, MAF/EFP Connect, Cerfa 10443*17 en secours.
- Notice DGEFP 50199#17: montants HT, produits, stagiaires, heures et contrôles F1/F3/F4.
- Code du travail R6352-22/R6352-23: contenu et échéance légale de référence; pour 2026, l'actualité MAF officielle ouvre la campagne jusqu'au 31 mai 2026.
- Code du travail R6352-19: seuils commissaire aux comptes.
