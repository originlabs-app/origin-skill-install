# Exemple chiffré complet : six chantiers, deux classements, une décision

Cas d'école, hypothèses inventées pour l'exercice (aucune donnée réelle) : un petit logiciel de facturation pour artisans, 1 200 clients payants, une équipe de deux développeurs. Capacité du trimestre : 13 semaines, soit 6 personnes-mois ; on compte 1 personne-mois = 2 semaines de l'équipe de deux (arrondi). Résultat visé du trimestre : garder les clients et en gagner, c'est-à-dire plus de marge récurrente.

Échelles de RICE : Impact 3 / 2 / 1 / 0,5 / 0,25 ; Confiance 100 % / 80 % / 50 % ; Effort en personnes-mois ; Portée en clients touchés sur le trimestre.

## Les six chantiers

| Chantier | Portée (clients, trimestre) | Impact | Confiance | Effort (pers.-mois) | Durée (semaines) |
| --- | --- | --- | --- | --- | --- |
| A. Relances automatiques des factures impayées | 800 | 2 | 80 % | 2 | 4 |
| B. Refonte de l'inscription | 900 | 1 | 80 % | 2 | 4 |
| C. Paiement en ligne sur la facture | 600 | 2 | 80 % | 3 | 6 |
| D. Refaire la base de données (dette technique) | 1 200 | 0,5 | 50 % | 3 | 6 |
| E. Tableau de bord de rapports | 700 | 1 | 50 % | 4 | 8 |
| F. Fonction sur mesure du plus gros client | 1 | 3 | 100 % | 2 | 4 |

## Classement 1 : RICE = Portée x Impact x Confiance / Effort

- A : 800 x 2 x 0,8 / 2 = 1 280 / 2 = **640**
- B : 900 x 1 x 0,8 / 2 = 720 / 2 = **360**
- C : 600 x 2 x 0,8 / 3 = 960 / 3 = **320**
- D : 1 200 x 0,5 x 0,5 / 3 = 300 / 3 = **100**
- E : 700 x 1 x 0,5 / 4 = 350 / 4 = **87,5**
- F : 1 x 3 x 1 / 2 = **1,5**

Ordre RICE : A, B, C, D, E, F. Le chantier F finit dernier, parce que le plus gros client compte pour 1 en portée.

## Classement 2 : coût du retard divisé par la durée (forme « CD3 »)

Le coût du retard est la marge perdue pour chaque semaine de plus avant la mise en service. Estimations de l'exercice, avec leur calcul :

- A : 400 clients l'utilisent (la moitié de 800) et gardent chacun 1,25 € de marge par semaine : 400 x 1,25 = **500 € par semaine**. Divisé par 4 semaines : **125**.
- B : environ 70 inscriptions par semaine (900 / 13), +4 points de conversion en clients payants, soit 70 x 0,04 = 2,8 clients en plus par semaine, chacun valant 300 € de marge : 2,8 x 300 = **840 € par semaine**. Divisé par 4 : **210**.
- C : 300 clients l'utilisent (la moitié de 600), 1 € de marge par semaine chacun : **300 € par semaine**. Divisé par 6 : **50**.
- D : une panne grave a 10 % de chances par trimestre et coûterait 50 000 € ; perte attendue 0,10 x 50 000 = 5 000 € par trimestre, répartie sur 13 semaines : 5 000 / 13 = **384,6 € par semaine** (approximation : le risque est supposé constant). Divisé par 6 : **64,1**.
- E : **100 € par semaine** (un peu moins de départs). Divisé par 8 : **12,5**.
- F : pas de coût par semaine. Le client verse 60 000 € par an (le plus gros contrat), son contrat se renouvelle dans 14 semaines et il partira sans la fonction : le coût est nul jusqu'à la date, puis de 60 000 € d'un coup. Il ne se classe pas par CD3 : il se place par sa **date de début au plus tard**.

Ordre CD3 (hors F) : B 210, A 125, D 64,1, C 50, E 12,5.

## Comparaison des deux classements

| Rang | RICE | Coût du retard / durée |
| --- | --- | --- |
| 1 | A relances (640) | B inscription (210) |
| 2 | B inscription (360) | A relances (125) |
| 3 | C paiement en ligne (320) | D base de données (64,1) |
| 4 | D base de données (100) | C paiement en ligne (50) |
| 5 | E tableau de bord (87,5) | E tableau de bord (12,5) |
| 6 | F client (1,5) | F : date butoir, hors classement |

Ce qui change : A et B s'échangent (B vaut plus d'argent par semaine, A a un impact plus fort par client) ; D passe devant C parce qu'on l'a exprimé en euros de risque. Ce qui ne change pas : E reste dernier parmi les cinq. Le point décisif est F : RICE le met sixième, ce qui ferait manquer la date.

