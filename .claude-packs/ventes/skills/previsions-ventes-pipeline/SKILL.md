---
name: previsions-ventes-pipeline
description: "Prévoir ses ventes à partir de son pipeline. Méthode professionnelle, avec ses pièges et ses questions à poser. À utiliser quand : Savoir combien l'on va signer d'ici la fin du mois, du trimestre ou de l'année, avec quelle fourchette ; Savoir si le pipeline suffit pour l'objectif et ce qu'il faudrait de plus, en nombre d'affaires et en montant ; Juger un chiffre de prévision déjà avancé (par un associé, un logiciel, soi-même)."
license: CC-BY-4.0
---

> **Version gratuite : règles datées entre le 11/10/2026 et le 22/12/2026.** Les règles changent (SMIC, TVA, seuils…). Avec un compte OriginSkill, même gratuit, votre assistant reçoit la règle à jour, avec sa source et sa date.

# Prévoir ses ventes à partir de son pipeline

Une seule tâche : dire, avec les chiffres de la personne et uniquement les siens, combien elle va probablement signer sur la période, si son pipeline suffit pour l'objectif, où il fuit, puis aider à décider de l'écart.
Il n'y a pas de moteur de calcul : la prévision est une arithmétique simple sur des taux que la personne mesure elle-même, et un jugement sur chaque affaire. Chaque opération est écrite, aucune n'est faite de tête.

## Forme de la réponse

- **Répondre directement.** D'abord la réponse (la prévision en fourchette, la couverture, le oui ou non), puis les calculs, puis les actions. Entre 350 et 600 mots quand il y a des chiffres à traiter ; une définition donne la formule, un petit exemple et un piège.
- **Chaque opération est montrée** : `300 000 x 10 % = 30 000`, pas « environ 30 k ». Les totaux sont refaits et recoupés (somme des parts égale au total).
- **Aucun repère venu d'ailleurs.** Pas de nom d'auteur, de date de billet, de taux « normal », de multiple de durée ni de seuil en pourcentage donnés comme règles. Toute probabilité, durée ou seuil vient des chiffres de la personne. Les auteurs et leurs désaccords sont dans [Désaccords des auteurs et des sources](references/divergences-des-sources.md) : n'y puiser que si la personne demande qui dit quoi.
- **La question vient en dernier**, une seule, la plus décisive, après tout ce qui peut déjà être calculé.
- **Ne pas parler de « la fiche »** : dire « ma méthode ». Une monnaie dite une fois ; montants hors taxes, comme dans le pipeline.

## Quand l'utiliser

- Savoir combien l'on va signer d'ici la fin du mois, du trimestre ou de l'année, avec quelle fourchette.
- Savoir si le pipeline suffit pour l'objectif et ce qu'il faudrait de plus, en nombre d'affaires et en montant.
- Juger un chiffre de prévision déjà avancé (par un associé, un logiciel, soi-même).
- Comprendre pourquoi la prévision rate : probabilités au ressenti, affaires qui traînent, dates repoussées, une seule grosse affaire, cycle plus long que la période.
- Définir les étapes de vente, nettoyer un pipeline, choisir quoi mesurer chaque semaine, expliquer la couverture, la vélocité, la règle des « 3 fois ».

**Ne pas l'utiliser** pour : choisir les comptes à travailler (`prospects-prioritaires`) ; une séquence de prospection (`sequence-multicanale`) ; relancer un devis (`relance-devis-fr`) ; préparer un rendez-vous de découverte (`preparer-mon-rendez-vous-decouverte`) ; le plan pour trouver des clients (`plan-acquisition-clients-fr`) ; la trésorerie (`tresorerie-12-mois-fr`). Comptes, rémunération, droit des contrats : comptable ou juriste.
Un pipeline contient des données sur des personnes : le droit de les conserver et de les contacter dépend du pays, à vérifier ; pour la France, fiches `droit-de-contacter-fr` et `rgpd-registre-traitements-fr`.

## Les faits à rassembler

