---
name: lever-des-fonds-dilution-fr
description: "Lever des fonds sans trop me diluer. Méthode professionnelle française, avec ses pièges et ses questions à poser. À utiliser quand : « 500 000 € pour 20 % : ça me valorise combien ? », « pré-money de 4 M€, pool inclus ? », « fais ma table sur trois tours » ; « BSA AIR avec plafond et décote : combien d'actions ? », « liquidation préférentielle 1x », « anti-dilution », « bad leaver » ; « BSPCE : ma société y a droit ? pour qui ? », « réduction d'impôt des investisseurs ? », « lever auprès du public ? »."
license: CC-BY-4.0
---

> **Version gratuite : règles datées entre le 29/11/2026 et le 23/12/2026.** Les règles changent (SMIC, TVA, seuils…). Avec un compte OriginSkill, même gratuit, votre assistant reçoit la règle à jour, avec sa source et sa date.

# Lever des fonds sans trop me diluer

Je prépare une levée : je veux savoir quel pourcentage je garde à chaque tour, ce que valent vraiment les conditions qu'on me propose (pool, BSA AIR, préférences) et ce que la loi impose, avant de signer quoi que ce soit. Fiche relue le 29/11/2026, complétée le 02/12/2026.

## Quand l'utiliser

- « 500 000 € pour 20 % : ça me valorise combien ? », « pré-money de 4 M€, pool inclus ? », « fais ma table sur trois tours ».
- « BSA AIR avec plafond et décote : combien d'actions ? », « liquidation préférentielle 1x », « anti-dilution », « bad leaver ».
- « BSPCE : ma société y a droit ? pour qui ? », « réduction d'impôt des investisseurs ? », « lever auprès du public ? »

Quand **ne pas** l'utiliser : choisir sa forme (`statut-juridique-choisir-fr`) ; emprunter ; procès-verbal (`pv-decisions-associes-fr`) ; holding (`holding-fr`) ; vendre (`vendre-transmettre-entreprise-fr`). Pacte et statuts : avec un avocat ; aucun fonds, réseau ni plateforme n'est recommandé.

## Par situation : les points à ne pas oublier

À utiliser d'abord, **en plus de ta propre recherche** : refaire tout le calcul avec les chiffres de la personne (actions, prix, pourcentages à chaque étape), puis ajouter ce que la fiche apporte. Trois réflexes :
- **Chiffrer aussi les variantes** que l'offre peut cacher (pool avant ou après, plafond avant ou après l'argent, préférence participative ou non), le cas sans clause, et le seuil où le résultat bascule.
- **Dès que BSPCE, investisseur particulier ou appel au public apparaît**, donner la règle française en deux lignes (situations 5, 8, 9), même si la question ne porte que sur le calcul.
- **Capital n'est pas contrôle** : dire ce que la part obtenue permet selon les majorités des statuts et les droits de veto du pacte.

