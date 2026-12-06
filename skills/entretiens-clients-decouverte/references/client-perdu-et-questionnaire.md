# Client perdu et questionnaire en ligne

Sommaire : l'entretien d'un client perdu, le script, ce qu'on cherche, le questionnaire, le montrer à un financeur, la marge d'erreur, le pourcentage.

## L'entretien d'un client perdu

**Ce que disent Moesta et Spiek** (page « switch interview » de leur site) : recruter les personnes qui ont changé dans les 30 à 90 derniers jours, y compris celles qui ont failli changer, pas les clients les plus contents ; les détails disparaissent au-delà de 90 jours environ ; ouvrir en disant qu'on reconstitue ce qui s'est passé, qu'il n'y a pas de mauvaise réponse ; partir du premier déclic ; avancer événement par événement ; garder leurs mots ; mener l'entretien à deux. Durée : 45 à 90 minutes, et la page prévient qu'en se pressant on obtient des opinions, pas des événements.

**La fiche voisine `fideliser-reduire-attrition`** traite les causes de départ et les leviers ; elle donne ses propres repères de délai et de nombre, et recommande quelqu'un qui n'a ni vendu ni servi le client.

**Lecture de la fiche** :
- Plus le départ est récent, mieux c'est ; un départ plus ancien reste interrogeable, en tenant les détails pour fragiles.
- Si le client donne moins de temps, garder la chronologie et ne pas sauter aux raisons.
- Dans une petite équipe, quand le dirigeant a lui-même suivi le client : un associé ou un salarié extérieur au compte ; à défaut, le dirigeant, qui le dit en ouvrant et ne défend rien.
- Interroger celui qui a décidé du départ, pas seulement l'interlocuteur habituel.
- Aucune offre pendant l'échange ; une proposition, si elle vient, vient plus tard et séparément.
- Un devis refusé est un prospect perdu, pas un client perdu : même script, en partant de la demande de devis.

**Message de demande (projet à relire)** : « Bonjour, vous avez arrêté de travailler avec nous. Je ne cherche pas à vous faire revenir : je voudrais comprendre ce qui s'est passé pour faire mieux. Auriez-vous [durée], au moment qui vous arrange ? Merci. » Écrire la durée vraie (Moesta et Spiek prévoient 45 à 90 minutes).

**Script (projet à relire)**
1. « Merci d'avoir dit oui. Il n'y a pas de mauvaise réponse, je veux reconstituer ce qui s'est passé. »
2. « Quand avez-vous commencé à penser à changer ? » (le premier déclic)
3. « Que s'est-il passé ensuite ? »
4. « Qu'aviez-vous essayé avant de partir ? Qu'avez-vous regardé d'autre ? »
5. « Qui a participé à la décision ? Qu'est-ce qui a fait pencher ? »
6. « Qu'est-ce qui vous retenait ou vous inquiétait ? »
7. « Si j'ai bien compris, [les faits dans l'ordre, avec ses mots]. Qu'ai-je déformé ? »
8. « Qu'ai-je oublié de vous demander ? »

**Forces à repérer** (Moesta et Spiek) : la poussée de la situation, l'attrait du nouveau, la crainte du changement, l'habitude. Le changement a lieu quand la poussée et l'attrait dépassent la crainte et l'habitude : un client resté malgré une raison de partir est aussi une donnée.

**Lecture** : la raison donnée en premier peut être une raison polie ; Nielsen décrit trois écarts (arranger pour plaire, mal se souvenir, justifier après coup). Remonter la chronologie, repérer l'événement qui a fait basculer, noter ce que le client paie et fait maintenant. Un seul départ ne fait pas une règle : interroger aussi d'autres partis et des clients restés. Pour se différencier des concurrents à partir des départs : `clarifier-mon-offre`.

## Le questionnaire

