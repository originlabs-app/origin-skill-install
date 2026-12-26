# Calculs : estimer son marché par le bas, contrôler par le haut, calculer à l'envers

Chiffres de l'exemple vérifiés par calcul. Ce sont des hypothèses d'école (atelier de réparation de vélos), jamais des repères de marché.

## Ordre des calculs

1. **Contrôle de réalité.** Sortir ses ventes passées, sa cadence, sa capacité et sa trésorerie. Si le chiffre trouvé ensuite dépasse ce que l'entreprise a déjà fait, dire de combien et ce qui devrait changer pour l'atteindre.
2. **Zone.** En temps de trajet réel (isochrone), tirée de l'origine des clients actuels ou dite comme hypothèse pour une ouverture. Compter la population dans cette surface, pas dans la commune entière.
3. **Segments.** Au moins deux si les paniers, les fréquences ou les temps de service diffèrent. Classer chacun : probable (il achète déjà ce service, dans la zone), plausible (il fait autrement, raison de changer connue), possible (il ne le fait pas). Seul le probable entre dans le calcul de base.
4. **Clients atteignables par segment** = population de la zone (statistique officielle datée) x part concernée x part qui achète aujourd'hui ce service. Chaque part est un fait mesuré ou une hypothèse étiquetée. Pour une vente aux entreprises, compter des acheteurs, pas des établissements.
5. **Chiffre d'affaires du segment** = clients x passages par an x panier hors taxes. Additionner les segments ; ne jamais appliquer un panier moyen mélangé à un seul segment.
6. **Plafond de capacité** : si la demande dépasse la capacité, le marché × capacité / demande donne un plafond théorique à répartition constante. Pour des contrats récurrents identiques, compter les contrats entiers possibles à la fréquence promise dans chaque période et retenir le minimum. Les créneaux restants ne valent pas un contrat.
7. **Concurrents en place** : parts égales = marché / (1 + nombre de concurrents), une hypothèse et non un plancher. La corriger par leur capacité (somme de leurs heures ou places comparée à la demande), leur délai de premier rendez-vous et leurs comptes publiés.
8. **Point mort** = coûts fixes annuels / taux de marge ; en clients : coûts fixes / marge par client et par an.
9. **Calcul à l'envers** : si le point mort dépasse ce que la capacité ou la zone permettent, chercher le segment qui rapporte le plus par heure de capacité et calculer le volume minimal qu'il faut y vendre : heures du segment fort = (point mort - capacité x chiffre par heure du segment faible) / (chiffre par heure du segment fort - chiffre par heure du segment faible). Comparer ce volume à la population de ce segment dans la zone.
10. **Contrôle par le haut** : total officiel daté x part, ou somme du chiffre d'affaires publié des concurrents. Quand l'écart avec le calcul par le bas change la décision, chercher l'hypothèse qui l'explique avant de conclure.

## Exemple (atelier de vélos)

| Ligne | Valeur |
| --- | --- |
| Foyers dans la zone (donnée officielle à sortir, ici fictive) | 12 000 |
| Particuliers clients (18 % utilisent un vélo, 40 % passent par un atelier) | 864 |
| Passages particuliers (1,5 par an) | 1 296 |
| Chiffre d'affaires particuliers (55 euros hors taxes) | 71 280 euros |
| Chiffre d'affaires entreprises de livraison (15 x 6 passages x 400 euros) | 36 000 euros |
| Marché local | 107 280 euros |
| Panier moyen mélangé | 77,4 euros |
| Particuliers au panier mélangé (erreur) | 100 314 euros, soit 41 % de trop |
| Heures demandées (0,9 h par passage particulier, 3 h par passage entreprise) | 1 436 h |
| Capacité (1 100 h facturables) | plafond 82 155 euros |
| Parts égales avec 3 concurrents | 26 820 euros |
| Heures offertes par les 3 concurrents (hypothèse : 1 100 h chacun) | 3 300 h pour 1 436 h demandées |
| Point mort (70 000 euros de coûts fixes, 60 % de marge) | 116 667 euros |
| Chiffre par heure : particulier, entreprise | 61,1 euros, 133,3 euros |
| Heures entreprises minimales pour le point mort dans 1 100 h | 685 h |
| Passages entreprises nécessaires (3 h chacun) | 229 par an |
| Entreprises nécessaires à 6 passages par an | 39, contre 15 comptées |

Lecture : le marché local entier (107 280 euros) est sous le point mort (116 667 euros), et la capacité plafonne à 82 155 euros au mélange actuel ; avec les seuls particuliers, aucune part ne suffit. La somme des capacités des concurrents dépasse la demande calculée : soit la zone est déjà servie et le quart du marché est optimiste, soit la demande est sous-estimée ; le délai de leur premier rendez-vous tranche. La seule voie, à coûts inchangés, est un mélange plus professionnel : au moins 685 heures par an pour des entreprises, environ 39 entreprises à flotte. Question décisive : combien d'entreprises à flotte de vélos sont à portée de l'atelier, et que paient-elles aujourd'hui pour leur entretien ?

## Intervalle d'un taux mesuré

Formule : intervalle de Wilson à 95 %, pour k succès sur n contacts. Zéro succès sur n : borne haute unilatérale à 95 % égale à 3/n (règle des trois). Table prête à citer :

| Mesuré | Taux | Intervalle de Wilson 95 % |
| --- | --- | --- |
| 0 sur 20 | 0 % | 0 à 16,1 % (règle 3/n : 15,0 %) |
| 0 sur 50 | 0 % | 0 à 7,1 % (3/n : 6,0 %) |
| 0 sur 100 | 0 % | 0 à 3,7 % (3/n : 3,0 %) |
| 1 sur 20 | 5 % | 0,9 à 23,6 % |
| 2 sur 20 | 10 % | 2,8 à 30,1 % |
| 2 sur 50 | 4 % | 1,1 à 13,5 % |
| 5 sur 50 | 10 % | 4,3 à 21,4 % |
| 5 sur 100 | 5 % | 2,2 à 11,2 % |
| 10 sur 100 | 10 % | 5,5 à 17,4 % |
| 20 sur 200 | 10 % | 6,6 à 14,9 % |

L'intervalle mesure la variation d'un tirage aléatoire sous les hypothèses du modèle. Si la sélection des répondants est inconnue ou dépend des rencontres, il ne garantit pas la représentativité. Le taux observé et la réserve « si les autres se comportent comme les répondants » suffisent pour une projection simple ([Statistique Canada, échantillonnage non probabiliste](https://www150.statcan.gc.ca/n1/edu/power-pouvoir/ch13/nonprob/5214898-fra.htm), lu le 26/12/2026).

Contacts nécessaires pour qu'un zéro succès écarte un taux t (règle des trois, n = 3/t) : t = 2 % demande 150 contacts, 5 % demande 60, 10 % demande 30, 20 % demande 15.

## Fourchette

- **Bas** : borne basse de Wilson du taux mesuré x population atteignable du segment probable, sans le plausible.
- **Central** : taux observé x population atteignable, plafonné par la capacité.
- **Haut** : borne haute de Wilson x population, plausible compris s'il a donné des paiements, plafonnée par la capacité et par la demande que les concurrents ne servent pas.

Si la décision dépend du point mort, comparer les bornes à ce seuil et repérer l'hypothèse qui le fait franchir.