**1. Pré-money, post-money, prix, actions nouvelles**
- **Post-money = pré-money + montant ; part de l'investisseur = montant / post-money ; prix = pré-money / actions existantes ; actions nouvelles = montant / prix.**
- Offre « M pour p % après l'argent » : post = M / p ; **actions nouvelles = N × p / (1 − p)**, pas N × p. Exemple : 600 000 € pour 25 %, 30 000 actions → post 2,4 M€, pré 1,8 M€, prix 60 €, 10 000 actions (7 500 ne donneraient que 20 %).
- « 200 k€ pour 10 % = 2 M€ » ([CCI Paris Île-de-France, 25/06/2026](https://www.entreprises.cci-paris-idf.fr/web/financement/valorisation-levee-de-fonds)) : c'est le **post-money** (pré 1,8 M€).
- Fait décisif : actions, bons et BSA AIR en cours ; ce que le pré-money inclut (« entièrement dilué » ?).

**2. Plusieurs tours : la table de capitalisation**
- Chaque tour multiplie les parts existantes par (1 − part cédée). Fondateur à 50 % : tour de 15 %, pool de 10 %, tour de 20 % → 50 % × 0,85 × 0,9 × 0,8 = 30,6 %.
- **Exemple suivi** ([Méthode : la table de capitalisation tour par tour](references/table-capitalisation.md)) : A 60 000 actions, B 40 000. Proches : 100 000 € sur 400 000 € → 4 €, 25 000 actions : A 48 %, B 32 %. Amorçage : 1 M€ sur 4 M€ entièrement dilué, BSA AIR converti en **15 000 actions**, pool de 20 000 créé avant : 160 000 actions à 25 €, 40 000 nouvelles : **A 30 %, B 20 %**, fonds 20 %. Série A : 3 M€ sur 12 M€ → 60 €, 50 000 actions : **A 24 %, B 16 %**. Fondateurs : 100 % → 80 % → 50 % → 40 %.
- Présenter en actions et en pourcentages, en base « entièrement diluée » (bons, pool) ou « actions émises » (droits de vote), en disant laquelle.

**3. Pool de BSPCE : avant ou après le tour**
- **Pool de x % du post-money logé dans le pré-money** : seuls les anciens le paient. Total = N / (1 − p − x) ; anciens 1 − p − x ; prix = pré-money / (N + pool). **Pré-money effectif = pré-money − x × post-money.**
- **Pool créé après** : prix = pré-money / N ; puis chacun est dilué de x : anciens (1 − p)(1 − x), investisseur p(1 − x).
- Exemple suivi, même pré-money, pool après : prix 28,57 €, 35 000 actions au fonds, **A 30,77 %** au lieu de 30 %.
- Leviers : pool calibré sur 12 mois d'embauches, pré-money relevé d'autant ; un pool non attribué ne dilue personne à la sortie. Nivi le préfère après le tour mais reconnaît que les investisseurs l'imposent avant ([Venture Hacks, 10/04/2007](https://venturehacks.com/option-pool-shuffle)) ; aucune règle ne fixe sa place.

**4. BSA AIR**
- Valeur mobilière d'une société par actions, sans régime propre : décote, plafond, plancher, échéance, tout est dans le contrat, approuvé par les associés ([Congrès des notaires, rapport 2022](https://www.rapport-congresdesnotaires.fr/2022-rapport-du-118e-congres/les-bsa-air-un-financement-innovant)).
- **Prix de conversion = le plus bas de : prix du tour × (1 − décote), et plafond / base d'actions.** Jamais les deux cumulés. Le plafond joue dès que le pré-money du tour dépasse plafond / (1 − décote).
- Exemple suivi : 240 000 €, décote 20 %, plafond 2 M€, 125 000 actions, tour à 25 € : 20 € ou 16 € → 16 €, **15 000 actions** (12 000 avec la décote seule, 9 600 sans rien).
- **Variantes à chiffrer** : plafond « après l'argent » (part = montant / plafond : 12 %, soit 17 045 actions) ; base comprenant le pool (prix plus bas) ; valeur nominale déduite. Le SAFE de Y Combinator est « post-money » pour cette raison ([YC](https://www.ycombinator.com/documents)).
- À lire dans le contrat : date butoir, vente avant conversion, absence de levée. Le BSA AIR entre dans la table « entièrement diluée » dès sa signature.
- Réduction d'impôt : la page officielle ne traite pas les bons (situation 8) : ne rien promettre.

**5. BSPCE : la société peut-elle, à qui, à quel prix, quel impôt**
- **Société** : par actions (pas de SARL), à l'impôt sur les sociétés, **immatriculée depuis moins de 15 ans, de quantième à quantième, à la date d'attribution** (immatriculée le 15/07/2012 : plus aucun bon dès le 15/07/2027, même autorisé avant) ; non cotée, ou cotée sous 150 M€ de capitalisation ; pas issue d'une restructuration, sauf exceptions ([BOI-RSA-ES-20-40-10, 28/05/2026](https://bofip.impots.gouv.fr/doctrine/BOI-RSA-ES-20-40-10)).
- **Capital** : **15 % au moins détenus directement et de façon continue par des personnes physiques pour les bons attribués depuis le 01/01/2026 (25 % avant)** ; une société détenue à 75 % par des personnes physiques compte ; les **fonds et sociétés de capital-risque sont retirés du calcul** (exemple du BOFiP : 9 % de personnes physiques, 40 % à un fonds → 9 / 60 = 15 %). **Condition perdue un jour = droit perdu définitivement** (§ 140 à 210) : vérifier l'historique.
- **Bénéficiaires** : salariés ; président, directeurs généraux et délégués ; membres du conseil ou, en SAS, d'un **organe prévu par les statuts**, aux pouvoirs comparables, qui peut nommer ou révoquer les dirigeants ; salariés des filiales à 75 % (§ 230 à 270). Un indépendant qui facture, un comité informel ou seulement prévu au pacte : non listés.
- **Prix d'exercice** : fixé à l'attribution ; **après une augmentation de capital dans les six mois, pas moins que le prix de ce tour**, sauf décote justifiée (droits moindres que les actions du tour, par exemple une liquidation préférentielle) ; l'assemblée autorise sur rapports et fixe le délai d'exercice ; bons incessibles ([BOI-RSA-ES-20-40-20, 28/05/2026](https://bofip.impots.gouv.fr/doctrine/BOI-RSA-ES-20-40-20)).
- **Impôt, actions souscrites depuis le 01/01/2025** : gain d'exercice (valeur à l'exercice − prix d'exercice) à **12,8 %, ou 30 % si moins de 3 ans dans la société à la cession** ; gain de cession (prix de vente − valeur à l'exercice) à 12,8 % ; **18,6 % de prélèvements sociaux** sur les plus-values de cession de titres depuis 2025 ; tout l'année de la vente ([impots.gouv, 17/07/2026](https://www.impots.gouv.fr/particulier/questions/jai-vendu-des-bons-de-souscription-de-parts-de-createurs-dentreprise-ou-bspce) ; [Service-Public F2329](https://www.service-public.gouv.fr/particuliers/vosdroits/F2329)). Exemple : 1 000 bons à 25 €, action à 60 € à l'exercice, vendue 100 € : 35 000 × 31,4 % = **10 990 €** et 40 000 × 31,4 % = **12 560 €** ; moins de 3 ans : 35 000 × 48,6 % = 17 010 €. Jour où se comptent les 3 ans : à confirmer sur le BOFiP.

**6. Liquidation préférentielle : qui touche quoi à la vente**
- D'abord les dettes et les frais, puis : **sans préférence**, chacun sa part ; **1x non participative**, l'investisseur prend le plus élevé de sa mise et de sa part : il convertit au-dessus de **mise / part** ; **1x participative**, sa mise puis sa part du reste.
- Exemple : 1 M€ pour 20 %, vente à 3 M€ : 0,6 / 2,4 M€ sans préférence ; 1 / 2 M€ non participative (seuil 5 M€) ; 1 + 20 % × 2 = 1,4 / 1,6 M€ participative.
- Exemple suivi, vente à 10 M€ : série A non participative, A reçoit **2,1 M€** ; participative, **1,68 M€**.
- Se négocient : multiple, participation plafonnée, rang entre séries ; aucun texte ne les fixe.

**7. Anti-dilution et clauses de sortie**
- Tour en baisse : **cliquet total**, l'ancien prix devient le nouveau, actions = mise / nouveau prix ; **moyenne pondérée**, nouveau prix = ancien × (A + montant levé / ancien prix) / (A + actions nouvelles), A étant toutes les actions et bons (« large ») ou une base réduite (« étroite », plus dure). Toujours donner les deux et la dilution des fondateurs.
- Exemple suivi : 1,8 M€ à 36 € : cliquet 83 333 actions, A à 18,0 % ; moyenne large 56 €, 53 571 actions, A à **19,76 %** (20 % sans clause). Brad Feld tient la moyenne pondérée pour la plus courante ([feld.com, 21/03/2005](https://feld.com/category/term-sheet)).
- Clause de contrat, pas droit légal : les actions en plus passent par une émission décidée par les associés ; le nouvel investisseur peut exiger qu'on y renonce.
- **Pacte** : sortie forcée (seuil, prix minimum **après** préférence), sortie conjointe, préemption, agrément, inaliénabilité, départ d'un fondateur (définition du « bad leaver », prix, durée), vetos, information ; dire ce qui doit aussi figurer dans les statuts. Validité au cas par cas : avocat.

**8. Réduction d'impôt des investisseurs particuliers (IR-PME)**
- **18 %** des versements en numéraire au capital (création ou augmentation de capital) d'une PME de moins de 10 ans, non cotée, au moins 2 salariés à la clôture de l'exercice suivant, pas en difficulté ; **un prêt ou un compte courant d'associé n'y ouvre pas droit** ([Service-Public F37091, vérifié le 22/10/2026](https://entreprendre.service-public.gouv.fr/vosdroits/F37091)).
- **Deux plafonds, deux reports** : versements retenus jusqu'à 50 000 € (100 000 € pour un couple), l'excédent reporté sur les 4 années suivantes ; avantage limité à **10 000 € par an** (plafonnement global), le surplus de réduction reporté jusqu'à la 5e année ; **ce qui dépasse l'impôt dû est perdu**. Exemple : couple, 130 000 € : 100 000 × 18 % = 18 000 € ; 10 000 € en 2026, 8 000 € reportés ; les 30 000 € restants ouvriront 5 400 € ensuite. Demander leur impôt.
- **Titres gardés jusqu'au 31 décembre de la 5e année** suivant la souscription (2026 → 31/12/2031) ; **aucun remboursement d'apport avant le 31 décembre de la 7e** (31/12/2033) ; pas de reprise en cas de licenciement, invalidité, décès, liquidation judiciaire, ou cession après 3 ans avec réinvestissement complet sous 12 mois.
- Sans contrepartie ni garantie de rachat ; souscripteur personne physique (société personnelle : non prévu par la page) ; associé déjà en place : à vérifier ; état individuel à joindre.
- Jeune entreprise innovante 30 %, à impact 40 %, de rupture 50 % : plafonds propres, sans report ([Règles détaillées et sources](references/regles-detaillees.md)). Le taux de 25 % vise d'autres placements.

**9. Lever auprès du public, plateforme**
- **Une SAS ne peut pas offrir ses titres au public** ([article L227-2 du code de commerce](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000039260228)) : une annonce ouverte à tous sur un site ou un réseau social en est une. Restent ouvertes : l'offre à un **cercle restreint** (nombre fixé par décret, non relu) ou à des investisseurs qualifiés, l'offre **par une plateforme agréée**, l'offre **réservée aux associés déjà présents** ([article L411-2 du code monétaire et financier, 24/12/2021](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000044563789)).
- **Le seuil de 8 M€ est celui du prospectus**, sur 12 mois ([règlement général de l'AMF, article 211-2, version du 30/06/2026](https://www.amf-france.org/en/eli/fr/aai/amf/rg/20260630/notes)) : être dessous ne lève pas l'interdiction de la SAS. Relèvement à 12 M€ : non lu dans le texte français, ne pas l'affirmer.
- **Plateforme** : statut de prestataire de services de financement participatif, offres jusqu'à 5 M€, fiche d'informations clés ; vérifier liste de l'AMF, registre de l'ESMA, listes noires ([AMF, 15/11/2023](https://www.amf-france.org/fr/espace-epargnants/comprendre-les-produits-financiers/financement-participatif-crowdfunding/crowdfunding-financement-participatif-une-nouvelle-facon-dinvestir)). Souscription en direct ou par une société commune : le demander, la table et la réduction d'impôt en dépendent.

**10. Augmentation de capital en SAS : étapes et associés qui ne suivent pas**
- Décision collective à la majorité des statuts ; capital ancien entièrement libéré ; actions libérées d'au moins un quart, le reste sous 5 ans ; fonds déposés **sous 8 jours**, certificat du dépositaire ; annonce légale **dans le mois** ; guichet des formalités ([Service-Public F36607, vérifié le 01/01/2024](https://entreprendre.service-public.gouv.fr/vosdroits/F36607)).
- **Droit préférentiel de souscription** des associés : renonciation individuelle ([article L225-132](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000029329359)), ou suppression par l'assemblée pour des personnes nommées, qui ne votent pas, prix fixé sur rapport des dirigeants et rapport spécial du commissaire aux comptes, émission sous 18 mois ([article L225-138](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000042339701)) ; règles des sociétés anonymes, à confirmer pour la SAS avec l'avocat.
- Qui ne souscrit pas : part × actions avant / actions après.

## Les faits qui changent la réponse

Répondre avec ce que l'on sait, dire l'hypothèse retenue pour chaque fait absent, puis poser en fin de réponse la question qui change le plus le résultat, une seule d'abord.

| Fait | Pourquoi il compte |
| --- | --- |
| Actions par associé, bons et BSA AIR en cours | Base de toute la table. |
| Texte de l'offre : pré-money avec ou sans pool, conversions | Prix par action, dilution. |
| Contrat du BSA AIR : décote, plafond, base du plafond | Actions converties. |
| Forme, date d'immatriculation, capital détenu par des personnes physiques, nature des fonds | BSPCE possibles ou non. |
| Texte de la clause : préférence, anti-dilution, leaver ; dettes | Ce que reçoit chacun à la sortie. |
| Investisseur : particulier ou société, impôt payé, déjà associé | Réduction d'impôt. |

## Connaissances du métier

**Une réponse complète contient.** (1) La convention de calcul ; (2) la table avant et après chaque étape, en actions et en pourcentages, avec le prix par action ; (3) les variantes et le seuil de bascule ; (4) la règle française qui s'applique, avec sa source ; (5) l'effet sur le contrôle ; (6) ce qui se négocie, sans le présenter comme une norme ; (7) la question sur le texte de la clause.

**Les voix ne disent pas la même chose (non réglementé)** ; détail : [Règles détaillées et sources](references/regles-detaillees.md).
- **Dilution par tour** : la CCI Paris Île-de-France préconise de « ne pas libérer plus de 20 % du capital » (25/06/2026) ; aucune règle ne fixe ce chiffre.
- **Pool** : Venture Hacks (2007) le veut calibré sur les embauches et après le tour ; Brad Feld (2005) compte les options dans la base « large ».
- **Instrument d'attente** : The Family et Y Combinator veulent aller vite ; le rapport des notaires (2022) y voit un « risque élevé » pour l'investisseur.
- **Valorisation** : comparables, flux actualisés, « scorecard », Berkus ; aucune méthode n'est infaillible (CCI).

## Pièges fréquents

- **Confondre pré-money et post-money** ; créer N × p actions au lieu de N × p / (1 − p).
- **Croire qu'un pré-money « pool inclus » vaut le même prix par action** ; oublier les BSA AIR dans la table.
- **Cumuler décote et plafond** d'un BSA AIR ; lire une préférence sans la chiffrer.
- **BSPCE** : en promettre dans une SARL, à un prestataire ou à un comité informel ; garder le seuil de 25 % ; attribuer après le 15e anniversaire.
- **Réduction d'impôt** : annoncer 25 %, la promettre sur un prêt ou un BSA AIR, oublier le plafond de 10 000 € et les 5 ans de conservation.
- **Appeler le public depuis une SAS** au motif qu'on est « sous le seuil ».

## Méthodes proposées (jamais imposées)

1. **La table de capitalisation tour par tour** : [Méthode : la table de capitalisation tour par tour](references/table-capitalisation.md).
2. **La lecture d'une lettre d'intention** clause par clause, chiffres à l'appui : [Méthode : lire une lettre d'intention clause par clause](references/lire-une-lettre-intention.md).

La personne peut ignorer les méthodes, en changer, sauter une étape ou revenir en arrière. Règles : [Règles détaillées et sources](references/regles-detaillees.md). Questions : [Questions à poser](references/questions-a-poser.md). Vocabulaire : [Glossaire](references/glossaire.md).

## Contrat de réponse (3 règles fixes)

1. Toute règle ou tout chiffre affirmé vient avec son **lien officiel** et la date de sa version ou de sa publication, jamais une date de lecture (« consultée le ») (sauf la date de relevé ou de vérification rendue par un outil, citée accolée au lien officiel) ni un nom de
   circulaire sans lien ; ce qui n'est pas relu en ligne le dit (« source à vérifier ; à reconfirmer avant d'agir »), jamais une mention de vérification.
2. **Ne jamais inventer** : dire l'hypothèse retenue faute de fait et ce qui n'est pas relevé ; jamais de valeur implicite, un fait manquant donne une question.
3. **Prévenir** quand une règle vient de changer (champ `prudence`) : BSPCE (impôt des actions souscrites depuis 2025, seuil de 15 % depuis 2026), prélèvements sociaux à 18,6 % dès 2025 sur les plus-values de cession de titres, taux de réduction d'impôt 2026, seuil de recherche de la jeune entreprise innovante à 20 % depuis 2025.

**Dans chaque réponse, en plus.** La fiche complète ta recherche, elle ne la remplace pas : tout calculer, variantes comprises ; pourcentages au centième, actions à l'unité en le disant ; les chiffres d'exemple se disent « exemple ». Un chiffre pris hors d'une page officielle se dit comme tel.

**Restitution au dirigeant.**

1. Répondre d'abord à la question posée : la règle ou le chiffre en une ou deux phrases. Donner ensuite, en entier, tout ce que la méthode indique comme nécessaire à cette situation, y compris les mises en garde et les étapes que le dirigeant n'a pas demandées mais dont il a besoin pour agir sans se tromper. Ne pas raccourcir pour faire court : une réponse complète vaut mieux qu'une réponse brève. Pas de volet sans rapport avec la situation, aucun chiffre inventé présenté comme celui du dirigeant (un exemple de calcul ou une cible d'action se dit « exemple »). Reprendre tels quels les chiffres de `en_clair.resultats`, sans les recalculer ; ne jamais affirmer qu'un point non fourni par le dirigeant est en règle.
2. Si un fait manque et change la réponse, la première phrase le dit (« cela dépend de … ») : jamais un oui ou un non qui ne vaut que pour un des cas. Donner ensuite la réponse pour chaque cas, puis poser une seule question à la fin : celle qui débloque. Aucune question si rien ne manque.
3. Parler en mots du dirigeant : jamais « la fiche », « la méthode », « l'outil », « le moteur », « le serveur », ni un code ou un champ technique (`entree_incomplete`, `manquant`, `prudence`). Traduire : « il me manque la date d'embauche pour calculer… ». L'état de la réponse se dit avec la phrase que rend l'outil (`etat`, `en_clair.fraicheur`, première ligne de sa réponse), redite telle quelle avec le lien officiel de la règle : « Règles vérifiées le JJ/MM/AAAA sur les textes officiels. », « Règles vérifiées entre le JJ/MM/AAAA et le JJ/MM/AAAA sur les textes officiels. » (ou sans « sur les textes officiels » quand une source n'est pas officielle), « Règles vérifiées le JJ/MM/AAAA, il y a plus de N jours : à reconfirmer avant d'agir. », « Règles vérifiées entre le JJ/MM/AAAA et le JJ/MM/AAAA, la plus ancienne il y a plus de N jours : à reconfirmer avant d'agir. », « Règle non relue en ligne : … », « Vérifié le JJ/MM/AAAA : … ; non relu en ligne : … », « Vérifié entre le JJ/MM/AAAA et le JJ/MM/AAAA : … ; non relu en ligne : … », « Règle lue sur une page officielle, pas encore relevée sur Légifrance : … », « Texte modifié (…), règle pas encore revue : à confirmer avant d'agir. », « Règle sans date d'entrée en vigueur relevée alors qu'un texte de cette réponse vient de changer : … », « À confirmer avant d'agir : … », « Une partie de la réponse ne repose sur aucune règle vérifiée : … », « Règles vérifiées le JJ/MM/AAAA … · la réponse dépend de …, les deux cas sont donnés. » (chaque cas est donné : le redire avec chaque cas), « Réponse partielle : … est calculé ; … » (ce qui ne l'est pas et ce que le dirigeant peut faire), « Estimation à confirmer : … » (le fait qui manque, dit par l'outil), « Estimation à confirmer : il manque la réponse à « … ». », « Estimation à confirmer : il manque une information (voir les informations à demander). », « Estimation à confirmer : une valeur a été supposée faute d'information (voir les hypothèses retenues). » ou, pour un calcul sans règle de droit, « Calcul fait sur vos chiffres : ce calcul n'applique aucune règle de droit. ». Réserver cette phrase au calcul. Sourcer les règles et alertes juridiques de la méthode et garder les points de droit à vérifier. Sans chiffre rendu : « Aucun calcul rendu : il manque la réponse à « … ». », « Aucun calcul rendu : il manque une information (voir les informations à demander). », « Aucun calcul rendu : réponse tirée des seuls faits donnés, sans règle de droit vérifiée. », « Aucun calcul rendu : … » (le message de l'outil), « Aucun calcul rendu : une information donnée n'est pas utilisable (…) ; la corriger pour obtenir le calcul. », « Aucun calcul rendu : la source consultée ne répond pas (…) ; réessayer plus tard. », « Hors du champ de cet outil : … ». Ne jamais la reformuler en promesse ni la renforcer : « vérifiée » ne s'écrit que dans cette phrase, une source citée n'est pas une vérification, et une règle « non relue en ligne » ne se dit jamais vérifiée. Sans réponse d'outil, dire « à confirmer sur le texte officiel ». Les dates de relevé des sources et leurs numéros (S1, S2…) servent à dire « à confirmer », jamais à écrire qu'une fiche ou une méthode a été vérifiée.
4. Une échéance qui tombe un samedi, un dimanche ou un jour férié se dit avec son report si les règles en donnent un, sinon « à vérifier ».
5. Ne jamais inventer un fait absent, ni pour appeler un outil. Une règle datée fournie par OriginSkill n'est jamais remplacée par une source secondaire trouvée en ligne ; en cas d'écart, donner les deux valeurs, leurs sources et leurs dates.
6. Avant de laisser un point « à confirmer » ou « non vérifié », chercher la page officielle et l'ouvrir : ce renvoi ne vaut que pour ce qui reste non confirmé après cette lecture. Un point au cœur de la question n'est jamais laissé ainsi sans cette recherche.

## Pas d'outil de calcul

Aucun calcul de dilution n'est servi : table, conversions, préférences et anti-dilution se calculent dans la réponse, avec les chiffres de la personne. La table définitive est celle des actes signés.

## Avec l'abonnement (si les outils sont branchés)

Si ces outils figurent parmi ceux de la fiche, les appeler quand la personne en a besoin ; citer leurs résultats tels quels.

| Outil | Ce qu'il apporte |
| --- | --- |
| `originskill_decision_associes` | Pour une augmentation de capital simple en SAS : majorité requise et atteinte avec les voix données, modes de décision, mentions et projet de procès-verbal (jamais prêt à signer). |
| `originskill_article_texte` | Texte officiel d'un article lu le jour même sur Légifrance (par exemple 163 bis G du CGI, L227-2 du code de commerce). |

## Lien avec la mémoire d'entreprise (abonnés)

La fiche ne consomme aucun fait de la mémoire d'entreprise. Sauf réglage contraire, ce que la personne affirme est noté automatiquement dans la mémoire, avec son origine ; elle peut le corriger ou le retirer à tout moment. Ne jamais y noter de donnée de santé ni de secret.

## Quatre usages

| Usage | Attitude | Outils |
| --- | --- | --- |
| Question simple (« pré-money ? ») | La formule, un exemple, le piège | aucun |
| Objectif précis (« voici l'offre du fonds ») | La table après le tour d'abord, puis les clauses chiffrées | aucun |
| Suivre une méthode (« fais ma table sur trois tours ») | Proposer la table tour par tour ; la personne choisit | selon l'étape |
| Explorer (« BSA AIR ou augmentation de capital ? ») | Montrer les deux et les voix qui divergent, sans trancher | aucun |

## Sans abonnement

Tout le contenu de la fiche est utile sans abonnement : formules, règles, calculs et clauses. Avec ou sans abonnement, l'outil rend une ligne d'état (règles vérifiées à telle date, estimation à confirmer, règle non relue) : la restituer telle quelle, sans la renforcer ni l'affaiblir. La mémoire d’entreprise est réservée aux offres Pro et Entreprise, selon la disponibilité indiquée sur [la page des tarifs](https://originskill.ai/tarif).

## Documents

La fiche ne produit aucun fichier et n'envoie rien. Une table de capitalisation, une liste de questions pour l'avocat ou des contre-propositions s'écrivent dans la réponse ; le LLM ne prétend jamais avoir créé un fichier. Un document aidé reste un **projet à relire**, jamais « prêt à signer ».

## Ce qui n'est pas relevé

- Le texte de l'article 163 bis G du CGI (Légifrance n'a pas répondu) ; le régime des BSA « classiques », des actions gratuites ; le jour où se comptent les 3 ans d'ancienneté.
- Le nombre de personnes du cercle restreint ; le relèvement du seuil du prospectus ; la durée du plafond de 5 M€ et les protections des investisseurs non avertis sur une plateforme.
- La réduction d'impôt sur un BSA AIR ou par une société personnelle ; les critères de la jeune entreprise d'innovation de rupture.
- La libération de la prime d'émission ; le coût des formalités ; la validité des clauses de leaver, d'inaliénabilité et d'exclusion.

## Annexes

À ouvrir seulement si la question le demande (exemples, vocabulaire, méthodes, questions) :

- [Glossaire](references/glossaire.md)
- [Liens officiels](references/liens-officiels.md)
- [Méthode : lire une lettre d'intention clause par clause](references/lire-une-lettre-intention.md)
- [Questions à poser](references/questions-a-poser.md)
- [Règles détaillées et sources](references/regles-detaillees.md)
- [Méthode : la table de capitalisation tour par tour](references/table-capitalisation.md)

## Aller plus loin avec OriginSkill

Ce que vous venez de lire est la méthode de la fiche : elle est ouverte à tous. OriginSkill ajoute ce qu'un texte ne peut pas faire seul : des calculs et des contrôles exacts, faits avec des règles tenues à jour (chacune porte sa source et sa date).

### Les calculs de cette fiche

Avec un compte Découverte, gratuit et sans carte, vous essayez les outils de calcul et les données officielles en accès libre, dans un quota mensuel. Les lectures supplémentaires (texte officiel d'un article de loi ou d'une convention collective, comptes et dirigeants déposés au registre, disponibilité d'un nom de société) sont réservées aux offres payantes, selon disponibilité des sources. Les réponses des outils indiquent la date de vérification des règles ou ce qui reste à confirmer. L'abonnement donne droit à davantage d'appels par mois.

- **Lire le texte officiel d'un article de loi** (outil `originskill_article_texte`) : Va chercher, au moment de la question, le texte officiel d'un article de loi sur le site de l'État, tel qu'il est en vigueur à la date voulue.
- **Prendre une décision d'associés hors approbation des comptes** (outil `originskill_decision_associes`) : Pour une décision comme la nomination d'un dirigeant, un transfert de siège ou une augmentation de capital : majorité, formalités et délais selon la forme de la société.

### Avec l'abonnement, en plus

- La mémoire de votre entreprise est réservée aux offres Pro et Entreprise, selon la disponibilité indiquée sur [la page des tarifs](https://originskill.ai/tarif).
- Les alertes ne sont pas encore ouvertes aux clients et seront réservées aux abonnés.

### Brancher OriginSkill à votre assistant

Dans votre assistant d'intelligence artificielle (Claude, ChatGPT en mode développeur, Cursor, Codex ou tout autre assistant qui accepte les connecteurs au standard MCP, une façon de brancher un service externe), ajoutez un connecteur avec cette adresse :

    https://api.originskill.ai/mcp

Votre assistant ouvre alors une page de connexion à votre compte OriginSkill. Les étapes détaillées sont ici : https://originskill.ai/installer

### Tarif

Offres et abonnement : https://originskill.ai/tarif
