# Lire les premiers résultats sans conclure trop vite

Sommaire : formules, tables du lancement, règles de lecture. Pour lire un test fait avant de lancer (fausse porte, page d'attente, entretiens), voir la fiche `tester-une-idee`, qui utilise l'intervalle exact de Clopper et Pearson : ses bornes diffèrent un peu de celles-ci, ne pas mélanger les deux tables dans une même réponse.

## Formules

- **Intervalle de Wilson à 95 %** pour k réussites sur n : centre = (p + z²/(2n)) ÷ (1 + z²/n), demi-largeur = z × racine(p(1-p)/n + z²/(4n²)) ÷ (1 + z²/n), avec p = k/n et z = 1,96. Préféré à l'approximation normale (dite de Wald), dont la borne basse peut devenir négative. Brown, Cai et DasGupta (Statistical Science, 2001) jugent la couverture de Wald erratique et recommandent Wilson ou l'intervalle de Jeffreys pour les petits n, Agresti et Coull pour les grands n (résumé de l'article lu sur la page de l'éditeur ; le corps de l'article n'est pas lu). Aux grands n de cette fiche, Agresti et Coull donne presque les mêmes bornes (63 sur 2 800 : 1,76 % à 2,87 % dans les deux cas ; 14 sur 1 000 : 0,81 % à 2,36 % contre 0,84 % à 2,34 %) : garder Wilson partout.
- **Zéro réussite sur n** : borne haute unilatérale à 95 % d'environ 3 ÷ n (règle de trois) ; valeur exacte 1 - 0,05^(1/n).
- **Écart entre deux canaux** : test exact sur le tableau des deux canaux (loi hypergéométrique). **Bilatéral** si le canal « meilleur » a été repéré en regardant les résultats ; unilatéral seulement si le sens était écrit avant le test.
- Le sens est **bilatéral** pour lire un taux, **unilatéral** pour exclure un taux au-dessus d'une valeur.

## Table du lancement (k sur n)

| Résultat | Taux observé | Intervalle à 95 % |
| --- | --- | --- |
| 63 sur 2 800 (dernier lancement) | 2,25 % | 1,8 % à 2,9 % |
| 6 sur 500 (test de publicité) | 1,2 % | 0,6 % à 2,6 % |
| 1 sur 250 (réseau social) | 0,4 % | 0,1 % à 2,2 % |
| 5 sur 250 (recherche) | 2,0 % | 0,9 % à 4,6 % |
| 9 sur 120 (prévente sur échantillon) | 7,5 % | 4,0 % à 13,6 % |
| 6 sur 1 000 (J+30) | 0,6 % | 0,3 % à 1,3 % |
| 14 sur 1 000 (J+30) | 1,4 % | 0,8 % à 2,3 % |
| 25 sur 1 000 (J+30) | 2,5 % | 1,7 % à 3,7 % |

## Zéro vente sur n personnes exposées (borne unilatérale)

| n | Règle de trois | Borne exacte |
| --- | --- | --- |
| 30 | 10,0 % | 9,5 % |
| 50 | 6,0 % | 5,8 % |
| 100 | 3,0 % | 3,0 % |
| 300 | 1,0 % | 1,0 % |

Lecture : zéro sur 30 laisse possible un taux allant jusqu'à 9,5 %. Pour qu'un zéro écarte un taux requis p, il faut n d'au moins 3 ÷ p : 300 personnes pour p = 1 %, 60 pour p = 5 %. C'est aussi ce qui fixe le budget d'exclusion d'un canal neuf payé au clic ou au contact : avec c le coût d'une personne exposée et B = c × n le budget dépensé, zéro vente borne le coût par vente au-dessus de c ÷ (3 ÷ n) = B ÷ 3 ; pour écarter un coût par vente inférieur à la marge m, il faut B ÷ 3 ≥ m, soit B ≥ 3 × m. Une ou deux ventes dans ce budget n'écartent rien et ne prouvent rien : continuer la lecture avec l'intervalle.

## Règles de lecture

1. **Conclure seulement si l'intervalle est d'un seul côté du taux requis** (celui qui rembourse le lancement). S'il le contient, la réponse est « pas encore », avec le nombre de personnes à exposer pour trancher : rejouer la règle de `plan-30-60-90` avec le taux observé sur des n plus grands. Exemple : 14 sur 1 000 à J+30, N = 53, 3 000 personnes prévues ; si le taux reste à 1,4 %, la règle donne « arrêter » vers 1 500 personnes exposées, soit 500 de plus, une quinzaine de jours au rythme prévu (33 par jour).
2. **Lire par semaine d'exposition.** Les premiers jours touchent la liste chaude, la suite le public froid ; ne pas moyenner, et projeter avec le taux du public qui reste à exposer.
3. **Séparer les canaux** et tester l'écart lui-même, pas le chevauchement des intervalles (deux intervalles peuvent se chevaucher un peu alors que l'écart est établi). Exemple : 1 sur 250 contre 5 sur 250, test exact bilatéral 21,6 % : pas de gagnant. Le segment qui a bien marché devient l'hypothèse du second tour, jamais une conclusion (voir aussi `tester-une-idee`).
4. **Préventes sur échantillon** : l'échantillon est tiré au hasard dans la liste, pas parmi les inscrits les plus actifs, sinon le taux ne s'étend pas au reste. 9 paiements sur 120 = 7,5 % (4,0 % à 13,6 %) ; appliqué à la liste entière de 380 : 15 à 52 ventes.
5. **Délai d'achat** : si l'achat prend des jours, les ventes de la dernière semaine sont encore à venir ; ne pas juger une cohorte avant que le délai d'achat habituel du dirigeant soit écoulé.
6. **Lancement à fenêtre fermée** (vente ouverte quelques jours avec date limite) : les ventes se concentrent à la fin ; lire la fenêtre une fois fermée, jamais projeter ses premiers jours.
