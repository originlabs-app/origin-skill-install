# Gros client, dette technique, paris risqués

Les auteurs lus ne traitent pas ces trois cas en détail : ce qui suit est le raisonnement de la fiche à partir de leurs outils, dit comme tel.

## La demande d'un gros client

1. **Besoin général ?** Combien d'autres clients ont le même problème ? Si peu, c'est un projet sur mesure : à facturer comme un projet, pas à classer comme une fonction. Cagan (2009) écrit que le travail du produit n'est pas de trier et documenter des demandes de fonctions ; remonter au problème (pourquoi en a-t-il besoin ?) permet parfois de le résoudre autrement.
2. **Date butoir ?** Renouvellement, menace de départ, pénalité de contrat. Si oui : coût nul jusqu'à la date, puis le montant en jeu. Calculer la date de début au plus tard (échéance moins durée, moins une marge) et ne pas confondre « proche » avec « à faire d'abord ».
3. **Poids financier.** Le client pèse combien dans le chiffre d'affaires et la marge ? Un score de type RICE ne le voit pas (portée de 1 client) ; McBride accepte qu'une dépendance ou une fonction indispensable passe devant.
4. **Marge de sécurité.** Tester un dépassement de moitié de la durée : le plan tient-il ? (exemple chiffré).
5. **Risque de dépendance.** Dire non à un gros client est possible ; dire oui à chaque demande donne un produit qui n'est plus celui des autres clients. Contrat et pénalités : relire le contrat, vérifier le droit du pays.

## La dette technique

- La chiffrer en euros, comme un risque : probabilité par période x coût de l'incident, ou heures perdues par semaine x coût de l'heure. SAFe range « réduction de risque ou ouverture d'opportunité » dans le coût du retard : ce n'est pas un chantier à part.
- La mettre dans la même liste que les autres, avec son coût du retard divisé par sa durée. Dans l'exemple, elle passe de la 4e à la 3e place quand on la chiffre en euros.
- Si elle n'arrive jamais en tête, une part fixe de la capacité (par exemple une demi-journée par semaine) est un choix de gestion, non une règle d'auteur ; la dire comme telle.
- Les petites mesures de protection coûtent souvent bien moins que la refonte : les chiffrer à part.
- Aucun ordre de grandeur sourcé n'est donné pour la part de capacité à y consacrer.

## Les paris risqués

- Repérer lequel des quatre risques de Cagan pèse (valeur, utilisabilité, faisabilité, viabilité).
- Noter honnêtement la confiance (RICE : 50 % ou moins). Un pari à confiance basse et fort impact n'est pas écarté : il est testé à petit prix avant d'être construit (Torres : tester les hypothèses les plus risquées ; fiche `tester-une-idee`).
- Fixer à l'avance ce qui arrêterait le pari (résultat du test, budget en semaines).
- Limiter le nombre de paris en parallèle à ce que l'entreprise peut perdre sans mettre en danger le résultat du trimestre.
