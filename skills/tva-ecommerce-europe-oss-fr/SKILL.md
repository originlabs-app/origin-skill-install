---
name: tva-ecommerce-europe-oss-fr
description: "Facturer la TVA de mes ventes en Europe et déclarer au guichet unique. Méthode professionnelle française, avec ses pièges et ses questions à poser. À utiliser quand : Vous vendez à des particuliers en Allemagne, en Italie, en Espagne ou ailleurs dans l'Union, et vous ne savez pas quelle TVA mettre sur la facture ; Vos ventes à l'étranger approchent ou dépassent 10 000 € hors taxes sur l'année : à partir de quelle vente la TVA du pays du client s'applique-t-elle ? ; Vous voulez savoir si vous devez vous inscrire au guichet unique de TVA (appelé aussi OSS, pour « One Stop Shop » : un portail où l'on déclare et paie en France la TVA due dans tous les pays)."
license: CC-BY-4.0
---

> **Version gratuite : règles datées entre le 29/11/2026 et le 23/12/2026.** Les règles changent (SMIC, TVA, seuils…). Avec un compte OriginSkill, même gratuit, votre assistant reçoit la règle à jour, avec sa source et sa date.

# Facturer la TVA de mes ventes en Europe et déclarer au guichet unique

Une seule tâche : dire à un dirigeant qui vend en ligne à des particuliers d'autres pays de l'Union européenne quelle TVA il doit facturer, à partir de quelle vente, combien il doit
à chaque pays et quand le déclarer. Le calcul est exact ; savoir si un produit précis a droit à un taux réduit dans un pays reste à lire dans la liste officielle de ce pays.
Fiche relue le 02/10/2026 ; chaque règle propre à la fiche est « relevée le 02/10/2026, texte officiel pas encore relu ; à reconfirmer avant d'agir » ; les taux par pays sont relus le 22/12/2026.

## Quand l'utiliser

- Vous vendez à des particuliers en Allemagne, en Italie, en Espagne ou ailleurs dans l'Union, et vous ne savez pas quelle TVA mettre sur la facture.
- Vos ventes à l'étranger approchent ou dépassent 10 000 € hors taxes sur l'année : à partir de quelle vente la TVA du pays du client s'applique-t-elle ?
- Vous voulez savoir si vous devez vous inscrire au guichet unique de TVA (appelé aussi OSS, pour « One Stop Shop » : un portail où l'on déclare et paie en France la TVA due dans tous les pays).
- Vous devez déclarer chaque trimestre et vous cherchez le montant par pays et la date limite, y compris pour un trimestre sans vente.
- Vous êtes en franchise en base de TVA (micro-entreprise) et vous vous demandez si vos ventes à l'étranger changent quelque chose.

Quand **ne pas** l'utiliser : un client qui est une entreprise avec un numéro de TVA (fiche `tva-intracom-client-fr`, qui contrôle le numéro de TVA auprès de VIES, le service de la Commission européenne) ;
la déclaration de TVA française du mois (fiche `tva-ca3-fr`) ; savoir si l'on doit facturer la TVA en France (fiche `tva-franchise-ou-reel-fr`) ; des ventes à des clients hors de l'Union (exportation) ;
des biens expédiés depuis un stock situé dans un autre pays ; des importations de petits colis venant de pays tiers.

## Les faits du calcul

Donner le calcul avec ce que l'on sait, dire l'hypothèse retenue pour chaque fait absent, puis poser en fin de réponse la question qui change le résultat, une seule d'abord.

| Fait | Pourquoi il compte |
| --- | --- |
| **Les ventes** : date, pays du client, montant hors taxes de chacune | Elles donnent le cumul, la vente qui franchit le seuil, la TVA par pays. Sans la date, le seuil ne se place pas. |
| **Le total de l'année précédente** (ventes à distance aux particuliers de l'Union, hors France, hors taxes) | Au-dessus de 10 000 €, toutes les ventes de cette année sont taxées dans le pays du client dès la première. |
| **Le type de client** : particulier ou entreprise avec numéro de TVA | Seules les ventes aux particuliers comptent dans le seuil. |
| **Biens ou service électronique** | Les services numériques, de télécoms et de radiodiffusion suivent le même seuil ; les autres services restent en général taxés en France. |
| **Le taux** : normal ou réduit, ou le taux exact | Le taux réduit dépend du produit et du pays. |
| **L'inscription au guichet unique** (date) | Une fois inscrit, toutes vos ventes à l'étranger sont taxées dans le pays du client. |
| **Plusieurs établissements dans l'Union, stock à l'étranger** | Le seuil ne s'applique plus, ou le cas sort du champ de la fiche : expert-comptable. |