Valeur de l'ordre : faire B (4 semaines) puis A (4 semaines) coûte 840 x 4 + 500 x 8 = 3 360 + 4 000 = **7 360 €** de retard cumulé ; faire A puis B coûte 500 x 4 + 840 x 8 = 2 000 + 6 720 = **8 720 €**. L'écart est de 1 360 € sur huit semaines, pour les mêmes deux chantiers.

## Les combinaisons qui tiennent dans la capacité (13 semaines), toutes chiffrées

Avant de recommander, on écrit les plans possibles avec capacité consommée, marge et valeur attendue. B et A sont d'abord, F est le chantier à date butoir (60 000 € en jeu à la semaine 14). Retard cumulé = somme, pour chaque chantier, de son coût par semaine x la semaine de fin (A : 500 €, B : 840 €).

| Plan | Capacité consommée | Marge | Retard cumulé de A et B | Contrat de 60 000 € si tout dérape de moitié |
| --- | --- | --- | --- | --- |
| 1. B, A, F | 12 semaines | 1 | 840 x 4 + 500 x 8 = 7 360 € | perdu (F fini semaine 18) |
| 2. B, F, A | 12 semaines | 1 | 840 x 4 + 500 x 12 = 9 360 € | gardé (F fini semaine 12) |
| 3. B, F seulement, A au trimestre suivant | 8 semaines | 5 | 840 x 4 + 500 x 13 = 9 860 € au moins | gardé (F fini semaine 12) |
| 4. B, A, C ou B, A, D | 14 semaines | -1 | dépasse la capacité de 1 semaine | hors plan : à ne pas recommander sans dire ce qu'on retire |

Lecture : le plan 1 coûte le moins en retard mais perd le contrat au moindre dérapage ; le plan 2 paie 2 000 € pour s'en protéger ; le plan 3 paie 500 € de plus que le plan 2 et laisse 5 semaines de marge au lieu d'une. Le choix dépend du fait décisif (le renouvellement tient-il vraiment à F ?) : si F n'est qu'un souhait, le plan 1 ; si c'est une condition, le plan 2 ou 3. Tant que ce fait manque, on donne les deux et on pose la question.

## Le chantier à date butoir

Renouvellement dans 14 semaines, chantier de 4 semaines : il doit être fini à la semaine 14 au plus tard, donc commencé semaine 10 au plus tard. Avec 2 semaines de marge : commencer au plus tard semaine 8.

Deux plans possibles, trois premiers chantiers B (semaines 1 à 4), puis :

- **Plan 1 : A puis F** (A semaines 5 à 8, F semaines 9 à 12). Retard cumulé de B et A : 7 360 €. F fini semaine 12.
- **Plan 2 : F puis A** (F semaines 5 à 8, A semaines 9 à 12). Retard cumulé : 840 x 4 + 500 x 12 = 3 360 + 6 000 = 9 360 €, soit **2 000 € de plus** que le plan 1 (A est retardé de 4 semaines x 500 €).

Test d'un dépassement de moitié (chaque chantier prend 1,5 fois plus longtemps : 6 semaines au lieu de 4) :
- Plan 1 : B finit semaine 6, A semaine 12, F semaine 18, soit 4 semaines après le renouvellement : le contrat est perdu (60 000 €).
- Plan 2 : B semaine 6, F semaine 12, avant la semaine 14 : le contrat est gardé ; A finit semaine 18.

L'assurance coûte 2 000 € de retard supplémentaire ; elle évite une perte de 60 000 € si l'estimation dérape de moitié. Dès que la probabilité d'un tel dérapage dépasse 2 000 / 60 000, soit 3,3 %, le plan 2 est le bon (comparaison d'espérances, hypothèses de l'exercice).

## Décision

- **Maintenant** (semaines 1 à 12) : B inscription, puis F fonction du gros client (si les trois questions sur la demande du client sont confirmées, voir le fichier des cas particuliers), puis A relances. Total 12 semaines sur 13 : une semaine de réserve.
- **Ensuite** (trimestre suivant) : D base de données, C paiement en ligne. Pour D, une mesure peu coûteuse tout de suite (par exemple vérifier que les sauvegardes se restaurent) est une idée de la fiche, pas d'un auteur, à faire estimer par l'équipe.
- **Plus tard** : E tableau de bord, à retester avec le besoin exprimé par les clients (fiche `tester-une-idee`).

Ce que l'exemple ne dit pas : les 10 %, les 50 000 €, les 300 € de marge, les adoptions à 50 % sont inventés. Les refaire avec des chiffres réels ; si un classement bascule quand on les change de 30 %, la décision tient au jugement, pas au score. Il faut aussi que la capacité (13 semaines) soit réelle : congés, support et pannes la réduisent.