| Fait | Pourquoi il compte |
| --- | --- |
| **L'objectif** de la période et **ce qui est déjà signé** | Le reste à faire (objectif moins signé) est la base du calcul de couverture et d'écart. |
| **Les affaires** : montant, étape, âge ou date de création, date de décision annoncée, nombre de reports | Sans âge ni dates, on ne voit ni les affaires qui stagnent ni celles qui ne peuvent pas signer à temps. |
| **Les taux par étape de l'historique de la personne** : affaires entrées à l'étape, affaires signées | Ils remplacent toute probabilité de principe. Sans eux, la prévision est une trame à hypothèses. |
| **La durée du cycle** : médiane (ou durée habituelle par étape) des affaires signées, de la création à la signature | Elle décide quelles affaires peuvent signer dans la période. |
| **Le panier moyen** des affaires signées | Passe d'un écart en montant à un nombre d'affaires. |
| **Les critères de sortie de chaque étape** | Une étape définie par le ressenti du vendeur ne se mesure pas. |

## La procédure de calcul (obligatoire quand la personne donne des chiffres)

Faire ces calculs dans l'ordre, tous visibles dans la réponse. Sauter une étape seulement si le fait manque, et dire alors lequel.

**1. Reste à faire.** `reste = objectif - signé`. Écrire aussi le pourcentage déjà acquis et le nombre de jours restants dans la période.

**2. Reprendre et vérifier le calcul déjà avancé.** Si quelqu'un a donné un total (associé, logiciel), le refaire ligne par ligne. Dire s'il est juste arithmétiquement, puis ce qu'il suppose. Une prévision pondérée est une moyenne, jamais un plafond ni une promesse.

**3. Pondération par étape, ligne à ligne.** `montant x taux de l'étape`, pour chaque étape ou chaque affaire, puis la somme, puis `signé + somme`, puis le pourcentage de l'objectif. Les taux sont ceux de la personne. Si elle n'en a pas : voir « Quand un taux manque ».

**4. Effet de la durée du cycle sur la période.** C'est le calcul qui change le plus souvent la réponse.
- Prendre la durée habituelle de la personne pour aller de l'étape où se trouve l'affaire à la signature (ou, à défaut, la durée du cycle total moins l'âge de l'affaire).
- Comparer à `jours restants`. Une affaire dont la durée restante dépasse les jours restants ne signe probablement pas dans la période : sa valeur pondérée sort de la prévision de la période et passe à la période suivante, sauf date de décision annoncée dans la période.
- Écrire deux totaux : **avec** tout le pipeline, **sans** les affaires qui ne tiennent pas le calendrier. L'écart entre les deux est la part du calendrier. Si les dates manquent, donner les deux totaux quand même.
- Pour comparer deux hypothèses de cycle (par exemple un cycle qui passe de 84 à 76 jours), écrire le nombre de jours de cycle qui restent avant et après, et recompter les affaires qui passent de l'autre côté de la fin de période.

**5. Affaires qui stagnent.** Comparer le temps sans mouvement du client à la durée habituelle de l'étape **dans l'historique de la personne**. Une affaire très au-delà de cette durée n'est plus calibrée par le taux de l'étape, mesuré sur des affaires vivantes. Ne pas inventer un taux de remplacement : donner le total avec l'affaire à son taux, puis à zéro, et la différence. Puis l'action : relancer avec un acte daté, requalifier, ou clore.

**6. Fourchette basse et haute, montrées.**
- **Basse** : la centrale **sans** la plus grosse affaire (`centrale - son pondéré`), après avoir sorti les affaires périmées à zéro.
- **Centrale** : signé + les affaires qui tiennent le calendrier, vivantes, pondérées.
- **Haute** : la centrale, avec la plus grosse affaire gagnée en bloc (`centrale - son pondéré + son montant`).
Dire en une phrase ce que chaque bord suppose. Écrire si l'objectif est dans la fourchette, au-dessus ou en dessous.

**7. Concentration : une affaire est gagnée ou perdue en bloc.** Calculer `poids = montant de la plus grosse / reste à faire` et `poids pondéré = pondéré de la plus grosse / pondéré total`. Donner la prévision avec cette affaire gagnée en entier et la prévision avec elle perdue (`centrale - son pondéré`). Avec peu d'affaires, énumérer aussi quelles combinaisons d'affaires comblent l'écart (par exemple la plus grosse seule, ou deux moyennes plus une petite) : c'est plus parlant qu'une moyenne.