## Connaissances du métier

**La réponse courte.** Un vendeur établi en France peut facturer la TVA française à ses clients particuliers des autres pays de l'Union tant que le total de ses ventes à distance
reste à 10 000 € hors taxes ou moins sur l'année, et n'a pas dépassé 10 000 € l'année précédente. Le seuil est unique : tous les pays additionnés, pas pays par pays. Dès qu'il est dépassé,
la vente qui le dépasse et toutes les suivantes sont taxées dans le pays du client, au taux de ce pays (Code général des impôts, article 259 D, relu le 18/11/2026 ; impots.gouv.fr, Guichet unique TVA :
« Suis-je concerné ? », lu le 29/11/2026).

**Ce que le calcul apporte que le texte seul ne donne pas.**

- *Le franchissement se place à une vente précise.* Exemple fictif d'une boutique de bougies : Allemagne 4 000 € le 15 février, Italie 3 500 € le 10 avril, Espagne 2 800 € le 22 mai, Belgique 1 200 € le 18 juin, avec 6 000 € de
  ventes l'année précédente. Le cumul atteint 10 300 € avec la vente espagnole du 22 mai : elle franchit le seuil de 300 €, et elle est déjà taxée en Espagne, comme la vente belge. TVA due : Espagne 588 €
  (2 800 € à 21 %), Belgique 252 € (1 200 € à 21 %), soit 840 €, à déclarer au deuxième trimestre avant le 31 juillet. Les ventes allemande et italienne restent à la TVA française.
- *Exactement 10 000 € ne dépasse pas le seuil.* Il faut dépasser 10 000 € : à 10 000 € pile, la TVA reste française.
- *Les clients en France ne comptent pas.* Une vente à un client français ne compte ni dans le seuil ni dans le guichet unique.
- *Une année précédente au-dessus du seuil change tout.* Avec 12 000 € de ventes l'an dernier, une vente de 800 € à un client allemand en janvier est taxée en Allemagne : 152 € (19 %), à déclarer avant le 30 avril.
- *La TVA se calcule par pays et par taux, pas vente par vente.* La TVA de chaque groupe (pays, taux, trimestre) est arrondie au centime sur la somme des bases, comme sur la déclaration.
- *Une inscription au guichet unique rend tout taxable dans le pays du client*, même sous 10 000 €, et une déclaration est à déposer chaque trimestre, même sans vente (déclaration néant).

**La déclaration du guichet unique.** Elle est trimestrielle : à déposer et à payer, en euros, au plus tard le dernier jour du mois qui suit la fin du trimestre : 30 avril, 31 juillet, 31 octobre, 31 janvier de l'année suivante.
Le montant se donne pays par pays et taux par taux. Un résultat de recherche donnait le 30 juillet pour le deuxième trimestre : la fiche officielle du guichet unique (impots.gouv.fr, avril 2022, lue le 29/11/2026) donne le 31 juillet ;
elle donne ces quatre dates et ne prévoit aucun report quand elles tombent un samedi, un dimanche ou un jour férié (le 31 octobre 2026 est un samedi, le 31 janvier 2027 un dimanche) : déposer et payer au plus tard la veille ouvrée ; l'outil rend la date avec le jour de la semaine et cette veille.

**Ce qui est relevé et ce qui ne l'est pas.** La fiche le dit dans [Points sur lesquels les sources ne concordent pas, ou ne sont pas relues](references/divergences-des-sources.md) : le délai d'inscription au guichet unique, le plafond de franchise de chaque pays.

