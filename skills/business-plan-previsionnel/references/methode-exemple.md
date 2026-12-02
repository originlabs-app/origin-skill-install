# Méthode : prévisionnel par le bas, avec un exemple chiffré

Détail chargé seulement si la personne suit la méthode. Tous les chiffres ci-dessous sont **inventés pour montrer l'ordre des calculs** (société fictive de maintenance informatique pour petites entreprises) ; ils sont vérifiés par calcul. Le dirigeant remplace chacun par les siens.

## Les auteurs lus

- Steve Blank, « No Plan Survives First Contact With Customers », blog, 08/04/2010 (lu le 18/11/2026, https://steveblank.com/2010/04/08/no-plan-survives-first-contact-with-customers/) : tant que les hypothèses du modèle n'ont pas été testées hors du bureau, le plan « n'est que de l'écriture créative » ; peu d'investisseurs lisent le plan, ils s'intéressent bien plus à ce que l'on a appris. Il ne dit pas de ne pas faire de plan : l'exercice force à penser toute l'entreprise, et le modèle financier à penser sa rentabilité. Contexte : jeunes pousses qui lèvent des fonds.
- BDC (Banque de développement du Canada), « 6 steps to making financial projections for your new business » (sans date affichée ; publiée le 12/09/2020 et modifiée le 07/02/2023 selon les métadonnées de la page ; lue le 18/11/2026) : projections des deux premières années, les douze premiers mois mois par mois, la deuxième année par trimestre ou par an ; elles montrent au banquier comment le prêt sera remboursé ; ne compter une vente comme argent qu'à la date où l'on pense être payé ; scénarios probable, optimiste, pessimiste ; beaucoup d'entrepreneurs aiment avoir de quoi tenir 90 jours de fonctionnement (banque et marge sur la ligne de crédit comprises).
- ICIC, « Bridging the Capital Access Gap », module 8 « Debt Service Coverage » (curriculum pour prêteurs et accompagnateurs américains, fichier mis en ligne en novembre 2022, lu le 18/11/2026) : la capacité de remboursement est un ratio entre l'argent disponible et les remboursements du nouveau prêt ; banques et prêteurs solidaires la calculent de façons différentes. Prêt d'entreprise : résultat net des 2 à 3 dernières années, ajusté (amortissements réintégrés), divisé par les remboursements, « 1,25 ou plus ». Micro-prêt : solde de fin des relevés bancaires des 3 à 4 derniers mois, avec le même « 1,25 ou plus » ; certains micro-prêteurs prennent des prévisions pour une création. Valable pour ce document, pas ailleurs.
- Matt Preuss, Visible.vc, « Top Down vs Bottoms Up Projections », 10/05/2018 (lu le 18/11/2026, page d'un éditeur de logiciel pour investisseurs) : le haut vers le bas (part d'un marché) sert surtout à contrôler la vraisemblance d'un calcul par le bas et « n'est pas recommandé » pour des prévisions détaillées ; le bas vers le haut part d'hypothèses une à une et permet de mesurer l'effet de chacune.

## Hypothèses (exemple) et preuve

| Hypothèse | Valeur | Preuve ou test |
| --- | --- | --- |
| Propositions envoyées par mois | 8 | Agenda des trois derniers mois : propositions réellement envoyées |
| Taux de signature | 25 % (3 signées sur 12) | Intervalle de Wilson 95 % : 8,9 % à 53,2 %. Test ci-dessous |
| Première signature | mois 3 | Cycle observé entre premier rendez-vous et signature |
| Résiliation | 2 % par mois | Aucune donnée : hypothèse, test sur les premiers contrats |
| Prix par contrat | 280 par mois, hors taxe | Grille déjà proposée à trois prospects |
| Heures par contrat | 3 | Heures notées sur les contrats pilotes |
| Heures productives du dirigeant | 100 par mois | Agenda : le reste est administratif et prospection |
| Charges fixes | 1 600 par mois | Devis réels (loyer, assurance, logiciels, comptable, déplacements, publicité) |
| Charge variable | 25 par contrat et par mois | Tarif de l'outil de supervision |
| Prélèvement du dirigeant | 2 500 par mois | Ce qu'il lui faut pour vivre, avec les charges de son statut (fiche statut, pour la France) |
| Investissement | 12 000 au mois 0 | Devis de matériel |
| Encaissement | moitié le mois suivant, moitié le mois d'après | Conditions de paiement proposées aux clients |
| Emprunt | 20 000, 6 % par an, 60 mois, mensualité 386,66 | Offre écrite de la banque (taux à lire, jamais présumé) |
| Apport du dirigeant | 30 000 | Épargne disponible, relevé bancaire |

## Calculs, dans l'ordre

1. **Capacité** : 100 heures / 3 heures = 33,3 contrats au maximum pour le dirigeant seul. Au-delà, il faut une embauche, à chiffrer avant de prévoir plus.
2. **Chiffre d'affaires** : contrats actifs du mois = contrats du mois précédent x (1 - 2 %) + 8 x 25 % = 2 signatures, à partir du mois 3, plafonné à 33,3. Plafond atteint au mois 23 : le chiffre d'affaires de la troisième année est 112 000, plafonné par la capacité.
3. **Point mort** : marge par contrat = 280 - 25 = 255. Charges fixes avec le prélèvement : 1 600 + 2 500 = 4 100. Point mort = 4 100 / 255 = 16,1 contrats, soit 4 502 de chiffre d'affaires par mois. En date : premier mois à résultat positif = mois 11 (central). Ce point mort ne compte ni l'amortissement du matériel ni les intérêts : pour le point mort comptable, les ajouter aux charges fixes (durée d'amortissement selon les règles du pays).
4. **Trésorerie** : sans aucun financement, le cumul tombe à son minimum de 42 217 au mois 12 (investissement de 12 000 inclus) : c'est le besoin total. L'emprunt de 20 000 entre au mois 0 et ses mensualités sortent chaque mois : le cumul qui les inclut tombe à 26 953 au mois 13. L'apport de 30 000 le couvre avec 3 047 de marge, moins d'un mois de charges fixes (4 100) : le plan tient, sans aucun droit à l'erreur.
5. **Remboursement** : flux de trésorerie de l'année avant remboursements divisé par 12 mensualités : 6,36 en année 2, 11,38 en année 3 dans le central. Ce flux est avant impôt sur les bénéfices, que l'exemple ne chiffre pas : le retirer au taux du pays, puis remplacer la mesure par celle de la banque.

## Ce qui fait bouger le creux (une hypothèse à la fois)

Sur le central (creux après emprunt de 26 953, apport de 30 000) : taux de signature à la borne basse de Wilson, 73 314 ; première signature un mois plus tard, 31 440 (l'apport est dépassé) ; deux mois plus tard, 35 927 ; prix à moins 10 %, 29 809 ; encaissement tout à deux mois, 29 514 ; résiliation doublée, 28 278. Les plages du délai, du prix, de l'encaissement et de la résiliation sont des choix de l'exemple : chez le dirigeant, chacune se prend dans sa donnée (le plus long cycle observé, le prix le plus bas déjà accepté, le client le plus lent). Les deux hypothèses qui comptent sont le taux de signature et le délai de démarrage.

## Trois scénarios (déplacer les deux hypothèses qui comptent)

| Scénario | Taux de signature | Première signature | Creux après emprunt | Premier mois à résultat positif |
| --- | --- | --- | --- | --- |
| Prudent | 8,9 % (borne basse de Wilson) | mois 5 (choix de l'exemple : le plus long cycle supposé) | 81 923 au mois 36, toujours en baisse | mois 34 |
| Central | 25 % | mois 3 | 26 953 au mois 13 | mois 11 |
| Favorable | 53,2 % (borne haute de Wilson) | mois 3 | 15 588 au mois 7 | mois 6 |

Lecture : avec un taux de signature réel entre 8,9 % et 53,2 %, la même société manque de 51 923 au-delà de l'apport ou se finance sans peine. L'enseignement n'est pas un chiffre : il faut **observer plus de propositions** avant de demander le prêt. 24 propositions au même taux de 25 % ramèneraient l'intervalle à 12,0 % à 44,9 %.

## Test écrit d'avance (exemple)

- **Hypothèse** : 8 propositions par mois, au moins 22,0 % signées. Ce taux minimal se lit dans le modèle : c'est celui où le creux après emprunt égale l'apport (30 000).
- **Geste observable** : contrat signé avec premier mois payé, pas un accord oral.
- **Mesure et durée** : 16 propositions en huit semaines, signatures comptées à la fin.
- **Continuer** : au moins 4 signatures (22,0 % x 16 = 3,5, arrondi au-dessus). L'intervalle reste de 10,2 % à 49,5 % : continuer veut dire « compatible », pas « prouvé ».
- **Arrêter ou revoir le financement** : aucune signature. Même la borne haute de Wilson (19,4 %) reste sous 22,0 %.
- **Second tour** (1 à 3 signatures) : 16 nouvelles propositions en changeant une seule variable (le prix, la cible ou le canal), avec les mêmes seuils.

## Une moyenne qui cache deux segments

20 petits contrats à 180 pour 3 heures et 4 gros contrats à 600 pour 4 heures : le revenu moyen est de 78,9 par heure, mais 60 pour les petits et 150 pour les gros. Avec 4 100 de charges fixes et 25 de charge variable par contrat, le résultat du mois est de 1 300. Perdre un petit contrat le ramène à 1 145 ; perdre un seul gros, à 725 (moins 44 %). Un prévisionnel qui ne garde que la moyenne ne voit pas que quatre clients portent près de la moitié du résultat.

## Tables prêtes à citer (formule de Wilson, 95 %)

| Observé | Taux | Intervalle |
| --- | --- | --- |
| 3 sur 12 | 25,0 % | 8,9 % à 53,2 % |
| 4 sur 16 | 25,0 % | 10,2 % à 49,5 % |
| 6 sur 24 | 25,0 % | 12,0 % à 44,9 % |
| 12 sur 48 | 25,0 % | 14,9 % à 38,8 % |
| 2 sur 50 | 4,0 % | 1,1 % à 13,5 % |
| 5 sur 200 | 2,5 % | 1,1 % à 5,7 % |
| 20 sur 50 | 40,0 % | 27,6 % à 53,8 % |

Zéro succès sur n, borne haute unilatérale à 95 % (1 - 0,05 puissance 1/n, proche de 3/n) : n = 10, moins de 25,9 % ; n = 20, 13,9 % ; n = 30, 9,5 % ; n = 50, 5,8 % ; n = 100, 3,0 %.

Ne jamais conclure sur un petit échantillon sans donner l'intervalle. Wilson plutôt que l'approximation par la loi normale, qui donne des bornes négatives ou supérieures à 100 % sur peu de cas.
