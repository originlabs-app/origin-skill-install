---
name: apprentissage-stagiaire-fr
description: "Calculer la rémunération d'un apprenti ou d'un stagiaire. Méthode professionnelle française, avec ses pièges et ses questions à poser. À utiliser quand : Vous voulez embaucher un alternant et savoir combien le payer au minimum, mois par mois, jusqu'à la fin du contrat ; Votre apprenti va avoir 18, 21 ou 26 ans : à partir de quand son minimum augmente ; Vous voulez savoir si une aide de l'État vous est due et de quel montant."
license: CC-BY-4.0
---

> **Version gratuite : règles datées entre le 29/11/2026 et le 22/12/2026.** Les règles changent (SMIC, TVA, seuils…). Avec un compte OriginSkill, même gratuit, votre assistant reçoit la règle à jour, avec sa source et sa date.

# Calculer la rémunération d'un apprenti ou d'un stagiaire

Savoir ce que coûte, au minimum, un alternant en contrat d'apprentissage ou un stagiaire, et si l'État aide. Pour l’apprenti, comparer la loi, la convention et le contrat. Pour le stagiaire, la gratification est due au-delà de deux mois. Le calcul est exact ; ce qui dépend d'un fait que la personne n'a pas donné (date de naissance, durée de présence, taille de l'entreprise,
niveau du diplôme) donne une question, jamais une valeur supposée. Grille Syntec et cycle de formation vérifiés le 16/12/2026.

## Quand l'utiliser

- Vous voulez embaucher un alternant et savoir combien le payer au minimum, mois par mois, jusqu'à la fin du contrat.
- Votre apprenti va avoir 18, 21 ou 26 ans : à partir de quand son minimum augmente.
- Vous voulez savoir si une aide de l'État vous est due et de quel montant.
- Vous accueillez un stagiaire : faut-il le payer, combien, et le stage peut-il durer autant.
- Vous voulez vérifier que la gratification prévue dans une convention de stage est suffisante.

Quand **ne pas** l'utiliser : calculer en détail un contrat de professionnalisation (ses minimums sont donnés plus bas, l'outil ne les calcule pas) ; contrôler la fiche de paie d'un apprenti (fiche `controle-fiche-de-paie-fr` ; les apprentis sont un cas particulier de cotisations) ;
rédiger le contrat (fiche `contrat-travail-fr`) ; les stages de la fonction publique et les stages d'élèves.

## Jusqu’à quand rompre librement le contrat d’apprentissage ?