**Taux par pays.** La table de l'outil suit le [tableau de la Commission européenne](https://europa.eu/youreurope/business/taxation/vat/vat-rules-rates/index_fr.htm), vérifié le 13/07/2026, et sa base TEDB, lus le 22/12/2026.
- *Le taux est celui du jour de la vente*, depuis le 01/01/2025. Ont changé : l'Estonie (22 puis 24 % au 01/07/2025), la Roumanie (19 puis 21 %, et 5 et 9 % remplacés par 11 %, au 01/08/2025), la Lituanie (9 puis 12 %) et la Finlande (14 puis 13,5 %) au 01/01/2026,
  l'Autriche (4,9 % en plus pour certaines denrées au 01/07/2026). Exemple : 1 000 € au taux lituanien passé de 9 à 12 % donnent 90 € de TVA pour une vente de mars 2025, 120 € en mars 2026. Avant 2025, l'outil calcule au premier taux connu et demande de le vérifier.
- *Certains taux sont réservés à un usage ou à un lieu*, et l'outil le dit. Grèce : 17 % seulement dans certaines îles de la mer Égée (24 % ailleurs), 4 % seulement pour des travaux d'accessibilité aux personnes handicapées ; une vente ordinaire à taux réduit y est à 6 ou 13 %. Estonie : 13 % pour l'hébergement.

