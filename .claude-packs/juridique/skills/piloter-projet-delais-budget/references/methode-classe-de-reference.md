# Méthode : estimer à partir de ses projets passés

Procédure en trois temps décrite par Flyvbjerg (Project Management Journal, 2006, version arXiv lue le 18/11/2026), qui l'attribue à Kahneman et Tversky (1979) et à Lovallo et Kahneman (2003) : choisir une classe de projets passés comparables, établir la distribution de leurs résultats, placer le projet dans cette distribution. Les articles de Kahneman et Tversky et de Lovallo et Kahneman n'ont pas été lus : ce qui leur est attribué vient du texte de Flyvbjerg.

## Étapes

1. Lister les projets passés comparables dont on retrouve le prévu **au moment où le prix ou le délai a été donné** (pas la version révisée) et le réalisé, en jours de travail et en argent. Leur nombre n fixe la couverture atteignable (table ci-dessous).
2. Calculer le ratio réalisé / prévu de chaque projet. Les écrire du plus petit au plus grand.
3. Séparer les groupes de nature différente (première fois ou routine, client connu ou nouveau). Une moyenne globale qui ne ressemble à aucun groupe est un signal de mélange.
4. Choisir la couverture voulue c d'après ce que l'entreprise peut absorber, et retenir le ratio de rang ⌈c × (n + 1)⌉. Trop peu de projets : dire la couverture réelle du plus grand ratio, n / (n + 1). Pour mesurer le risque : ratio supportable = 1 + dépassement absorbable / coût prévu, puis part des projets passés au-dessus, avec Wilson.
5. Multiplier l'estimation du nouveau projet par ce ratio. Donner une fourchette (plus petit ratio et ratio retenu), pas un point.
6. Comparer au seuil de perte, prix / coût prévu.

## Statistique

- Résultat exact, sans hypothèse de loi : si le nouveau projet est comparable aux n passés (échangeable), sa place parmi les n + 1 est équiprobable. Le plus grand ratio observé le couvre avec la probabilité n / (n + 1) ; le k-ième plus grand avec (n + 1 − k) / (n + 1).
- Part de projets qui dépassent : intervalle de Wilson à 95 % (bilatéral). Zéro sur n : borne haute unilatérale exacte 1 − 0,05^(1/n). La règle rapide 3/n la surestime sur peu de projets (0 sur 6 : 39 %, pas 50 % ; 0 sur 10 : 26 %, pas 30 %).

| n | le plus grand ratio couvre | le 2e plus grand couvre |
| --- | --- | --- |
| 3 | 75 % | 50 % |
| 5 | 83 % | 67 % |
| 8 | 89 % | 78 % |
| 10 | 91 % | 82 % |
| 19 | 95 % | 90 % |

| Dépassements | Wilson 95 % |
| --- | --- |
| 2 sur 6 | 10 % à 70 % |
| 3 sur 8 | 14 % à 69 % |
| 4 sur 4 | 51 % à 100 % |
| 5 sur 10 | 24 % à 76 % |
| 8 sur 10 | 49 % à 94 % |
| 0 sur 10 | moins de 26 % (unilatéral) |

## Exemple (chiffres inventés)

Dix projets : six de routine, ratios 1,00 ; 1,10 ; 1,05 ; 1,20 ; 1,15 ; 0,95 (moyenne 1,075) et quatre premières fois, 1,70 ; 2,10 ; 1,60 ; 1,90 (moyenne 1,825). Moyenne des dix : 1,375.
- Projet de 60 jours prévus, première fois : 60 × 1,60 = 96 à 60 × 2,10 = 126 jours. Annoncer 82,5 jours (1,375 × 60) serait faux dans les deux groupes.
- Projet de routine : couverture 80 % → rang ⌈0,8 × 7⌉ = ⌈5,6⌉ = 6 → ratio 1,20, couverture réelle 6/7 = 86 %. Couverture 90 % : rang ⌈0,9 × 7⌉ = ⌈6,3⌉ = 7, plus grand que 6 : l'historique est trop court.
- Risque : 2 700 de dépassement absorbable sur un coût prévu de 27 000 → ratio supportable 1,10 ; 2 projets de routine sur 6 au-dessus (1,15 et 1,20), part de 10 % à 70 %.
- Seuil de perte avec prix 36 000 et coût prévu 27 000 : 1,33. Les quatre premières fois le dépassent : 4 sur 4, Wilson 51 % à 100 %.

## Limites

Flyvbjerg écrit lui-même que la vue extérieure peut manquer des résultats hors de toute expérience passée, et que choisir la classe est plus difficile quand il n'y a pas de précédent. Il écrit aussi que des chefs de projet ne sont fondés à prendre une majoration plus faible que celle de la classe que s'ils prouvent qu'ils estiment mieux que leurs prédécesseurs. Ses majorations chiffrées concernent des projets de transport publics britanniques : jamais transposables.