**Le 45e jour de formation pratique en entreprise est inclus.** Les jours peuvent être discontinus. Relever les présences, pas seulement la date d’entrée du bulletin. Écarter les cours au centre de formation, repos, congés et arrêts maladie. Un jour de cours obligatoire sous contrat est rémunéré sans consommer de jour de pratique. Textes consultés le 16/12/2026, [L6222-18](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000037386025), [L6222-24](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006904020), [Cass. soc., 15 novembre 2023, n° 21-23.949 pour la maladie](https://www.legifrance.gouv.fr/juri/id/JURITEXT000048430284) et [Colmar, 24 novembre 2023, n° 22/00521 pour les cours et repos](https://www.courdecassation.fr/decision/65619d3ef64b618318aec6a5) (passage officiel lu en extrait, arrêt intégral non vérifié).

Appeler `originskill_delais_rh_calculer` avec `calcul` valant `apprentissage`, `date_debut` du contrat signé, `date_reference` du bilan et `calendrier`. Chaque jour civil a une valeur, dans l’ordre, sans trou, jusqu’au 45e jour de pratique (`entreprise`, `ecole`, `repos`, `conge` ou `maladie`). Distinguer le décompte réalisé à la date du bilan de la projection selon le planning à venir. Demander les jours manquants sans inventer des lundis à vendredis.

Si la paie indique une entrée trop tôt, fournir aussi `date_entree_paie` et commencer le calendrier à cette ancienne date. Avant le début réel, utiliser uniquement le planning reconstitué pour cette hypothèse. La date prudente sert à anticiper une contestation. Elle ne prouve pas une présence. Si cette borne est passée, confronter le contrat, le relevé de présence et le calendrier du centre avant de conclure. Faire corriger la paie. **Ne jamais lier rupture ou maintien du contrat à un remboursement.**

Dans ce délai, chaque partie peut rompre sans motiver sa décision, sous réserve des protections applicables. Vérifier notamment accident du travail, protection particulière ou risque de discrimination. Prévoir un écrit remis à l’autre partie avec preuve datée dans le délai. Associer le représentant légal si l’apprenti est mineur. Notifier le directeur du centre de formation et l’organisme chargé du dépôt du contrat. Pas d’indemnité de rupture sauf clause contraire. Au-delà, la rupture libre est fermée, vérifier notamment la possibilité d’un accord écrit des deux parties. Sources consultées le 16/12/2026, [guide de la direction régionale du travail, p. 20 et 25](https://bourgogne-franche-comte.dreets.gouv.fr/sites/dreets-bourg-fc/files/files-spip/pdf/guide_apprentissage_2025_v3.pdf), [R6222-21](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000041771333) et [L6222-21](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000037386022).

## Avant de répondre : l'ordre des règles

1. **Quel régime ?** Le mot « alternance » couvre deux contrats : l'apprentissage et la professionnalisation. S'il n'est pas dit lequel, donner les minimums des deux côte à côte (section « Contrat de professionnalisation » pour le second), dire lequel est détaillé, et poser en dernière ligne la question du type de contrat. Un étudiant de 22 ans en master peut relever des deux.
2. **Stage : formation initiale ou continue ?** La gratification minimale ci-dessous ne vise que les stages de la formation initiale (élève ou étudiant, stage prévu par son établissement d'enseignement). Un adulte qui prépare un titre professionnel, se reconvertit, est demandeur d'emploi ou salarié en formation peut être en formation professionnelle continue : le régime est autre (rémunération par l'État, la région, France Travail, l'opérateur de compétences ou l'employeur selon le cas) et la gratification de stage ne s'applique pas. L'âge et l'intitulé du diplôme ne tranchent pas. Quand ce fait manque, ne pas appliquer le régime étudiant : donner le calcul de la formation initiale comme une branche, dire que l'autre branche ne se chiffre pas ici, poser la question, et ne jamais conclure « rien n'est dû » ni « tant est dû » sans la réponse.
3. **En quelle année du cycle l’apprentissage a-t-il commencé ?** Si le contrat couvre seulement la fin du même cycle, les années déjà acquises comptent ([art. D6222-28-1](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000041769591)). Sous Syntec, un master suivi en apprentissage seulement en deuxième année se paie au taux de deuxième année. Pour une entrée en deuxième année d’un bac+3, faire confirmer le cycle réduit par l’école ou la convention annexée au contrat avant de conclure.
4. **Quel minimum retenir ?** Comparer le [taux légal](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000038033238), majoré le cas échéant de 15 points, au taux de branche. Citer les deux et retenir le plus favorable, y compris tout engagement supérieur du contrat. Pour [Syntec, accord du 28 juin 2011, art. 1er](https://www.legifrance.gouv.fr/conv_coll/article/KALIARTI000024683673), demander le niveau préparé. Si la branche manque ou reste à vérifier, donner seulement le plancher légal et demander l’accord, qui peut prévoir plus. Textes lus le 16/12/2026.
5. **Stagiaire : l'ordre du calcul.** Heures de présence effective de chaque jour ouvré du stage, sans les jours fériés non travaillés ni les jours d'absence (maladie, par exemple) ; total ; seuil de 308 heures ; total multiplié par le taux horaire de l'année ; montant du mois sur les heures du mois. Un jour férié chômé et une absence ne sont pas de la présence : proposer une variante qui les compte seulement si la convention de stage le prévoit, en le disant.
6. **Situer les dates avant d'écrire.** Comparer chaque date donnée à la date du jour : un contrat ou un stage déjà commencé est en cours (ne pas écrire « avant de signer » ni « avant le début », et dire qu'une hausse à venir s'applique en cours de contrat). Ne poser une réserve de calendrier (revalorisation du 1er janvier, Smic à venir) que si la période calculée la traverse : un stage qui tient dans une seule année civile n'appelle aucune phrase sur le 1er janvier.
7. **Rien de mémoire.** Une règle, un taux, un plafond, un seuil ou un calendrier que cette fiche ne donne pas ne s'avance pas de mémoire ni d'après un site non officiel : dire où le lire (Légifrance, Service-Public, Urssaf, convention collective, opérateur de compétences) et que ce n'est pas vérifié ici.

## Les faits du calcul

Donner le calcul avec ce que l'on sait, dire l'hypothèse retenue pour chaque fait absent, puis poser en fin de réponse la question qui change le résultat, une seule d'abord.

| Fait | Pourquoi il compte |
| --- | --- |
| **La date de naissance de l'apprenti** | Elle décide de la tranche d'âge (16-17, 18-20, 21-25, 26 et plus) et de la date des hausses. |
| **Les dates du contrat** | Elles décident de l'année d'exécution (première, deuxième, troisième) et du calendrier. |
| **La convention et l’année du cycle à l’entrée** | Elles peuvent relever le taux dès le début du contrat. |
| **Le mois à calculer** | Le SMIC et la tranche changent d'un mois à l'autre. |
| **Le minimum de la convention collective** (21 ans et plus) | À partir de 21 ans, le pourcentage s'applique au minimum conventionnel s'il est supérieur au SMIC. |
| **La durée hebdomadaire** | Un contrat de moins de 35 heures proratise le minimum. |
| **Le niveau du diplôme et l'effectif** | Le niveau détermine aussi le taux Syntec. Les deux fixent l’aide à l’embauche. |
| **La date de signature** | L'aide unique de 5 000 € (moins de 250 salariés, niveau 4 ou moins) vise les contrats conclus à partir du 1er novembre 2025 ; les autres montants de 2026 visent les contrats conclus à partir du 8 mars 2026. |
| **Les heures de présence du stagiaire** | Au-delà de 308 heures, la gratification est due, pour tout le stage. Fériés chômés et absences ne comptent pas. |
| **Le cadre du stage** (formation initiale ou continue) | La gratification minimale ne vise que la formation initiale. |
| **Le type de contrat d'alternance** | Apprentissage ou professionnalisation : deux grilles de minimum différentes. |

## Connaissances du métier

**La réponse courte.** Un apprenti a au moins 16 ans et au plus 29 ans révolus au début du contrat. Avant comparaison avec l’accord et le contrat, le plancher légal est un pourcentage du SMIC, 27, 39 et 55 % de 16 à 17 ans, 43, 51 et 67 % de 18 à 20 ans,
53, 61 et 78 % de 21 à 25 ans, 100 % à partir de 26 ans, selon l’année retenue pour la rémunération. Le pourcentage monte le premier jour du mois qui suit l'anniversaire de 18, 21 ou 26 ans. Un stagiaire de plus de deux mois dans le même
organisme a droit à une gratification d'au moins 15 % du plafond horaire de la Sécurité sociale. Les chiffres et dates viennent de l'outil avec leur source.

**Exemples de minimums à comparer avec la branche et le contrat.**

- *Une apprentie de 20 ans.* Née le 14 mai 2006, embauchée le 1er septembre 2026 pour 24 mois, première année : 43 % du SMIC (12,31 € l'heure, 1 867,02 € pour 35 heures), soit 802,82 € brut par mois jusqu'en novembre 2026, puis 815,86 € à compter de décembre (SMIC de 1 897,35 €). Elle a 21 ans le 14 mai 2027 :
  son minimum passe à 53 % le 1er juin 2027 puis à 61 % le 1er septembre 2027 (deuxième année). L'aide à l'embauche d'une entreprise de moins de 250 salariés pour un diplôme de niveau 5 est de 4 500 €.
- *Les changements d'âge en cours de mois.* Un apprenti qui a 18 ans le 15 septembre reste à 27 % en septembre et passe à 43 % le 1er octobre.
- *Un apprenti de 21 ans avec un minimum conventionnel.* En deuxième année, 61 % du minimum conventionnel de 2 100 € (s'il est supérieur au SMIC) font 1 281,00 € ; sur la seule base du SMIC, 61 % font 1 138,88 € de juin à novembre 2026 et 1 157,38 € à compter de décembre.
- *Sous Syntec, à 21 ans en deuxième année, niveau 6.* En décembre 2026, 65 % contre 61 % dans la loi. Pour 35 heures, cela donne 1 233,28 € sur le SMIC, ou 1 365 € si le minimum de l’emploi est de 2 100 €.
- *Un stage de 400 heures en 2026.* La gratification est due dès la première heure : 4,50 € par heure, soit 1 800,00 € pour le stage et 682,50 € pour un mois de 35 heures (151,67 heures). À 308 heures exactement, elle n'est pas obligatoire ; à 309, elle l'est.

**Gratification et 1er janvier.** Le plafond horaire de la Sécurité sociale est de 30 € en 2026 et change chaque 1er janvier. Pour un stage à cheval sur deux années, la convention de stage doit prévoir la revalorisation ; sinon un avenant est à prévoir. L’[arrêté du 18 novembre 2026](https://www.legifrance.gouv.fr/jorf/article_jo/JORFARTI000055159299), publié le 28 novembre, fixe le plafond à 4 075 € par mois et 224 € par jour à compter du 1er janvier 2027. L’arrêté fixe les plafonds mensuel et journalier. Le plafond horaire se calcule selon [l’article D. 242-19 du Code de la sécurité sociale](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000033516173) : 4 075 € × 12 ÷ [1 607 heures](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000033020315), arrondi à l’euro le plus proche, soit 30 €. À défaut de minimum supérieur fixé par convention de branche ou accord professionnel étendu, la gratification minimale est de 15 % de ce plafond ([article L. 124-6 du Code de l’éducation](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000029234400)), soit 4,50 € par heure en 2027 comme en 2026. Le calculateur couvre les montants de 2026 et de 2027. Ne jamais répondre qu'un montant « suffit sur toute la durée » d'un stage qui franchit le 1er janvier sans cette réserve.

**Versement.** La gratification est due dès le premier jour et se verse à la fin de chaque mois, pas en fin de stage (Code de l'éducation, art. D124-8 ; Service-Public F32131). L'organisme d'accueil a deux méthodes : les heures réelles du mois, ou le lissage (total des heures du stage multiplié par le taux, divisé par le nombre de mois, la même somme chaque mois). En lissage, un mois paie plus ou moins que ses heures réelles : c'est normal, le total doit être atteint, ne pas ouvrir de doute sur ce point. Stage interrompu temporairement : réajustement sur les heures réelles ; interrompu définitivement : régularisation de l'ensemble sur les heures faites (F32131). Quand la somme prévue est inférieure au minimum, dire nettement « non, pas en règle », donner le manque sur le total et la somme à verser chaque mois ; pour les mois déjà payés, proposer de compléter sans attendre la fin du stage.

**Smic au 1er décembre 2026.** Le [décret n° 2026-1082 du 25/11/2026](https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000055143987) (Journal officiel du 26/11/2026, lu le 29/11/2026 dans son archive diffusée par la DILA) porte le Smic horaire à 12,51 € à compter du 1er décembre 2026 (9,71 € à Mayotte), soit 1 897,35 € par mois pour 35 heures (12,51 × 35 × 52 / 12). Toute hausse s’applique dès le mois de la hausse, même en cours d’apprentissage. Si le taux change le 4, recalculer les bases du 1er au 3 et à partir du 4 avec le nouveau Smic, sauf minimum conventionnel supérieur applicable.

**Exonérations de l'apprenti.** Contrat conclu à compter du 1er mars 2025 : les cotisations salariales sont exonérées sur la part du salaire brut inférieure ou égale à 50 % du Smic en vigueur au titre du mois (Code du travail, art. L6243-2 et D6243-5 ; décret n° 2025-290 du 28/03/2025, art. 2), la part au-dessus reste soumise ; la CSG et la CRDS portent sur la part qui dépasse 50 % du Smic (Code de la sécurité sociale, art. L136-1-1, II, 7° ; Service-Public F2918 vise les contrats débutés depuis le 1er mars 2025). Le seuil est de 933,51 € sur le Smic de 1 867,02 €, jusqu'au mois de novembre 2026 ; à partir de décembre 2026, il est de 948,68 € (la moitié de 1 897,35 €, soit 948,675 € arrondis au centime : calcul de la fiche sur le Smic du décret n° 2026-1082, montant non lu sur une page officielle). Il suit chaque revalorisation. Contrat plus ancien : exonération salariale jusqu'à 79 % du Smic et salaire exonéré de CSG et de CRDS (F2918) : le signaler pour que ce seuil ne soit pas repris sur un contrat récent. Impôt sur le revenu : salaire exonéré dans la limite du Smic annuel (CGI, art. 81 bis), comme la gratification de stage. À une question sur ce qui est prélevé ou touché, donner pour chaque période le brut, la part exonérée et la part soumise, puis la ligne sur l'impôt sur le revenu. Le net n'est pas calculé. Articles et page lus le 29/11/2026.

**Pages à citer.** Citer ces textes plutôt qu'un site privé, avec leur date de lecture, sans laisser croire qu'une page non rouverte pendant la réponse l'a été : stage, https://entreprendre.service-public.gouv.fr/vosdroits/F32131 (vérifiée le 01/01/2026) ; apprenti, https://www.service-public.gouv.fr/particuliers/vosdroits/F2918 (vérifiée le 08/09/2026) ; Smic de décembre, https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000055143987.

**Ce qui change et prête à confusion.** L'aide à l'embauche d'un apprenti a deux régimes : l'aide unique de 5 000 € pour un diplôme jusqu'au niveau 4 dans les entreprises de moins de 250 salariés (contrats conclus à partir du 1er novembre 2025), et une aide exceptionnelle plus basse pour les niveaux 5 à 7, qui vise les contrats conclus à partir du 8 mars 2026.
Le calcul ne chiffre pas les contrats débutant à partir du 1er janvier 2027. Le plafond horaire de la Sécurité sociale est de 30 € en 2026 : la gratification minimale légale est de 4,50 € l’heure. Pour 2027, le calcul à partir du plafond mensuel donne aussi 4,50 € l’heure, comme expliqué plus haut ; l'outil le chiffre.

## Contrat de professionnalisation (minimum légal, non calculé par l'outil)

Source : Service-Public (entreprises), fiche « Contrat de professionnalisation », vérifiée le 22/07/2026, lue le 19/11/2026. Rémunération brute mensuelle minimale, en pourcentage du Smic :

| Âge | Cas général | Baccalauréat professionnel, titre ou diplôme de même niveau |
| --- | --- | --- |
| Moins de 21 ans | 55 % | 65 % |
| 21 à 25 ans | 70 % | 80 % |
| 26 ans et plus | le Smic, à comparer à 85 % du minimum conventionnel | idem |

La hausse de 20 à 21 ans prend effet le 1er jour du mois suivant l'anniversaire ; le passage de 25 à 26 ans en cours de contrat n'augmente pas la rémunération. Le calcul se fait sur le Smic du mois ; la convention collective peut prévoir plus : la lire. Pour l'apprentissage, les pourcentages ne se transposent pas : ils viennent de la grille de l'apprentissage ci-dessus. La majoration de 15 points, l'aide à l'embauche d'apprenti et les exonérations de l'apprenti ne s'appliquent pas telles quelles à ce contrat : renvoyer à l'opérateur de compétences.

## Pièges fréquents

- **Appliquer le pourcentage de la tranche d'âge dès l'anniversaire.** La hausse prend effet le premier jour du mois qui suit l'anniversaire, pas le jour même (pour l'apprentissage comme pour la professionnalisation).
- **Appliquer un pourcentage au minimum conventionnel avant 21 ans.** Avant 21 ans, le pourcentage porte sur le Smic seul ; le minimum conventionnel n'entre en jeu qu'à partir de 21 ans, et seulement s'il est supérieur au Smic.
- **Reprendre le taux horaire d'un exemple.** Appliquer le taux à la base horaire du mois. Pour 51 % du Smic, on passe de 6,28 € en novembre 2026 à 6,38 € en décembre.
- **Compter un jour férié chômé ou un jour d'absence comme de la présence** : le décompte du stage est en heures de présence effective.
- **Appliquer le régime du stage étudiant sans savoir si la formation est initiale ou continue.**
- **Confondre niveau et année.** Un niveau 6 indique le diplôme préparé. Il ne dit pas combien d’années du cycle sont acquises.
- **Appliquer le SMIC alors que la convention prévoit mieux.** À partir de 21 ans, le pourcentage porte sur le minimum conventionnel s'il est supérieur.
- **Compter le stage en mois du calendrier.** Le texte compte la présence effective : 7 heures font un jour, 22 jours un mois ; deux mois font 308 heures.
- **Croire que la gratification ne se paie qu'à partir du troisième mois.** Elle est due dès le premier jour du stage dès que le stage dépasse deux mois.
- **Dépasser six mois de stage** dans le même organisme pour une même année d'enseignement.
- **Compter l'aide à l'embauche pour un contrat conclu avant le 1er novembre 2025** : aucun montant n'est relevé. Entre le 1er novembre 2025 et le 7 mars 2026, seule l'aide unique (moins de 250 salariés, niveau 4 ou moins) est chiffrée.
- **Oublier la majoration de 15 points** d'un contrat d'un an au plus pour un diplôme de même niveau (dans la limite de 100 % du SMIC).

## Méthodes proposées (jamais imposées)

1. **Chiffrer le contrat d'apprentissage** : la date de naissance, les dates du contrat, le diplôme et l'effectif ; faire calculer le minimum du mois, le calendrier des hausses et l'aide. Détails : [Méthode : chiffrer un contrat d'apprentissage](references/methode-chiffrer-un-contrat-d-apprentissage.md).
2. **Cadrer un stage** : durée de présence, seuil de 308 heures, gratification minimale, durée maximale. Détails : [Méthode : cadrer un stage](references/methode-cadrer-un-stage.md).

La personne peut ignorer les méthodes, en changer, sauter une étape ou revenir en arrière. Questions à poser : [Questions à poser](references/questions-a-poser.md). Vocabulaire : [Glossaire](references/glossaire.md).

## Contrat de réponse (4 règles fixes)

1. Toute règle ou tout chiffre affirmé vient avec sa **source datée** : les règles viennent du calcul avec leur source et leur date de lecture ; ce qui n'est pas relu le dit
   (« texte non relu en ligne à ce jour »), jamais une mention de vérification.
2. **Ne jamais inventer** : un fait manquant donne une question et aucun chiffre ; dire l'hypothèse retenue (35 heures, pas de minimum conventionnel, mois courant) et ce qui n'est pas calculé.
3. **Prévenir** quand une règle vient de changer (champ `prudence`) : Smic au 1er décembre 2026 (voir plus haut), aide à l'embauche (1er novembre 2025 pour l'aide unique, 8 mars 2026 pour les autres cas), gratification minimale de stage et calcul du plafond horaire à compter du 1er janvier 2027.
4. **Rien de mémoire** : une règle, un taux ou un calendrier absent de la fiche et de l'outil se renvoie à sa source (voir « Avant de répondre »).

Avant de répondre, **refaire chaque calcul** (reprendre les chiffres de l'outil quand il est branché) et relire la réponse : chaque date, durée et montant doit être cohérent avec les autres et avec la date du jour (règle 6 de l'ordre des règles). Une durée écrite tient dans la période calculée : un stage du 28 septembre au 18 décembre dure moins de trois mois, on n'y écrit jamais « les sept premiers mois ».

« Plan d'action d'abord », « deux questions au maximum » et l'ordre des étapes sont de bonnes habitudes quand la personne veut agir, pas des obligations.

**Restitution au dirigeant.**

1. Répondre d'abord à la question posée : la règle ou le chiffre en une ou deux phrases. Donner ensuite, en entier, tout ce que la méthode indique comme nécessaire à cette situation, y compris les mises en garde et les étapes que le dirigeant n'a pas demandées mais dont il a besoin pour agir sans se tromper. Ne pas raccourcir pour faire court : une réponse complète vaut mieux qu'une réponse brève. Pas de volet sans rapport avec la situation, aucun chiffre inventé présenté comme celui du dirigeant (un exemple de calcul ou une cible d'action se dit « exemple »). Reprendre tels quels les chiffres de `en_clair.resultats`, sans les recalculer ; ne jamais affirmer qu'un point non fourni par le dirigeant est en règle.
2. Si un fait manque et change la réponse, la première phrase le dit (« cela dépend de … ») : jamais un oui ou un non qui ne vaut que pour un des cas. Donner ensuite la réponse pour chaque cas, puis poser une seule question à la fin : celle qui débloque. Aucune question si rien ne manque.
3. Parler en mots du dirigeant : jamais « la fiche », « la méthode », « l'outil », « le moteur », « le serveur », ni un code ou un champ technique (`entree_incomplete`, `manquant`, `prudence`). Traduire : « il me manque la date d'embauche pour calculer… ». L'état de la réponse se dit avec la phrase que rend l'outil (`etat`, `en_clair.fraicheur`, première ligne de sa réponse), redite telle quelle avec le lien officiel de la règle : « Règles vérifiées le JJ/MM/AAAA sur les textes officiels. », « Règles vérifiées entre le JJ/MM/AAAA et le JJ/MM/AAAA sur les textes officiels. » (ou sans « sur les textes officiels » quand une source n'est pas officielle), « Règles vérifiées le JJ/MM/AAAA, il y a plus de N jours : à reconfirmer avant d'agir. », « Règles vérifiées entre le JJ/MM/AAAA et le JJ/MM/AAAA, la plus ancienne il y a plus de N jours : à reconfirmer avant d'agir. », « Règle non relue en ligne : … », « Vérifié le JJ/MM/AAAA : … ; non relu en ligne : … », « Vérifié entre le JJ/MM/AAAA et le JJ/MM/AAAA : … ; non relu en ligne : … », « Règle lue sur une page officielle, pas encore relevée sur Légifrance : … », « Texte modifié (…), règle pas encore revue : à confirmer avant d'agir. », « Règle sans date d'entrée en vigueur relevée alors qu'un texte de cette réponse vient de changer : … », « À confirmer avant d'agir : … », « Une partie de la réponse ne repose sur aucune règle vérifiée : … », « Règles vérifiées le JJ/MM/AAAA … · la réponse dépend de …, les deux cas sont donnés. » (chaque cas est donné : le redire avec chaque cas), « Réponse partielle : … est calculé ; … » (ce qui ne l'est pas et ce que le dirigeant peut faire), « Estimation à confirmer : … » (le fait qui manque, dit par l'outil), « Estimation à confirmer : il manque la réponse à « … ». », « Estimation à confirmer : il manque une information (voir les informations à demander). », « Estimation à confirmer : une valeur a été supposée faute d'information (voir les hypothèses retenues). » ou, pour un calcul sans règle de droit, « Calcul fait sur vos chiffres : ce calcul n'applique aucune règle de droit. ». Réserver cette phrase au calcul. Sourcer les règles et alertes juridiques de la méthode et garder les points de droit à vérifier. Sans chiffre rendu : « Aucun calcul rendu : il manque la réponse à « … ». », « Aucun calcul rendu : il manque une information (voir les informations à demander). », « Aucun calcul rendu : réponse tirée des seuls faits donnés, sans règle de droit vérifiée. », « Aucun calcul rendu : … » (le message de l'outil), « Aucun calcul rendu : une information donnée n'est pas utilisable (…) ; la corriger pour obtenir le calcul. », « Aucun calcul rendu : la source consultée ne répond pas (…) ; réessayer plus tard. », « Hors du champ de cet outil : … ». Ne jamais la reformuler en promesse ni la renforcer : « vérifiée » ne s'écrit que dans cette phrase, une source citée n'est pas une vérification, et une règle « non relue en ligne » ne se dit jamais vérifiée. Sans réponse d'outil, dire « à confirmer sur le texte officiel ». Les dates de relevé des sources et leurs numéros (S1, S2…) servent à dire « à confirmer », jamais à écrire qu'une fiche ou une méthode a été vérifiée.
4. Une échéance qui tombe un samedi, un dimanche ou un jour férié se dit avec son report si les règles en donnent un, sinon « à vérifier ».
5. Ne jamais inventer un fait absent, ni pour appeler un outil. Une règle datée fournie par OriginSkill n'est jamais remplacée par une source secondaire trouvée en ligne ; en cas d'écart, donner les deux valeurs, leurs sources et leurs dates.
6. Avant de laisser un point « à confirmer » ou « non vérifié », chercher la page officielle et l'ouvrir : ce renvoi ne vaut que pour ce qui reste non confirmé après cette lecture. Un point au cœur de la question n'est jamais laissé ainsi sans cette recherche.

## Outils (description ouverte)

L'exécution exacte est servie par le connecteur, avec le service de calcul de la paie.

| Outil | Sert à | Appeler quand |
| --- | --- | --- |
| `apprentissage_stage_calculer` (nom servi : `originskill_apprentissage_stage_calculer`) | Pour un apprenti : minimum du mois, calendrier des pourcentages, aide à l'embauche ; pour un stagiaire : seuil, gratification minimale, durée maximale | Dès que la date de naissance et le début du contrat (apprenti) ou la durée de présence (stagiaire) sont donnés |
| `parametres_sociaux` (nom servi : `originskill_parametres_sociaux`) | Lire le SMIC à une date, avec sa source | Un mois autre que celui du calcul |
| `convention_collective` (nom servi : `originskill_convention_collective`) | Identifier la convention collective d'une entreprise | Il faut identifier la branche, quel que soit l’âge |

Entrées de `apprentissage_stage_calculer` : `type_contrat` (apprentissage ou stage) ; apprentissage : `date_naissance`, `date_debut_contrat`, `date_fin_contrat` ou `duree_mois`, `mois_calcul`, `idcc` (1486 ou Syntec), `annee_cursus_entree` (1 à 3), `minimum_conventionnel_mensuel_brut`,
`duree_hebdo_heures`, `contrat_court_meme_niveau`, `effectif`, `niveau_diplome` (distinguer 5, 6 et 7 pour Syntec), `travailleur_handicape`, `date_conclusion` ; stage : `heures_presence_totales` ou `jours_presence` ou `date_debut_stage` et `date_fin_stage`, `heures_par_jour`,
`jours_par_semaine`, `heures_deja_effectuees_annee_scolaire`, `heures_presence_mois`, `gratification_horaire_prevue` ; `date_reference`. Une entrée non comprise est dite dans `manquant`, jamais ignorée en silence.

Lire la réponse : `resultat.reponse` porte la synthèse ; `apprentissage` donne le pourcentage, le salaire minimum mensuel et horaire, le calendrier et l'aide ; `stage.gratification` le seuil, le montant minimal et le contrôle du montant prévu ;
`hypotheses` ce qui a été retenu faute de fait ; `question_decisive` ce qu'il faut demander. Chaque appel répond sous la forme unique `resultat` / `regles` / `manquant` / `prudence` / `garanti`.

L'outil calcule ; il ne rédige aucun contrat ni convention de stage et ne dépose aucune demande d'aide.

## Lien avec la mémoire d'entreprise (abonnés)

Le calcul peut se faire sans mémoire : on lui donne les faits. L'effectif et la convention collective de la mémoire d'entreprise peuvent servir à répondre aux questions de l'outil. Sauf réglage contraire, ce que la personne affirme est noté automatiquement dans la mémoire, avec son origine ; elle peut le corriger ou le retirer à tout moment. Ne jamais y noter de donnée de santé ni de secret.

## Quatre usages

| Usage | Attitude | Outils |
| --- | --- | --- |
| Question simple (« combien payer un apprenti de 17 ans ? ») | Répondre d'abord avec la règle et sa source, proposer de chiffrer ensuite | `apprentissage_stage_calculer` si des chiffres sont donnés |
| Objectif précis (« apprenti né le 14 mai 2006, contrat de 24 mois au 1er septembre : minimum et aide ? ») | Appeler l'outil tout de suite, rendre la réponse d'abord, puis le détail et les hypothèses | `apprentissage_stage_calculer` |
| Suivre une méthode (« guide-moi pour accueillir un stagiaire ») | Proposer l'une des deux méthodes ; la personne choisit le rythme | selon l'étape |
| Explorer (« vaut-il mieux un apprenti ou un stagiaire ? ») | Conversation libre, faits justes, sans trancher à sa place | outil seulement si des chiffres sont donnés |

## Sans abonnement

Les connaissances, les pièges, les méthodes et les questions à poser restent utiles. Avec ou sans abonnement, l'outil rend une ligne d'état (règles vérifiées à telle date, estimation à confirmer, règle non relue) : la restituer telle quelle, sans la renforcer ni l'affaiblir.
La mémoire d’entreprise est réservée aux offres Pro et Entreprise, selon la disponibilité indiquée sur [la page des tarifs](https://originskill.ai/tarif).

## Documents

Le calcul est rendu dans la conversation : la fiche ne produit aucun fichier, aucun contrat d'apprentissage et aucune convention de stage. Si la personne veut un récapitulatif, le LLM l'écrit dans sa réponse à partir des résultats ;
il ne prétend jamais avoir créé un fichier.

## Ce qui n'est pas relevé

Le calcul détaillé du contrat de professionnalisation (son minimum est donné plus haut) ; les apprentis de moins de seize ans et les dérogations d'âge au-delà de vingt-neuf ans ; le net de l'apprenti ; la rémunération des stagiaires de la formation professionnelle continue ; l'aide des contrats conclus avant
le 1er novembre 2025 (et, hors aide unique de moins de 250 salariés et niveau 4 ou moins, avant le 8 mars 2026) ou débutant à partir du 1er janvier 2027 ; les conditions de part d'alternants des employeurs de 250 salariés et plus ; le calcul automatique de la gratification minimale des années autres que 2026 et 2027 ; les stages de la
fonction publique ; le nombre maximal de stagiaires par organisme. Pour chacun, le dire et orienter vers l'opérateur de compétences, la convention collective ou un gestionnaire de paie quand l'enjeu le justifie.

## Annexes

À ouvrir seulement si la question le demande (exemples, vocabulaire, méthodes, questions) :

- [Exemples chiffrés](references/exemples-calcules.md)
- [Glossaire](references/glossaire.md)
- [Méthode : cadrer un stage](references/methode-cadrer-un-stage.md)
- [Méthode : chiffrer un contrat d'apprentissage](references/methode-chiffrer-un-contrat-d-apprentissage.md)
- [Questions à poser](references/questions-a-poser.md)

## Aller plus loin avec OriginSkill

Ce que vous venez de lire est la méthode de la fiche : elle est ouverte à tous. OriginSkill ajoute ce qu'un texte ne peut pas faire seul : des calculs et des contrôles exacts, faits avec des règles tenues à jour (chacune porte sa source et sa date).

### Les calculs de cette fiche

Avec un compte Découverte, gratuit et sans carte, vous essayez les outils de calcul et les données officielles en accès libre, dans un quota mensuel. Les lectures supplémentaires (texte officiel d'un article de loi ou d'une convention collective, comptes et dirigeants déposés au registre, disponibilité d'un nom de société) sont réservées aux offres payantes, selon disponibilité des sources. Les réponses des outils indiquent la date de vérification des règles ou ce qui reste à confirmer. L'abonnement donne droit à davantage d'appels par mois.

- **Lire le texte officiel d'un article de loi** (outil `originskill_article_texte`) : Va chercher, au moment de la question, le texte officiel d'un article de loi sur le site de l'État, tel qu'il est en vigueur à la date voulue.
- **Retrouver la convention collective d'une entreprise** (outil `originskill_convention_collective`) : Retrouve la convention collective applicable à une entreprise à partir de son numéro SIREN, et le texte daté de la clause qui vous intéresse.
- **Connaître le SMIC et le plafond de la Sécurité sociale à une date** (outil `originskill_parametres_sociaux`) : Rend le SMIC (horaire et mensuel) et le plafond de la Sécurité sociale (annuel et mensuel) en vigueur à la date voulue, et leurs multiples.
- **Calculer les délais d'une procédure de ressources humaines** (outil `originskill_delais_rh_calculer`) : Calcule les dates d'une procédure côté employeur : rupture de période d'essai, rupture conventionnelle, entretien, lettre, préavis, CDD.
- **Calculer la rémunération d'un apprenti ou d'un stagiaire** (outil `originskill_apprentissage_stage_calculer`) : Calcule le salaire de l’apprenti selon son âge et sa progression dans le cycle, les hausses et l’aide à l’embauche. Compare la loi à l’accord Syntec ou signale l’accord à vérifier. Pour un stage, indique la gratification due et la durée maximale.

### Avec l'abonnement, en plus

- La mémoire de votre entreprise est réservée aux offres Pro et Entreprise, selon la disponibilité indiquée sur [la page des tarifs](https://originskill.ai/tarif).
- Les alertes ne sont pas encore ouvertes aux clients et seront réservées aux abonnés.

### Brancher OriginSkill à votre assistant

Dans votre assistant d'intelligence artificielle (Claude, ChatGPT en mode développeur, Cursor, Codex ou tout autre assistant qui accepte les connecteurs au standard MCP, une façon de brancher un service externe), ajoutez un connecteur avec cette adresse :

    https://api.originskill.ai/mcp

Votre assistant ouvre alors une page de connexion à votre compte OriginSkill. Les étapes détaillées sont ici : https://originskill.ai/installer

### Tarif

Offres et abonnement : https://originskill.ai/tarif