**La franchise en base.** Au-delà du seuil, la franchise française ne dispense pas de la TVA du pays du client pour ces ventes à distance ; le reste de l'activité peut rester en franchise.
Depuis le 1er janvier 2025, une **franchise européenne** peut en dispenser, pays par pays ([BOFiP, BOI-TVA-DECLA-40-15](https://bofip.impots.gouv.fr/bofip/14624-PGP.html/identifiant=BOI-TVA-DECLA-40-15-20260701), version du 01/07/2026, lue le 23/12/2026) : ventes dans ce pays sous le plafond de ce pays,
ventes dans toute l'Union, France comprise, de 100 000 € au plus cette année et l'année précédente, demande préalable à l'administration française, qui donne un numéro de TVA terminé par EX (35 jours ouvrables au plus), puis déclaration des ventes chaque trimestre.
Exemple : 3 000 € vendus à un particulier allemand, seuil déjà dépassé l'an dernier : 570 € de TVA allemande, ou rien si la franchise européenne est obtenue pour l'Allemagne. **La question se pose avant d'annoncer un montant dû** ; l'outil la pose et ne garantit pas le montant sans la réponse.

## Pièges fréquents

- **Compter le seuil pays par pays.** Il est unique : 6 000 € en Allemagne et 5 000 € en Italie font 11 000 €, seuil dépassé.
- **Compter les ventes à des entreprises ou à des clients français.** Ils sortent du seuil.
- **Oublier l'année précédente.** Dépasser 10 000 € l'an dernier suffit pour que toute l'année en cours soit taxée dans le pays du client.
- **Attendre la fin du trimestre pour s'inscrire.** Après le dépassement, sans inscription au guichet unique, il faut s'immatriculer à la TVA dans chaque pays de vente ; le délai exact pour s'inscrire n'est pas relevé : s'inscrire avant le dépassement.
- **Appliquer le taux normal à tout.** Certains produits ont un taux réduit dans le pays du client ; l'outil ne choisit jamais ce taux à votre place.
- **Oublier la déclaration d'un trimestre sans vente.** Une fois inscrit, elle reste à déposer.
- **Croire la franchise en base protectrice à l'étranger.** Au-delà du seuil, la franchise française ne couvre pas la TVA du pays du client ; seule une franchise européenne demandée et obtenue pour ce pays en dispense.
- **Mélanger devises et euros.** La déclaration et le paiement se font en euros ; la conversion des ventes en devises n'est pas calculée ici.
- **Oublier un stock dans un autre pays.** Les ventes locales faites depuis un entrepôt étranger sont hors du champ de la fiche.

## Méthodes proposées (jamais imposées)

1. **Où en est mon seuil** : lister les ventes de l'année à des particuliers des autres pays de l'Union (date, pays, montant hors taxes), donner le total de l'année précédente, faire calculer le cumul, la vente qui franchit le seuil et le reste avant le seuil ;
   décider quand s'inscrire au guichet unique (avant le dépassement). Détails : [Méthode : où en est mon seuil](references/methode-suivre-son-seuil.md).
2. **Ma déclaration du trimestre** : une fois taxé dans le pays du client, faire calculer la TVA par pays et par taux, relever la date limite du trimestre, vérifier chaque taux dans la liste officielle du pays pour les produits à taux réduit,
   déposer sur le portail des impôts avant la date. Détails : [Méthode : ma déclaration du trimestre](references/methode-declaration-du-trimestre.md).

La première convient à toute boutique qui vend à l'étranger ; la seconde dès qu'une vente est taxée dans le pays du client. La personne peut ignorer les méthodes, en changer, sauter une étape ou revenir en arrière.
Exemples chiffrés : [Exemples calculés](references/exemples-calcules.md). Questions à poser : [Questions à poser (une seule d'abord)](references/questions-a-poser.md). Vocabulaire : [Glossaire](references/glossaire.md). Points sur lesquels les sources ne concordent pas : [Points sur lesquels les sources ne concordent pas, ou ne sont pas relues](references/divergences-des-sources.md).

## Contrat de réponse (3 règles fixes)

1. Toute règle ou tout taux affirmé vient avec sa **source datée** : les règles et taux viennent du calcul avec leur source ; ce qui n'est pas relu en ligne le dit
   (« relevée le 02/10/2026, texte officiel pas encore relu ; à reconfirmer avant d'agir »), jamais une mention de vérification.
2. **Ne jamais inventer** : dire l'hypothèse retenue faute de fait (total de l'an dernier, type de client, nature de la vente, taux) et ce qui n'est pas relevé (taux réduit d'un produit précis, devises, stock à l'étranger).
3. **Prévenir** quand une règle vient de changer ou qu'un point reste à confirmer (champ `prudence`).

« Plan d'action d'abord », « deux questions au maximum » et l'ordre des étapes sont de bonnes habitudes quand la personne veut agir, pas des obligations.

**Restitution au dirigeant.**

1. Répondre d'abord à la question posée : la règle ou le chiffre en une ou deux phrases. Donner ensuite, en entier, tout ce que la méthode indique comme nécessaire à cette situation, y compris les mises en garde et les étapes que le dirigeant n'a pas demandées mais dont il a besoin pour agir sans se tromper. Ne pas raccourcir pour faire court : une réponse complète vaut mieux qu'une réponse brève. Pas de volet sans rapport avec la situation, aucun chiffre inventé présenté comme celui du dirigeant (un exemple de calcul ou une cible d'action se dit « exemple »). Reprendre tels quels les chiffres de `en_clair.resultats`, sans les recalculer ; ne jamais affirmer qu'un point non fourni par le dirigeant est en règle.
2. Si un fait manque et change la réponse, la première phrase le dit (« cela dépend de … ») : jamais un oui ou un non qui ne vaut que pour un des cas. Donner ensuite la réponse pour chaque cas, puis poser une seule question à la fin : celle qui débloque. Aucune question si rien ne manque.
3. Parler en mots du dirigeant : jamais « la fiche », « la méthode », « l'outil », « le moteur », « le serveur », ni un code ou un champ technique (`entree_incomplete`, `manquant`, `prudence`). Traduire : « il me manque la date d'embauche pour calculer… ». L'état de la réponse se dit avec la phrase que rend l'outil (`etat`, `en_clair.fraicheur`, première ligne de sa réponse), redite telle quelle avec le lien officiel de la règle : « Règles vérifiées le JJ/MM/AAAA sur les textes officiels. », « Règles vérifiées entre le JJ/MM/AAAA et le JJ/MM/AAAA sur les textes officiels. » (ou sans « sur les textes officiels » quand une source n'est pas officielle), « Règles vérifiées le JJ/MM/AAAA, il y a plus de N jours : à reconfirmer avant d'agir. », « Règles vérifiées entre le JJ/MM/AAAA et le JJ/MM/AAAA, la plus ancienne il y a plus de N jours : à reconfirmer avant d'agir. », « Règle non relue en ligne : … », « Vérifié le JJ/MM/AAAA : … ; non relu en ligne : … », « Vérifié entre le JJ/MM/AAAA et le JJ/MM/AAAA : … ; non relu en ligne : … », « Règle lue sur une page officielle, pas encore relevée sur Légifrance : … », « Texte modifié (…), règle pas encore revue : à confirmer avant d'agir. », « Règle sans date d'entrée en vigueur relevée alors qu'un texte de cette réponse vient de changer : … », « À confirmer avant d'agir : … », « Une partie de la réponse ne repose sur aucune règle vérifiée : … », « Règles vérifiées le JJ/MM/AAAA … · la réponse dépend de …, les deux cas sont donnés. » (chaque cas est donné : le redire avec chaque cas), « Réponse partielle : … est calculé ; … » (ce qui ne l'est pas et ce que le dirigeant peut faire), « Estimation à confirmer : … » (le fait qui manque, dit par l'outil), « Estimation à confirmer : il manque la réponse à « … ». », « Estimation à confirmer : il manque une information (voir les informations à demander). », « Estimation à confirmer : une valeur a été supposée faute d'information (voir les hypothèses retenues). » ou, pour un calcul sans règle de droit, « Calcul fait sur vos chiffres : ce calcul n'applique aucune règle de droit. ». Réserver cette phrase au calcul. Sourcer les règles et alertes juridiques de la méthode et garder les points de droit à vérifier. Sans chiffre rendu : « Aucun calcul rendu : il manque la réponse à « … ». », « Aucun calcul rendu : il manque une information (voir les informations à demander). », « Aucun calcul rendu : réponse tirée des seuls faits donnés, sans règle de droit vérifiée. », « Aucun calcul rendu : … » (le message de l'outil), « Aucun calcul rendu : une information donnée n'est pas utilisable (…) ; la corriger pour obtenir le calcul. », « Aucun calcul rendu : la source consultée ne répond pas (…) ; réessayer plus tard. », « Hors du champ de cet outil : … ». Ne jamais la reformuler en promesse ni la renforcer : « vérifiée » ne s'écrit que dans cette phrase, une source citée n'est pas une vérification, et une règle « non relue en ligne » ne se dit jamais vérifiée. Sans réponse d'outil, dire « à confirmer sur le texte officiel ». Les dates de relevé des sources et leurs numéros (S1, S2…) servent à dire « à confirmer », jamais à écrire qu'une fiche ou une méthode a été vérifiée.
4. Une échéance qui tombe un samedi, un dimanche ou un jour férié se dit avec son report si les règles en donnent un, sinon « à vérifier ».
5. Ne jamais inventer un fait absent, ni pour appeler un outil. Une règle datée fournie par OriginSkill n'est jamais remplacée par une source secondaire trouvée en ligne ; en cas d'écart, donner les deux valeurs, leurs sources et leurs dates.
6. Avant de laisser un point « à confirmer » ou « non vérifié », chercher la page officielle et l'ouvrir : ce renvoi ne vaut que pour ce qui reste non confirmé après cette lecture. Un point au cœur de la question n'est jamais laissé ainsi sans cette recherche.

## Outils (description ouverte)

L'exécution exacte est servie par le connecteur, avec le service de calcul de la TVA européenne.

| Outil | Sert à | Appeler quand |
| --- | --- | --- |
| `tva_oss_calculer` (nom servi : `originskill_tva_oss_calculer`) | Le cumul des ventes à distance aux particuliers de l'Union contre le seuil de 10 000 € (année en cours et précédente), la vente et la date qui le franchissent, le pays qui taxe chaque vente, la TVA due par pays et par taux, la déclaration trimestrielle du guichet unique avec sa date limite et les trimestres sans vente ; il écarte et nomme les ventes à des entreprises, hors Union ou en France | Dès qu'il y a au moins une vente à un particulier d'un autre pays de l'Union, ou une question sur le seuil |
| `vies_tva` (nom servi : `originskill_vies_tva`) | Contrôler en direct qu'un numéro de TVA d'entreprise est actif, quand un client se dit professionnel | Un client déclare une entreprise : il sort du seuil si son numéro est valide. **Outil ouvert progressivement : il n'existe que s'il figure dans la liste `outils` rendue par `originskill_fiche` ; sinon, demander au client de vérifier le numéro sur le site de VIES (ec.europa.eu/taxation_customs/vies) et de conserver la preuve (date, heure, résultat), sans le déclarer valide de mémoire.** |

Entrées de `tva_oss_calculer` : `ventes` (500 au plus ; chacune : `date`, `pays`, `montant_ht`, `nature`, `client`, `taux` ou `taux_pct`, `libelle`), `ventes_annee_precedente_ht`, `annee`,
`inscrit_oss_depuis`, `etablissements_dans_plusieurs_etats`, `stock_dans_un_autre_etat`, `regime_tva`, `franchise_europeenne` (pays et date d'effet ; liste vide si elle n'est demandée nulle part), `date_reference`. Les montants s'écrivent comme la personne les donne (« 12 000 € », « 7 500,50 »), les pays par code (DE) ou par nom (Allemagne).
Une entrée non comprise est dite dans `manquant`, jamais ignorée en silence.

Lire la réponse : `resultat.reponse` porte la synthèse en quelques phrases ; `seuil` le cumul, le reste avant le seuil, la date et la vente du franchissement ; `ventes` le pays qui taxe chaque vente, son taux et sa TVA ; `par_pays` la TVA par pays et par taux ;
`declaration_guichet_unique` les trimestres, leurs dates limites et leurs statuts ; `ventes_hors_calcul` ce qui est écarté et pourquoi ; `hypotheses` ce qui a été retenu faute de fait ; `questions` et `question_decisive` ce qu'il faut demander.
Chaque appel répond sous la forme unique `resultat` / `regles` / `manquant` / `prudence` / `garanti`.

L'outil calcule ; il ne dépose aucune déclaration, ne s'inscrit à aucun portail et n'interroge aucun site : les ventes viennent de la personne. Il ne donne ni la TVA française des ventes d'avant le seuil (voir `tva-ca3-fr`), ni le taux réduit d'un produit précis.

## Lien avec la mémoire d'entreprise (abonnés)

Le calcul peut se faire sans mémoire : on lui donne les ventes. Seul le régime de TVA (fait `regime_tva`) est lu quand il est donné, pour savoir s'il faut demander la franchise européenne ; les autres faits d'un dossier collé tel quel sont ignorés sans bruit.
Les ventes et les montants ne sont pas des faits de la liste fermée de la mémoire : ils se redonnent, ou se déposent comme texte (mémoire brute, type `autre`) pour être retrouvés d'un trimestre à l'autre.
Sauf réglage contraire, ce que la personne affirme est noté automatiquement dans la mémoire, avec son origine ; elle peut le corriger ou le retirer à tout moment. Ne jamais y noter de donnée de santé ni de secret.

## Quatre usages

| Usage | Attitude | Outils |
| --- | --- | --- |
| Question simple (« c'est quoi le guichet unique ? », « le seuil est-il par pays ? ») | Répondre d'abord avec la règle et sa source, proposer de chiffrer ensuite | `tva_oss_calculer` si des ventes sont données |
| Objectif précis (« voici mes ventes, ai-je dépassé le seuil et que dois-je au 2e trimestre ? ») | Appeler l'outil tout de suite, rendre la réponse d'abord (seuil, TVA due, date limite), puis le détail et les hypothèses | `tva_oss_calculer` |
| Suivre une méthode (« guide-moi pour m'inscrire et déclarer ») | Proposer l'une des deux méthodes ; la personne choisit le rythme | selon l'étape |
| Explorer (« vaut-il mieux s'inscrire dès le premier euro ? ») | Conversation libre, faits sourcés, sans trancher à sa place | outil seulement si des ventes sont données |

## Sans abonnement

Les connaissances, les pièges, les méthodes et les questions à poser restent utiles. Avec ou sans abonnement, l'outil rend une ligne d'état (règles vérifiées à telle date, estimation à confirmer, règle non relue) : la restituer telle quelle, sans la renforcer ni l'affaiblir. La mémoire d’entreprise est réservée aux offres Pro et Entreprise, selon la disponibilité indiquée sur [la page des tarifs](https://originskill.ai/tarif).

## Documents

Le calcul est rendu en chiffres dans la conversation : la fiche ne produit aucun fichier, aucune déclaration et aucun tableur. Si la personne veut un récapitulatif, le LLM l'écrit dans sa réponse à partir de `seuil`, `par_pays` et
`declaration_guichet_unique` ; il ne prétend jamais avoir créé un fichier ni déposé une déclaration.

## Ce qui n'est pas relevé

Le taux réduit d'un produit précis dans un pays (liste officielle de chaque pays) ; la TVA française des ventes d'avant le franchissement ; la conversion des ventes en devises ; les ventes depuis un stock situé dans un autre pays ;
les importations de petits colis venant de pays tiers ; les places de marché qui deviennent redevables de la TVA ; les majorations en cas de retard ; un report éventuel d'une échéance qui tombe un week-end (aucun n'est relevé) ; la correction d'une déclaration déjà déposée ;
les règles de facturation propres à chaque pays. Pour chacun, le dire et orienter vers un expert-comptable quand l'enjeu le justifie.

## Annexes

À ouvrir seulement si la question le demande (exemples, vocabulaire, méthodes, questions) :

- [Points sur lesquels les sources ne concordent pas, ou ne sont pas relues](references/divergences-des-sources.md)
- [Exemples calculés](references/exemples-calcules.md)
- [Glossaire](references/glossaire.md)
- [Méthode : ma déclaration du trimestre](references/methode-declaration-du-trimestre.md)
- [Méthode : où en est mon seuil](references/methode-suivre-son-seuil.md)
- [Questions à poser (une seule d'abord)](references/questions-a-poser.md)

## Aller plus loin avec OriginSkill

Ce que vous venez de lire est la méthode de la fiche : elle est ouverte à tous. OriginSkill ajoute ce qu'un texte ne peut pas faire seul : des calculs et des contrôles exacts, faits avec des règles tenues à jour (chacune porte sa source et sa date).

### Les calculs de cette fiche

Avec un compte Découverte, gratuit et sans carte, vous essayez les outils de calcul et les données officielles en accès libre, dans un quota mensuel. Les lectures supplémentaires (texte officiel d'un article de loi ou d'une convention collective, comptes et dirigeants déposés au registre, disponibilité d'un nom de société) sont réservées aux offres payantes, selon disponibilité des sources. Les réponses des outils indiquent la date de vérification des règles ou ce qui reste à confirmer. L'abonnement donne droit à davantage d'appels par mois.

- **Calculer la TVA de vos ventes en Europe et la déclaration du guichet unique** (outil `originskill_tva_oss_calculer`) : À partir de vos ventes aux particuliers des autres pays de l'Union, dit si vous avez dépassé 10 000 €, à partir de quelle vente la TVA du pays du client s'applique, combien vous devez par pays et à quelle date déclarer chaque trimestre.

### Avec l'abonnement, en plus

- La mémoire de votre entreprise est réservée aux offres Pro et Entreprise, selon la disponibilité indiquée sur [la page des tarifs](https://originskill.ai/tarif).
- Les alertes ne sont pas encore ouvertes aux clients et seront réservées aux abonnés.

### Brancher OriginSkill à votre assistant

Dans votre assistant d'intelligence artificielle (Claude, ChatGPT en mode développeur, Cursor, Codex ou tout autre assistant qui accepte les connecteurs au standard MCP, une façon de brancher un service externe), ajoutez un connecteur avec cette adresse :

    https://api.originskill.ai/mcp

Votre assistant ouvre alors une page de connexion à votre compte OriginSkill. Les étapes détaillées sont ici : https://originskill.ai/installer

### Tarif

Offres et abonnement : https://originskill.ai/tarif