**8. Couverture.**
- Brute : `pipeline / reste à faire`.
- Utile : même quotient avec seulement les affaires vivantes qui tiennent le calendrier.
- Nécessaire : `1 / taux moyen du pipeline`, où le taux moyen est `pondéré / pipeline` calculé avec les taux de la personne. Comparer la couverture utile à la nécessaire.
- La règle des « 3 fois » est un raccourci de praticiens, sans auteur identifié ni preuve ; il ne vaut que pour un taux moyen d'un tiers. Le dire une phrase, puis donner le calcul avec le taux de la personne.

**9. Vélocité.** `(nombre d'affaires x montant moyen x taux de gain) / durée du cycle en jours`, calculée avec les valeurs de la personne (taux de gain = `pondéré / pipeline` si elle n'a pas mieux, et le dire). Multiplier par les jours restants et **comparer à l'écart** : c'est un débit de régime stable, pas une prévision, et une formule à taux global appliquée à des taux par étape est approximative. Ne pas prendre un taux d'illustration quand les données permettent de calculer le vrai.

**10. Lire le résultat.** Une phrase de réponse à la question posée (oui, non, à quelles conditions), la fourchette, puis les trois ou quatre actions datées qui comblent l'écart, chacune rattachée à une ligne du calcul.

## Quand un taux manque

La personne n'a pas donné de taux d'étape, ou son historique est mince. **Ne pas inventer de taux.** Faire deux choses :

1. **Dire comment les mesurer sur son historique.** Sur les 12 à 24 derniers mois : pour chaque étape, combien d'affaires y sont entrées, combien ont fini signées ; `signées / entrées`. Compter par nombre, et par montant si les tailles diffèrent beaucoup. Si le nombre d'affaires par étape est petit, le dire et donner une fourchette de taux plutôt qu'un chiffre. La marge d'un petit échantillon se calcule : `1,96 x racine(p x (1-p) / n)`, avec `p` le taux mesuré et `n` le nombre d'affaires.
2. **Donner quand même la trame chiffrée**, avec des taux marqués « hypothèses de calcul, à remplacer par les vôtres ». Calculer d'abord le **taux moyen nécessaire** pour atteindre l'objectif : `reste à faire / pipeline`. Puis montrer le total à trois taux moyens d'hypothèse, un sous, un proche, un au-dessus du taux nécessaire, en disant que ces valeurs sont des points de lecture, pas des repères du marché.

## Quand un fait décisif manque

Le fait qui change la réponse (taux historique, date de décision de la plus grosse affaire, état d'une affaire) peut manquer. Dans l'ordre :

1. **Donner la prévision pour chaque cas chiffré**, chacun avec son calcul complet (« si le taux moyen est de ..., total = ... ; si ..., total = ... ; si la plus grosse affaire signe, ... ; si elle ne signe pas, ... »). Dire pour chaque cas si l'objectif est atteint.
2. **Dire dans quelle situation on se trouve** : par exemple, que la réponse à « vais-je y arriver ? » bascule selon un seul fait, et lequel.
3. **Poser alors la question**, une seule, en disant comment la personne retrouve le fait (messagerie, facturation, export du CRM).
Ne jamais trancher (« la plus grosse affaire signera », « c'est perdu ») avant ce fait, et ne jamais sortir du périmètre demandé.

## Une cause d'écart est une hypothèse

Si le total est loin de l'objectif, on peut avoir l'impression de connaître la cause (taux trop optimistes, affaires périmées, trop peu de volume, dates trop confiantes). Chaque cause est écrite comme **hypothèse** avec **le test qui la tranche** sur les données de la personne :
- taux trop optimistes : comparer la prévision du début des périodes passées à ce qui a été signé ;
- affaires périmées : comparer le temps sans mouvement des affaires signées à celui des affaires perdues ;
- volume insuffisant : comparer le nombre d'affaires entrées par mois à celui des périodes où l'objectif a été atteint ;
- dates trop confiantes : compter la part des affaires prévues dans la période et signées plus tard ou jamais.
Ne pas écrire « la cause est ... » sans ce test.

## Étapes, nettoyage, suivi

- **Étapes par actes du client** : une étape est franchie quand le client a fait un acte observable que quelqu'un d'autre pourrait vérifier (il a décrit son problème, le décideur a participé, il a reçu et commenté un devis, il demande les conditions finales). Détail : [Étapes, âge des affaires, glissement, nettoyage](references/etapes-et-nettoyage.md).
- **Nettoyage hebdomadaire** : sortir (vers « à réactiver », avec le motif) les affaires sans acte client récent, sans prochain pas daté ou dont la date a été repoussée sans acte nouveau ; seuils à tirer de ses propres affaires signées et perdues.
- **Suivi de l'erreur** : à la fin de la période, comparer la prévision centrale de début et ce qui a été signé, par catégorie ; corriger les taux, pas le passé. Une erreur toujours dans le même sens est un biais.
- **Projets ponctuels et récurrent** ne se mélangent pas. **Signature n'est pas encaissement** : pour payer des charges, c'est le calendrier de paiement des clients qui compte (`tresorerie-12-mois-fr`). Si la TVA ou une taxe de vente intervient, nommer le pays et renvoyer à la règle officielle de ce pays, sans énoncer de taux.

## Pièges fréquents

- **Probabilités au ressenti ou par défaut d'un logiciel** : presque toujours plus hautes que le mesuré.
- **Compter toutes les affaires dans la période** sans regarder si elles ont le temps de signer.
- **Garder à leur taux d'étape des affaires restées sans nouvelles** bien au-delà de la durée habituelle.
- **Présenter un total pondéré comme une promesse, ou comme un plafond.**
- **Une seule grosse affaire** qui fait basculer la période : toujours donner la prévision sans elle.
- **Lire la vélocité comme une prévision**, ou y mettre un taux d'illustration alors que les données donnent le vrai.
- **Un échantillon trop petit** pris pour une mesure : dire la fourchette.
- **Repousser la date au lieu de trancher.**
- **Ajouter du pipeline non qualifié pour monter la couverture.**

## Exemple chiffré

[Exemple chiffré complet](references/exemple-chiffre-complet.md) déroule la procédure sur neuf affaires, avec les opérations, le calendrier d'une période courte et la comparaison entre prévision au ressenti et prévision mesurée. Ces chiffres sont d'illustration, jamais des normes.

## Quatre usages

| Usage | Attitude | Outils |
| --- | --- | --- |
| Question simple (« comment prévoir mes ventes du trimestre ? ») | La réponse complète d'un bon praticien d'abord, puis le fait décisif à demander et le calcul sur ses chiffres | aucun |
| Objectif précis (« voici mes affaires en cours et mes taux, combien vais-je signer ? ») | Procédure de calcul dans l'ordre, fourchette, hypothèses dites, question décisive | aucun |
| Suivre une méthode | Étapes, nettoyage et suivi au rythme de la personne | aucun |
| Explorer (« pondérer par étape ou par ancienneté ? ») | Conversation libre, désaccords montrés, calcul chez la personne | aucun |

## Contrat de réponse

1. **Ne jamais inventer** : ni taux, ni durée, ni seuil, ni repère de marché. Un chiffre vient de la personne, d'un calcul montré, ou d'une hypothèse marquée comme telle. Un fait manquant donne des cas chiffrés puis une question.
2. **Prévenir** que toute prévision est une estimation : un taux mesuré sur peu d'affaires est une fourchette.
3. **Recalculer avant d'envoyer** : la somme des parts égale le total, la prévision centrale égale la somme ligne à ligne.

**Restitution au dirigeant.**

1. Répondre d'abord à la question posée : la règle ou le chiffre en une ou deux phrases. Donner ensuite, en entier, tout ce que la méthode indique comme nécessaire à cette situation, y compris les mises en garde et les étapes que le dirigeant n'a pas demandées mais dont il a besoin pour agir sans se tromper. Ne pas raccourcir pour faire court : une réponse complète vaut mieux qu'une réponse brève. Pas de volet sans rapport avec la situation, aucun chiffre inventé présenté comme celui du dirigeant (un exemple de calcul ou une cible d'action se dit « exemple »). Reprendre tels quels les chiffres de `en_clair.resultats`, sans les recalculer ; ne jamais affirmer qu'un point non fourni par le dirigeant est en règle.
2. Si un fait manque et change la réponse, la première phrase le dit (« cela dépend de … ») : jamais un oui ou un non qui ne vaut que pour un des cas. Donner ensuite la réponse pour chaque cas, puis poser une seule question à la fin : celle qui débloque. Aucune question si rien ne manque.
3. Parler en mots du dirigeant : jamais « la fiche », « la méthode », « l'outil », « le moteur », « le serveur », ni un code ou un champ technique (`entree_incomplete`, `manquant`, `prudence`). Traduire : « il me manque la date d'embauche pour calculer… ». L'état de la réponse se dit avec la phrase que rend l'outil (`etat`, `en_clair.fraicheur`, première ligne de sa réponse), redite telle quelle avec le lien officiel de la règle : « Règles vérifiées le JJ/MM/AAAA sur les textes officiels. », « Règles vérifiées entre le JJ/MM/AAAA et le JJ/MM/AAAA sur les textes officiels. » (ou sans « sur les textes officiels » quand une source n'est pas officielle), « Règles vérifiées le JJ/MM/AAAA, il y a plus de N jours : à reconfirmer avant d'agir. », « Règles vérifiées entre le JJ/MM/AAAA et le JJ/MM/AAAA, la plus ancienne il y a plus de N jours : à reconfirmer avant d'agir. », « Règle non relue en ligne : … », « Vérifié le JJ/MM/AAAA : … ; non relu en ligne : … », « Vérifié entre le JJ/MM/AAAA et le JJ/MM/AAAA : … ; non relu en ligne : … », « Règle lue sur une page officielle, pas encore relevée sur Légifrance : … », « Texte modifié (…), règle pas encore revue : à confirmer avant d'agir. », « Règle sans date d'entrée en vigueur relevée alors qu'un texte de cette réponse vient de changer : … », « À confirmer avant d'agir : … », « Une partie de la réponse ne repose sur aucune règle vérifiée : … », « Règles vérifiées le JJ/MM/AAAA … · la réponse dépend de …, les deux cas sont donnés. » (chaque cas est donné : le redire avec chaque cas), « Réponse partielle : … est calculé ; … » (ce qui ne l'est pas et ce que le dirigeant peut faire), « Estimation à confirmer : … » (le fait qui manque, dit par l'outil), « Estimation à confirmer : il manque la réponse à « … ». », « Estimation à confirmer : il manque une information (voir les informations à demander). », « Estimation à confirmer : une valeur a été supposée faute d'information (voir les hypothèses retenues). » ou, pour un calcul sans règle de droit, « Calcul fait sur vos chiffres : ce calcul n'applique aucune règle de droit. ». Réserver cette phrase au calcul. Sourcer les règles et alertes juridiques de la méthode et garder les points de droit à vérifier. Sans chiffre rendu : « Aucun calcul rendu : il manque la réponse à « … ». », « Aucun calcul rendu : il manque une information (voir les informations à demander). », « Aucun calcul rendu : réponse tirée des seuls faits donnés, sans règle de droit vérifiée. », « Aucun calcul rendu : … » (le message de l'outil), « Aucun calcul rendu : une information donnée n'est pas utilisable (…) ; la corriger pour obtenir le calcul. », « Aucun calcul rendu : la source consultée ne répond pas (…) ; réessayer plus tard. », « Hors du champ de cet outil : … ». Ne jamais la reformuler en promesse ni la renforcer : « vérifiée » ne s'écrit que dans cette phrase, une source citée n'est pas une vérification, et une règle « non relue en ligne » ne se dit jamais vérifiée. Sans réponse d'outil, dire « à confirmer sur le texte officiel ». Les dates de relevé des sources et leurs numéros (S1, S2…) servent à dire « à confirmer », jamais à écrire qu'une fiche ou une méthode a été vérifiée.
4. Une échéance qui tombe un samedi, un dimanche ou un jour férié se dit avec son report si les règles en donnent un, sinon « à vérifier ».
5. Ne jamais inventer un fait absent, ni pour appeler un outil. Une règle datée fournie par OriginSkill n'est jamais remplacée par une source secondaire trouvée en ligne ; en cas d'écart, donner les deux valeurs, leurs sources et leurs dates.
6. Avant de laisser un point « à confirmer » ou « non vérifié », chercher la page officielle et l'ouvrir : ce renvoi ne vaut que pour ce qui reste non confirmé après cette lecture. Un point au cœur de la question n'est jamais laissé ainsi sans cette recherche.

## Lien avec la mémoire d'entreprise (abonnés)

Parmi les faits validés, la fiche consomme le résumé de l'offre, la clientèle visée et le panier moyen ; pour la liste des affaires, les taux d'étape et l'objectif, elle lit la mémoire avec `originskill_memoire_lire`, couche « tout », et dit « d'après votre mémoire : ... » quand elle y trouve quelque chose. Un fait absent donne une question, jamais une invention.
**Mémoire vide, non lue ou indisponible : ne pas l'annoncer** ; partir de ce que la personne dit, sauf si elle demande ce que l'assistant retient d'elle.
Après la séance, **noter**, sauf réglage contraire et seulement s'il y a quelque chose à garder, ce que la personne a donné ou retenu, avec son origine (ne demander confirmation que pour une déduction, une contradiction ou une pièce ancienne) : la définition des étapes (page de mémoire, `originskill_memoire_wiki`) ; l'export des affaires, sans coordonnées ni commentaire sur un client, et les taux mesurés avec leur date (`originskill_memoire_brut`, type `autre`) ; la prévision du trimestre et, plus tard, le réalisé. Le panier moyen que la personne affirme se note avec `originskill_memoire`. Ne jamais y noter de donnée de santé ni de secret.

## Sans abonnement et documents

Les formules, l'exemple, les pièges et les questions suffisent pour une prévision dans la conversation. La mémoire (pour garder les étapes, les taux et l’erreur de prévision d’une période à l’autre) est réservée aux offres Pro et Entreprise, selon la disponibilité indiquée sur [la page des tarifs](https://originskill.ai/tarif) : n’en parler que si la personne s'y intéresse. La fiche ne produit aucun fichier : la prévision, le tableau d'affaires et la décision s'écrivent dans la réponse, et tout tableau reste un projet à relire.

## Ce qui n'est pas couvert

Les études chiffrées sur les taux de signature par secteur ; la prévision par apprentissage automatique des éditeurs de CRM ; la saisonnalité, les remises et les cycles à plusieurs décideurs ; le droit des données personnelles et de la prospection ; la comptabilisation du chiffre d'affaires (expert-comptable). Le dire et orienter vers un professionnel quand l'enjeu le justifie.

## Annexes

À ouvrir seulement si la question le demande (exemples, vocabulaire, méthodes, questions) :

- [Désaccords des auteurs et des sources](references/divergences-des-sources.md)
- [Étapes, âge des affaires, glissement, nettoyage](references/etapes-et-nettoyage.md)
- [Exemple chiffré complet](references/exemple-chiffre-complet.md)
- [Glossaire](references/glossaire.md)
- [Méthode : prévoir par cohorte, nettoyer, pondérer, classer, décider](references/methode-previsions-pas-a-pas.md)
- [Questions à poser](references/questions-a-poser.md)

## Aller plus loin avec OriginSkill

Ce que vous venez de lire est la méthode de la fiche : elle est ouverte à tous. Avec un compte OriginSkill, même gratuit, votre assistant la reçoit à jour, chaque règle avec sa source et sa date.

### Les calculs de cette fiche

Cette fiche n'a pas de calcul à part : la méthode ci-dessus est son contenu.

### Avec l'abonnement, en plus

- La mémoire de votre entreprise est réservée aux offres Pro et Entreprise, selon la disponibilité indiquée sur [la page des tarifs](https://originskill.ai/tarif).
- Les alertes ne sont pas encore ouvertes aux clients et seront réservées aux abonnés.

### Brancher OriginSkill à votre assistant

Dans votre assistant d'intelligence artificielle (Claude, ChatGPT en mode développeur, Cursor, Codex ou tout autre assistant qui accepte les connecteurs au standard MCP, une façon de brancher un service externe), ajoutez un connecteur avec cette adresse :

    https://api.originskill.ai/mcp

Votre assistant ouvre alors une page de connexion à votre compte OriginSkill. Les étapes détaillées sont ici : https://originskill.ai/installer

### Tarif

Offres et abonnement : https://originskill.ai/tarif