| Question posée | Questionnaire ? | Pourquoi |
| --- | --- | --- |
| Quelle part de mes clients est satisfaite de la livraison ? | Oui, si la liste et les répondants sont les bons | chiffré et déclaratif (Brown, NN/g) |
| Que feront-ils si je lance ceci ? | Il ne le prédit pas | ce que les gens disent n'est pas ce qu'ils font (Nielsen) |
| Pourquoi sont-ils partis ? | Mal | un « pourquoi » se traite en qualitatif (Brown) |
| Quelle part vit le problème entendu en entretien ? | Oui, après les entretiens | on mesure ce qu'on a entendu (Ulwick) |

Conseils de Bpifrance Création (page d'août 2023) : questions courtes ; tester le questionnaire au préalable sur une petite partie de l'échantillon ; 800 personnes interrogées ne donnent pas des résultats deux fois plus fiables que 400 ; retour par courrier parfois de 5 % au plus ; l'internaute interrogé n'est pas forcément le prospect visé ; pour la taille de l'échantillon, se rapprocher d'un spécialiste des enquêtes.

Positions : Hall, dans son livre cité par Brown (NN/g), écrit que le questionnaire est l'outil de recherche le plus dangereux ; Sharon, cité par Brown, le juge le plus difficile à bien faire et le plus facile à lancer. Ulwick mesure, par enquête sur une population statistiquement valide, l'importance et la satisfaction de chaque attente d'abord trouvée en entretien.

## Le montrer à un banquier, un associé, un financeur

- Le présenter comme une indication : dates, qui a été invité, par quel canal, combien ont répondu, question exacte posée.
- Dire ses limites : réponses volontaires, réseau d'un proche, intention déclarée.
- Ajouter ce que les gens font : ventes réelles, prix payés, achats répétés, précommandes, essai de vente (salon, marché, boutique éphémère), entretiens avec des acheteurs.
- Ajouter la zone, les concurrents, la saison, et des prévisions bâties sur ces faits (`taille-de-marche`).
- Ne calculer aucun chiffre d'affaires à partir d'un « oui, j'achèterais », et ne pas prédire la décision du financeur.

## Marge d'erreur (calcul)

**Seulement si les personnes sont tirées au hasard dans une liste et que presque toutes répondent** (lecture de la fiche pour la seconde condition). L'écart-type d'une proportion donne, à 95 % et autour de 50 %, environ 1,96 × √(0,25 ÷ n), soit **98 ÷ √n points** : c'est la formule simple que le manuel du NIST rapporte comme la plus utilisée, tout en lui préférant celle de Wilson, dont la borne basse ne peut pas être négative. Quand on interroge une part notable d'une liste de N personnes, le cours STAT 506 de Penn State multiplie la variance par (N − n) ÷ (N − 1), donc la marge par sa racine.

| Réponses (tirage au hasard, presque tous répondants) | Marge (liste très grande) |
| --- | --- |
| 30 | ±17,9 |
| 46 | ±14,4 |
| 100 | ±9,8 |
| 200 | ±6,9 |
| 400 | ±4,9 |

Exemple : 200 personnes tirées au hasard sur 380 qui répondent toutes : 6,9 × √(180 ÷ 379) = 6,9 × 0,689 = ±4,8 points. Si les réponses sont volontaires, ou si beaucoup de personnes tirées n'ont pas répondu, aucune de ces marges ne s'applique.

## Donner un pourcentage (lecture de la fiche)

- Toujours donner le compte : « 31 sur 46 répondants ».
- Ne parler d'un pourcentage de toute la clientèle que si les personnes ont été tirées au hasard et que presque toutes ont répondu (avec la marge ci-dessus), ou si presque toute la liste a répondu. Dans ce second cas, donner les bornes : 40 oui sur 55 répondants parmi 60 clients, c'est au moins 40 et au plus 45 oui sur 60 (si les 5 absents disaient tous oui), soit 66,7 % à 75 %.
- Réponses volontaires d'une petite part de la liste : les citer comme des paroles.
