# Méthode pas à pas et exemple chiffré complet

Tous les chiffres sont d'illustration (monnaie unique, hors taxes) : ni normes, ni repères de marché, jamais à reporter sur l'entreprise d'un dirigeant. Ils sont vérifiés par calcul.

## Les données de départ (celles d'un dirigeant fictif)

- Fixe brut annuel : 36 000. Coût employeur lu sur sa paie : 1,30 fois le brut (soit un taux de charges de 0,30 dans les formules ; ce n'est le taux d'aucun pays).
- Frais (véhicule, déplacements, téléphone) : 6 000 ; outils : 1 200 ; management : 3 heures par semaine pendant 46 semaines à 40 de l'heure.
- Marge : 35 % du chiffre d'affaires. Panier moyen : 8 000. Cycle de vente : 3 mois ; délai de paiement : 1 mois.
- Taux de transformation mesuré par le dirigeant : 10 ventes sur 50 rendez-vous. Capacité : 46 semaines x 35 heures x 60 % en vente = 966 heures ; un rendez-vous consomme 6 heures.

## 1. Coût complet

`36 000 x 1,30 + 6 000 + 1 200 + (3 x 46) x 40 = 46 800 + 6 000 + 1 200 + 5 520 = 59 520`, soit 4 960 par mois.

## 2. Point mort (commission de 4 % du chiffre d'affaires)

`m - c x (1 + charges) = 0,35 - 0,04 x 1,30 = 0,298`
`CA point mort = 59 520 / 0,298 = 199 732`, soit `199 732 / 8 000 = 25 ventes` (24,97).

Variante : 11,43 % de la marge (équivalent à 4 % du chiffre quand la marge est de 35 %) : `59 520 / (0,35 x (1 - 0,1143 x 1,30)) = 199 732`. Les deux assiettes coûtent pareil **à marge constante** ; elles divergent dès que la marge varie d'une vente à l'autre.

## 3. Contrôle de réalité

- Rendez-vous possibles : `966 / 6 = 161`.
- Au taux mesuré (20 %) : `161 x 0,20 = 32,2 ventes`, soit 257 600 de chiffre, 29 % au-dessus du point mort.
- Fourchette de Wilson de 10 sur 50 : 11,2 % à 33,0 %. À la borne basse : `161 x 0,112 = 18,1 ventes`, sous les 25 du point mort ; à la borne haute : 53,2.
- Rendez-vous nécessaires au point mort à 20 % : `25 / 0,20 = 125`, soit `125 x 6 = 749 heures` sur 966 (78 % de la capacité).
- Lecture : le point mort tient seulement si le vrai taux est proche de la mesure ; au bas de la fourchette, il est hors d'atteinte. Un plan qui promet 40 ventes ne passe pas ce contrôle.

## 4. Montée en charge

`4 960 x (3 + 1) = 19 840` avancés avant la première marge encaissée. Les premières signatures arrivent après un cycle : il reste 9 mois pour vendre le chiffre du point mort annuel, soit `199 732 / 9 = 22 192` par mois au lieu de `199 732 / 12 = 16 644` si l'on oubliait la montée en charge.

## 5. Variabilité

À 25 ventes attendues par an, la probabilité de finir à 18 ventes ou moins (72 % de l'attendu) est de 9,2 %, environ une année sur onze. Cette année-là, la commission est à 72 % de la normale : le fixe doit couvrir le revenu minimal du commercial.

## 6. Remise et assiette

Prix 1 000, marge unitaire 300, remise 10 % (100) :
- seuil pour l'entreprise : `300 / (300 - 100) - 1 = 0,50` (+50 % de probabilité de vente) ;
- seuil pour un commercial payé au chiffre : `1 / 0,90 - 1 = 0,111` (+11 %).
Entre +11 % et +50 %, le commercial remise et l'entreprise y perd. Payé sur la marge, son seuil devient celui de l'entreprise.

Deux segments cachés par la moyenne : 4 % du chiffre sur 100 000 de ventes d'un produit à 20 % de marge (commission = 20 % de la marge) et 100 000 d'un produit à 50 % (8 % de la marge) ; moyenne `8 000 / 70 000 = 11,4 %`.

## 7. Paliers et plafond (objectif annuel 300 000 ; 3 % jusqu'à l'objectif, 6 % au-delà)

| Situation | Rétroactif | Marginal |
| --- | --- | --- |
| Ventes 299 999 | 8 999,97 | 8 999,97 |
| Ventes 300 000 | 18 000,00 | 9 000,00 |
| 285 000 puis affaire de 20 000 en décembre | 8 550 vers 18 300 | 8 550 vers 9 300 (9 000 jusqu'à 300 000, puis 5 000 x 6 % = 300) |

Plafond à 450 000 (rien au-delà), palier marginal : à 440 000, affaire de 30 000 : `10 000 x 6 % = 600` si signée cette année, `30 000 x 3 % = 900` l'an prochain. Le report est rationnel pour le commercial ; l'entreprise décale 30 000 de chiffre, 10 500 de marge à 35 %.

Condition de l'accélérateur : `0,06 x 1,30 = 7,8 %` du chiffre, sous la marge de 35 % : chaque vente au-delà de l'objectif reste rentable.

## 8. Simulation sur l'an passé (quatre trimestres, ventes en milliers)

| | T1 | T2 | T3 | T4 | Total |
| --- | --- | --- | --- | --- | --- |
| A | 60 | 80 | 70 | 110 | 320 |
| B | 90 | 90 | 95 | 100 | 375 |
| C | 30 | 160 | 20 | 40 | 250 |

Total 945 000, marge 35 % = 330 750.

| Plan | A | B | C | Total | Part de la marge |
| --- | --- | --- | --- | --- | --- |
| 4 % du chiffre | 12 800 | 15 000 | 10 000 | 37 800 | 11,4 % |
| 3 % jusqu'à 75 000 par trimestre, 6 % au-delà, marginal | 10 800 | 13 500 | 10 050 | 34 350 | 10,4 % |
| Même taux, rétroactif | 15 300 | 22 500 | 12 300 | 50 100 | 15,1 % |

Cas extrême : sans l'affaire de 140 000 (C passe de 160 à 20 au T2), C touche 4 400, 3 300 et 3 300 selon les trois plans : son variable venait d'une affaire. En rétroactif, B touche 22 500 contre 15 000 au taux unique pour les mêmes ventes : il franchit 75 000 chaque trimestre et touche le saut quatre fois.

## 9. Abonnement

Abonnement 200 par mois, marge 70 % = 140, départ mensuel 3 % (constant), commission 600. Première mensualité payée à la signature, départ possible à chaque fin de mois.
- Valeur d'un client sans actualisation : `140 / 0,03 = 4 667` ; la commission en vaut 12,9 %.
- Délai de récupération : `600 / 140 = 4,3`, donc 5 mensualités.
- Clients partis avant la cinquième mensualité : `1 - 0,97^4 = 11,5 %`.
- Marge attendue sur 5 mois : `140 x (1 - 0,97^5) / 0,03 = 659` pour 600 versés : couverte en moyenne, pas pour ces 11,5 % ; la reprise ou l'étalement en 5 mensualités les couvre.

## Variantes selon le fait qui manque

Cycle de vente inconnu, les autres chiffres connus : 1 mois (montée en charge de 2 mois, `4 960 x 2 = 9 920` avancés), 3 mois (4 mois, 19 840), 6 mois (7 mois, `4 960 x 7 = 34 720`). La part de fixe reste tirée du revenu minimal du commercial. Question : « sur vos dix dernières ventes, combien de jours entre le premier contact et la signature ? ».
