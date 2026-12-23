---
name: liste-de-prospects-fr
description: "Construire ma liste de prospects. Méthode professionnelle française, avec ses pièges et ses questions à poser. À utiliser quand : « Donne-moi les entreprises de mon secteur dans mon département », « les PME de 10 à 49 salariés » ; « Quel code NAF prendre pour les cabinets comptables, les boulangeries, les PME du bâtiment ? » ; « Puis-je prospecter avec la base Sirene ou un fichier acheté ? », « combien de temps garder ma liste ? »."
license: CC-BY-4.0
---

> **Version gratuite : règles datées entre le 29/11/2026 et le 23/12/2026.** Les règles changent (SMIC, TVA, seuils…). Avec un compte OriginSkill, même gratuit, votre assistant reçoit la règle à jour, avec sa source et sa date.

# Construire ma liste de prospects

Je veux la liste des entreprises de mon secteur, dans ma zone, de telle taille, et celles qui viennent de se créer, tirée des registres publics, propre et utilisable sans enfreindre les règles. Fiche relue le 29/11/2026.

## Quand l'utiliser

- « Donne-moi les entreprises de mon secteur dans mon département », « les PME de 10 à 49 salariés ».
- « Quel code NAF prendre pour les cabinets comptables, les boulangeries, les PME du bâtiment ? »
- « Puis-je prospecter avec la base Sirene ou un fichier acheté ? », « combien de temps garder ma liste ? »

Quand **ne pas** l'utiliser : classer et prioriser la liste (`prospects-prioritaires`) ; décider si l'on peut écrire ou appeler une personne précise (`droit-de-contacter-fr`) ; écrire la séquence de messages (`sequence-multicanale`) ; bâtir le plan d'acquisition global (`plan-acquisition-clients-fr`). Aucun fichier, logiciel ou prestataire n'est recommandé.

## Les vérifications à faire en premier

- **Pour constituer une liste**, préciser l'unité recherchée (entreprise ou établissement), le territoire (siège ou implantation) et l'activité réelle. Appeler `originskill_entreprises_rechercher` si disponible avec les filtres justifiés. Le [département et le code postal filtrent les établissements](https://recherche-entreprises.api.gouv.fr/openapi.json), mais l’outil affiche le siège. Une page rend au plus 25 entreprises ; suivre la page suivante si le périmètre le demande. Pour une offre locale, garder la ligne de l’établissement (SIRET), en la lisant dans Sirene ou l’annuaire. Pour enrichir une liste de SIREN fournie, appeler `originskill_entreprise_signaux` si exposé, puis cibler au besoin une lecture BODACC par SIREN fourni. Garder par ligne le SIREN ou SIRET, la source et sa date, l'état et le millésime de l'effectif ; indiquer le périmètre lu et toute troncature.
- **Pour exploiter une liste dans la durée**, la rafraîchir à partir des identifiants stables (NAF 2025 au 1er janvier 2027, situation 2). Un signal lu dans un registre n'est pas un besoin d'achat.
- **Avant une prise de contact**, vérifier séparément l'origine de la donnée et la règle du canal et de l'objet du message (situation 7). Une adresse nominative publique reste une donnée personnelle. Utiliser `originskill_contact_verifier` si disponible pour examiner un canal sur des faits fournis.

**Pour répondre** : la règle qui tranche d'abord, appliquée aux faits donnés, puis **chaque partie de la question** (ce qu'il fallait faire, ce qu'il faut faire maintenant, ce que l'on risque, la démarche concrète et sa prochaine date). La fiche s'ajoute à la recherche de l'assistant, elle ne la remplace pas : compléter par une recherche sur les sources officielles ce que la fiche ne porte pas. Si un fait décisif manque, traiter chaque cas, dire quoi vérifier et où, et ne poser la question qu'à la fin. Quand la personne demande si elle a le droit ou ce qu'elle risque, donner la sanction ou la suite possible avec son lien officiel. Adapter chaque point au cas (qui écrit, à qui, d'où vient la donnée) au lieu de le recopier ; peu de liens, les décisifs. Calculer chaque date et chaque montant en entier. Un exemple chiffré ne contredit jamais la date ou le montant conclu.

**Ce qu'une réponse complète contient.** Critères codés (situations 1 à 3) ; siège ou établissement (4) ; source gratuite et sa limite (5, 6) ; pièges des données ; règles de contact et de conservation (7) ; nettoyage et compte (8) ; prochaine date utile. Quand la réponse est non, donner aussi la voie permise la plus proche de ce que veut la personne (autre canal, sous ses propres conditions ; adresse générique de l'entreprise ; accord préalable recueilli d'abord), jamais un moyen de joindre une personne qui s'est opposée ou d'obtenir sans accord ce que la règle soumet à l'accord.

Avant de répondre, lire la situation qui correspond à la demande : elle porte les exceptions et les dates que ces premières lignes ne reprennent pas.

## Par situation : les points à ne pas oublier

À utiliser d'abord. Chaque critère se traduit en code officiel ; chaque chiffre de la liste se date (de quelle année est l'effectif, de quel jour la liste).

## 1. Traduire la cible en critères que les registres connaissent

- Les registres publics connaissent : **activité** (code NAF ou APE), **lieu** (commune, code postal, département, du siège ou de l'établissement), **tranche d'effectif salarié**, **catégorie d'entreprise** (PME, ETI, grande entreprise), **forme juridique**, **date de création**, **état** (active ou cessée). Ils ne connaissent ni le chiffre d'affaires pour la plupart des entreprises, ni le besoin, ni le budget.
- Donc deux étages : le registre fait la liste large ; le besoin (déclencheur, équipement) la trie ensuite (`prospects-prioritaires`).
- Les auteurs divergent sur le point de départ : les clients les plus satisfaits et fidèles (James Eudy, site Predictable Revenue d'Aaron Ross, 17/02/2024) ; ceux qui **réussiront** avec l'offre (Lincoln Murphy, 2014) ; une liste classée par probabilité d'achat, travaillée avec régularité (Jeb Blount, 2015) ; les événements déclencheurs datés (Craig Elias, 2008). Détail : [Méthode : définir la cible et la traduire en critères](references/methode-definir-la-cible.md).
- Fait décisif : les 5 à 10 meilleurs clients actuels (activité, taille, lieu) ; sans clients, une hypothèse datée à retester.

## 2. Le code NAF : utile mais approximatif, et il change le 01/01/2027

- Le code APE est attribué automatiquement par l'Insee à l'immatriculation ; il « n'a pas de valeur juridique » ; **une entreprise n'a qu'un seul code**, celui de l'activité principale (effectifs pour l'industrie, chiffre d'affaires pour le commerce et les services) ([Service-Public, vérifié le 21/01/2026](https://entreprendre.service-public.gouv.fr/vosdroits/F33050)). Une entreprise qui fait aussi votre activité en secondaire n'apparaît pas sous ce code.
- Donc : prendre **plusieurs codes voisins**, compléter par une recherche par mots, et vérifier un échantillon à la main.
- **NAF 2025** : la NAF rév. 2 reste en vigueur jusqu'à fin 2026 ; à compter du **01/01/2027**, tous les codes APE sont remplacés par ceux de la NAF 2025 (décret n° 2025-736 du 31/07/2025) ([Insee, mis à jour le 12/02/2026](https://www.insee.fr/fr/information/8181066) ; [Insee, 14/01/2026](https://www.insee.fr/fr/information/8727948)). En 2026 seul l'ancien code est officiel ; le futur se lit sur sirene.gouv.fr (« Code APE 2025 »).
- **Préparer dès maintenant** : les fichiers stock Sirene portent déjà les deux codes (variables `activitePrincipaleNAF25UniteLegale` et `activitePrincipaleNAF25Etablissement`). Dernier stock à double codification : celui du 01/01/2027 (données au 31/12/2026), gardé en ligne jusqu'au 31/03/2027. Le **05/01/2027**, l'API Sirene et le nouveau stock ne portent plus que la NAF 2025 et ces deux variables disparaissent ([data.gouv.fr, 02/12/2026](https://www.data.gouv.fr/datasets/base-sirene-des-entreprises-et-de-leurs-etablissements-siren-siret)). Tables de passage dans les deux sens : Insee, octobre 2026. Garder deux champs dans le fichier clients, rapprocher par SIREN ou SIRET, comparer les entrées et sorties de chaque filtre ; un ancien code peut se répartir sur plusieurs nouveaux : ne pas écrire « X devient Y » sans la table.
- Conséquence : une requête enregistrée avec un code rév. 2 (« 62.01Z ») est à **refaire en NAF 2025** dès le 05/01/2027 ; ne pas mélanger les deux nomenclatures.
- Fait décisif : l'activité précise des clients visés, en mots, pour choisir les codes.

## 3. La taille : tranches d'effectif et catégorie

- Codes des tranches d'effectif salarié de Sirene ([Insee, description des listes, version du 01/12/2018](https://insee.fr/fr/statistiques/fichier/3711695/Description-liste-sirene-fr.pdf)) : NN non employeuse ; 00 aucun salarié au 31/12 mais en a employé dans l'année ; 01 = 1 ou 2 ; 02 = 3 à 5 ; 03 = 6 à 9 ; 11 = 10 à 19 ; 12 = 20 à 49 ; 21 = 50 à 99 ; 22 = 100 à 199 ; 31 = 200 à 249 ; 32 = 250 à 499 ; 41 = 500 à 999 ; 42 = 1 000 à 1 999 ; 51 = 2 000 à 4 999 ; 52 = 5 000 à 9 999 ; 53 = 10 000 et plus. Exemple : « 10 à 49 salariés » = codes 11 et 12 ; « moins de 10 » = 01, 02, 03 (et 00, NN si l'on veut les non-employeurs).
- **L'effectif a deux ans de retard** : depuis le 01/10/2026, les tranches diffusées sont celles **au 31/12/2024** ([data.gouv.fr, base Sirene, mise à jour le 05/11/2026](https://www.data.gouv.fr/datasets/base-sirene-des-entreprises-et-de-leurs-etablissements-siren-siret)). 
- **NN n'est pas « 0 salarié »** : non employeuse ou effectif non renseigné ; ne pas l'exclure ni l'inclure sans le dire.
- **Catégorie d'entreprise** ([Insee, définition, page sans date](https://www.insee.fr/fr/metadonnees/definition/c1057)) : microentreprise (moins de 10 personnes, chiffre d'affaires ou bilan de 2 M€ au plus) ; PME (moins de 250 personnes, et chiffre d'affaires de 50 M€ au plus ou bilan de 43 M€ au plus) ; ETI (moins de 5 000, chiffre d'affaires de 1 500 M€ au plus ou bilan de 2 000 M€ au plus) ; grande entreprise au-delà. Valeur 2024 dans Sirene.
- Fait décisif : la taille qui compte pour l'offre (salariés, sites, chiffre d'affaires) et si l'on vise le groupe ou la filiale.

## 4. Siège ou établissement : ne pas se tromper de ligne

- Le **SIREN** (9 chiffres) désigne l'entreprise (unité légale) ; le **SIRET** (14 chiffres) chaque établissement. La tranche d'effectif d'un établissement ne compte que ce site ; une unité légale est employeuse si l'un de ses établissements actifs l'est (Insee, 01/12/2018).
- Pour une offre **locale** (dépannage, livraison, formation sur site), filtrer les **établissements** de la zone, pas les sièges : une enseigne nationale a son siège à Paris et un établissement dans votre ville.
- Dédoublonner par SIREN quand on vise une décision prise au siège.

## 5. Les entreprises créées récemment

- La **date de création** est un critère de l'annuaire des entreprises (« constituer une liste », voir situation 6) et figure dans la base Sirene.
- Le **BODACC** publie les immatriculations et créations (bulletin A), les modifications et radiations (B), les dépôts de comptes (C), cinq fois par semaine, en données ouvertes (Licence Ouverte) ([data.gouv.fr, mise à jour le 27/11/2026](https://www.data.gouv.fr/datasets/bodacc)).
- Pièges : beaucoup de créations sont des entreprises individuelles sans salarié ; opposition à la prospection à respecter (situation 7) ; une création récente n'a ni effectif ni comptes diffusés. Après le filtre de date, vérifier l'état actif.
- Fait décisif : ce que la création change pour l'offre (premier équipement, premier salarié, local).

## 6. Les sources gratuites et leurs limites

- **Annuaire des entreprises** : constitution de listes d'établissements **jusqu'à 200 000 unités**, par localisation, activité, catégorie juridique, tranches d'effectif et date de création ; mise à jour de sa propre liste de SIREN ou SIRET **jusqu'à 500 unités** ([Insee, mise à jour le 17/10/2024](https://www.insee.fr/fr/information/3591226)).
- **API Recherche d'entreprises** (produite par la DINUM, avec l'Insee et l'INPI pour partenaires) : accès ouvert, **7 appels par seconde**, filtres NAF, code postal, effectif ; les entreprises **non diffusibles n'y sont pas** ([data.gouv.fr, page sans date](https://www.data.gouv.fr/dataservices/api-recherche-dentreprises)).
- **Base Sirene** : fichiers stock mensuels sous Licence Ouverte 2.0, API Sirene mise à jour chaque jour ; contient aussi les **unités cessées et établissements fermés** depuis 1973 : filtrer l'état actif. Les représentants légaux ne sont pas diffusés en données ouvertes (data.gouv.fr, 05/11/2026).
- **Diffusion partielle** (statut « P ») : pour une personne physique, nom, prénoms, adresse dans la commune et géolocalisation sont masqués ; pour une personne morale, l'adresse dans la commune et la géolocalisation (même page). Une liste complète de toutes les entreprises n'existe donc pas en accès libre.

## 7. Les règles avant de contacter qui que ce soit

- **Opposition au répertoire** : une personne physique peut demander que ses informations ne soient pas utilisées par des tiers à des fins de prospection, notamment commerciale ([Article A123-96 du Code de commerce](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000045515238), également cité par [data.gouv.fr](https://www.data.gouv.fr/dataservices/api-sirene-dont-unites-a-diffusion-partielle)) ; l'opposition est rendue publique ([article R123-320, version au 01/01/2023](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000046073548)). Tenir compte du **statut de diffusion le plus récent** : une liste extraite il y a six mois est à rafraîchir.
- Écarter de la campagne une ligne dont les coordonnées ont été masquées. Pour cette campagne, ne pas reconstituer les coordonnées masquées avec une autre source, sauf accord de la personne. [Insee](https://www.insee.fr/fr/information/7456564).
- **Courriel à un professionnel** : possible sans accord préalable sur l'intérêt légitime **si l'objet est en rapport avec sa profession** (un logiciel au directeur informatique) ; opposition simple et gratuite ; le lien se juge **destinataire par destinataire** (sa fonction : l'associé qui décide, pas l'assistant) ; les adresses génériques de personnes morales (contact@, info@) échappent à ces règles : c'est le repli quand on ignore qui décide, sauf si elle désigne en fait un entrepreneur en nom propre (personne physique) ; identité de l'expéditeur et moyen de refus dans **chaque** message ([CNIL, 10/06/2026](https://www.cnil.fr/fr/la-prospection-commerciale-par-courrier-electronique-sms-mms-et-automate-dappel)). Pour une personne physique prospectée hors de sa profession : accord préalable par une case à cocher non précochée, jamais par les conditions générales (même page ; [L34-5, en vigueur depuis le 26/07/2020](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000042155961)). Message mixte (« pour votre cabinet ou pour vous-même ») : retirer la partie personnelle ou la réserver aux personnes qui ont donné cet accord.
- **Exception du client existant** : produits ou services analogues de la même entreprise, coordonnées recueillies directement lors d'une vente ou prestation (un simple compte créé ne suffit pas), opposition simple et gratuite au recueil et dans chaque courriel (L34-5 ; CNIL, même page).
- **Téléphone à un particulier** (depuis le 11/08/2026) : accord préalable, donné par un acte clair, qui nomme l'entreprise, les biens ou services et une durée d'un an au plus sans reconduction tacite, retirable à tout moment même oralement ; une phrase prérédigée ne suffit pas ; **la preuve de l'accord incombe au professionnel**, gardée 3 ans ([R223-1](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000054491464), [R223-2](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000054491459)). Exception : appel lié à un contrat en cours (un chantier terminé n'en est plus un). Appels du lundi au vendredi, 10 h-13 h et 14 h-20 h, hors jours fériés, sauf accord sur un autre moment ([CNIL, 10/06/2026](https://www.cnil.fr/fr/prospection-commerciale-par-telephone-hors-automate-dappel-quelles-sont-les-regles)).
- **Rappel demandé par le particulier** : ce n'est pas de la prospection si le professionnel justifie la demande, rappelle dans les **5 jours ouvrables** et s'en tient aux biens ou services demandés ; justificatif gardé 3 ans sous forme numérique. La CNIL l'admet pour tout particulier (même page) ; [R223-4](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000054491448) l'écrit pour les travaux interdits de démarchage. Une case « j'accepte d'être appelé par des partenaires » n'est pas une demande de rappel.
- **Travaux du logement** (économies d'énergie, énergies renouvelables, adaptation à l'âge ou au handicap) et compte personnel de formation : démarchage téléphonique **interdit même avec l'accord de la personne** ; seules sorties : contrat en cours ou rappel demandé ci-dessus. Vaut pour le centre d'appels mandaté : le professionnel qui tire profit de l'appel est **présumé responsable**, sauf à prouver qu'il n'en est pas à l'origine. Contrat conclu après un appel illicite : **nul**, la signature ne régularise rien ; ne pas engager les travaux, corriger la pratique des commerciaux ([L223-1](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000051830285)). Amende administrative jusqu'à 75 000 € (personne physique) et 375 000 € (personne morale) ([L242-16, version en vigueur depuis le 26/07/2020](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000042155954)). Détail : `droit-de-contacter-fr`.
- Adresse devinée à partir du nom et de l'entreprise : possible sur l'intérêt légitime seulement sous conditions (attente raisonnable de la personne, pas de coordonnées volontairement protégées, opposition immédiate, conservation limitée) ([CNIL, 16/10/2026](https://www.cnil.fr/fr/reconstitution-adresses-professionnelles-quel-cadre)).
- **Téléphone à un professionnel** : intérêt légitime si l'appel est lié à sa profession, information, opposition, identification de l'appelant ([CNIL, page datée du 10/06/2026](https://www.cnil.fr/fr/prospection-commerciale-par-telephone-hors-automate-dappel-quelles-sont-les-regles)). L'accord préalable du 11/08/2026 ne vise que **le consommateur** (L223-1), sans liste d'opposition. Portable personnel d'un professionnel, ou entrepreneur individuel joint pour une offre sans lien avec son métier : le régime du consommateur peut être invoqué ; passer par le numéro de l'entreprise (`droit-de-contacter-fr`).
- **Information de la personne** dont la donnée vient d'un registre, d'un fichier acheté, d'un salon ou d'un outil : par vous, avec la source, au premier message et **au plus tard un mois après l'obtention**, même pour les fiches gardées pour plus tard ; noter la date de réception de chaque fichier (RGPD, article 14 ; [CNIL](https://www.cnil.fr/fr/questions-reponses-sur-les-referentiels-relatifs-la-gestion-des-activites-commerciales-et-des)).
- **Fichier acheté ou outil d'extraction** : l'achat est permis, mais « conforme RGPD » ne prouve rien et l'utilisateur reste responsable. Demander par champ l'origine et la date, la preuve de l'information donnée et la purge des oppositions ; écarter toute coordonnée d'origine inconnue ou tirée d'un profil à visibilité restreinte ; croiser avec sa liste repoussoir **avant chaque import** : un nouveau fichier ne lève pas une opposition. Repère : amende de 240 000 € à un éditeur d'extension (coordonnées à visibilité limitée, conservation trop longue, information tardive), sur plaintes de personnes démarchées par ses clients ([CNIL, 19/12/2024](https://www.cnil.fr/fr/aspiration-de-donnees-sanction-de-240-000-euros-lencontre-de-la-societe-kaspr)).
- **Suivi des ouvertures** (pixel de l'outil d'envoi) : la recommandation de la CNIL sur l'article 82 de la loi Informatique et Libertés soumet au consentement préalable du destinataire la mesure des ouvertures pour suivre ou optimiser une campagne. Elle n'en exempte que la mesure individuelle **strictement nécessaire** à la délivrabilité. L'expéditeur doit pouvoir démontrer que la mesure individuelle se limite à ce qui est strictement nécessaire pour adapter la fréquence ou arrêter les envois aux destinataires inactifs, et que le courriel a été expressément demandé ou se rattache à un service expressément demandé : par exemple une prospection que le destinataire a accepté de recevoir ; un courriel envoyé sans accord préalable au titre de l'exception des produits ou services analogues n'en bénéficie pas. En principe, conserver uniquement la date de la dernière ouverture, sans l'heure, en remplaçant la précédente. Hors exemption et sans consentement : couper le suivi individuel dans l'outil. Une statistique globale peut réutiliser des données collectées avec consentement ou sous exemption, après anonymisation effective. L'expéditeur respecte aussi l'opposition applicable au suivi : une mesure exemptée, fondée sur l'intérêt légitime, s'accompagne d'un moyen aisément accessible de s'y opposer ([questions-réponses de la CNIL, question 11](https://www.cnil.fr/fr/faq-recommandation-pixels-courriers-electroniques)). Un retrait du consentement met fin à l'exploitation des pixels concernés, y compris dans les courriels déjà envoyés ; le lien de retrait figure dans le pied de page de chaque courriel (recommandation, partie 5 ; questions-réponses, question 22). Une simple ouverture ne relance jamais, à elle seule, le délai de conservation de trois ans : ce n'est pas un contact venant du prospect ([CNIL, recommandation adoptée le 12/03/2026, parties 3.1 et 3.2](https://www.cnil.fr/sites/default/files/2026-04/recommandation-pixels_de_suivi.pdf) ; [CNIL, questions-réponses du 22/07/2026, questions 5, 6, 9 et 15](https://www.cnil.fr/fr/faq-recommandation-pixels-courriers-electroniques)).
- **Conservation** : données d'un prospect **3 ans à compter de la collecte ou du dernier contact venant du prospect** (un clic dans un courriel compte), puis le relancer pour savoir s'il veut continuer, sinon supprimer ou archiver ([CNIL, questions-réponses sur les référentiels de gestion commerciale, 28/01/2022](https://www.cnil.fr/fr/questions-reponses-sur-les-referentiels-relatifs-la-gestion-des-activites-commerciales-et-des)). Exemple : dernier clic le 15/03/2026 → réexamen au plus tard le 15/03/2029.

## 8. Nettoyer la liste, puis la classer

- Une personne qui s'oppose reste dans une liste repoussoir (le minimum utile, au moins 3 ans), au lieu d'être effacée. [CNIL](https://www.cnil.fr/fr/questions-reponses-sur-les-referentiels-relatifs-la-gestion-des-activites-commerciales-et-des).
- Dans l'ordre : retirer les cessées et fermées ; dédoublonner (par SIREN ou SIRET selon la situation 4) ; retirer les oppositions (statut de diffusion, liste d'opposition maison) ; signaler les procédures collectives publiées au BODACC (risque d'impayé, pas un signal d'achat) ; marquer l'effectif « NN » et l'année de l'effectif.
- Exemple (chiffres d'exemple) : 1 200 établissements extraits ; − 90 fermés, − 60 doublons de SIREN, − 25 oppositions, − 40 en procédure collective = 1 200 − 215 = **985** comptes. À 20 comptes travaillés par jour (cible à ajuster), 985 ÷ 20 = 49,25, soit **50 jours ouvrés**.
- Puis classer (offre, déclencheurs, rôles à joindre) : `prospects-prioritaires`.

## Les faits qui changent la réponse

Répondre avec ce que l'on sait, indiquer les faits qui restent à établir, puis poser la question qui change le plus la liste, une seule d'abord.

| Fait | Pourquoi il compte |
| --- | --- |
| L'offre et les meilleurs clients actuels | Choix des codes NAF, de la taille, du lieu. |
| Offre décidée au siège ou sur le site | Liste d'unités légales ou d'établissements. |
| La zone (commune, département, région) et le canal prévu | Volume, règles de contact applicables. |
| La date de la liste et l'année de l'effectif | Fraîcheur, statut de diffusion, NAF 2025 au 01/01/2027. |

## Connaissances du métier

**La réponse courte.** Les registres publics donnent gratuitement une liste large et datée ; le tri par besoin, la vérification à la main et le respect des oppositions font la liste utile. Détail des sources et des codes : [Règles détaillées](references/regles-detaillees.md).

## Pièges fréquents

- Prendre un seul code NAF ; lire la tranche d'effectif comme l'effectif d'aujourd'hui (elle date du 31/12/2024) ; traiter NN comme zéro salarié ; filtrer les sièges pour une offre locale ; garder les entreprises cessées ; ignorer le statut de diffusion ou ne jamais rafraîchir la liste.
- **Croire que « B2B » autorise tout** : l'objet doit être lié à la profession, l'opposition se respecte, y compris après l'achat d'un nouveau fichier.

## Méthodes proposées (jamais imposées)

1. **Définir la cible et la traduire en critères**, avec les voix qui divergent : [Méthode : définir la cible et la traduire en critères](references/methode-definir-la-cible.md).
2. **Extraire, nettoyer et tenir la liste** : [Méthode : extraire, nettoyer et tenir la liste](references/methode-extraire-et-nettoyer.md).

La personne peut ignorer les méthodes, en changer, sauter une étape ou revenir en arrière. Questions à poser : [Questions à poser](references/questions-a-poser.md). Vocabulaire : [Glossaire](references/glossaire.md).

## Contrat de réponse (3 règles fixes)

1. Toute règle ou tout chiffre affirmé vient avec son **lien officiel** et la date de sa version ou de sa publication, jamais une date de lecture (« consultée le ») (sauf la date de relevé ou de vérification rendue par un outil, citée accolée au lien officiel) ni un nom de
   circulaire sans lien ; ce qui n'est pas relu en ligne le dit (« source à vérifier »).
2. **Ne jamais inventer** : indiquer ce qui manque et distinguer les cas selon les faits à confirmer ; jamais de valeur implicite, un fait manquant donne une question. Ne jamais donner un nombre d'entreprises sans l'avoir lu dans une source datée.
3. **Prévenir** quand une règle vient de changer (champ `prudence`) : ici, la NAF 2025 au 01/01/2027 et le consentement au démarchage téléphonique des consommateurs depuis le 11/08/2026. La question sur le fait décisif vient en dernier, après la réponse complète.

**Dans chaque réponse, en plus.** Donner les codes exacts (NAF, tranches). Dater l'effectif. Faire les comptes en entier. Dire siège ou établissement.

« Plan d'action d'abord » et l'ordre des étapes sont de bonnes habitudes, pas des obligations.

**Restitution au dirigeant.**

1. Répondre d'abord à la question posée : la règle ou le chiffre en une ou deux phrases. Donner ensuite, en entier, tout ce que la méthode indique comme nécessaire à cette situation, y compris les mises en garde et les étapes que le dirigeant n'a pas demandées mais dont il a besoin pour agir sans se tromper. Ne pas raccourcir pour faire court : une réponse complète vaut mieux qu'une réponse brève. Pas de volet sans rapport avec la situation, aucun chiffre inventé présenté comme celui du dirigeant (un exemple de calcul ou une cible d'action se dit « exemple »). Reprendre tels quels les chiffres de `en_clair.resultats`, sans les recalculer ; ne jamais affirmer qu'un point non fourni par le dirigeant est en règle.
2. Si un fait manque et change la réponse, la première phrase le dit (« cela dépend de … ») : jamais un oui ou un non qui ne vaut que pour un des cas. Donner ensuite la réponse pour chaque cas, puis poser une seule question à la fin : celle qui débloque. Aucune question si rien ne manque.
3. Parler en mots du dirigeant : jamais « la fiche », « la méthode », « l'outil », « le moteur », « le serveur », ni un code ou un champ technique (`entree_incomplete`, `manquant`, `prudence`). Traduire : « il me manque la date d'embauche pour calculer… ». L'état de la réponse se dit avec la phrase que rend l'outil (`etat`, `en_clair.fraicheur`, première ligne de sa réponse), redite telle quelle avec le lien officiel de la règle : « Règles vérifiées le JJ/MM/AAAA sur les textes officiels. », « Règles vérifiées entre le JJ/MM/AAAA et le JJ/MM/AAAA sur les textes officiels. » (ou sans « sur les textes officiels » quand une source n'est pas officielle), « Règles vérifiées le JJ/MM/AAAA, il y a plus de N jours : à reconfirmer avant d'agir. », « Règles vérifiées entre le JJ/MM/AAAA et le JJ/MM/AAAA, la plus ancienne il y a plus de N jours : à reconfirmer avant d'agir. », « Règle non relue en ligne : … », « Vérifié le JJ/MM/AAAA : … ; non relu en ligne : … », « Vérifié entre le JJ/MM/AAAA et le JJ/MM/AAAA : … ; non relu en ligne : … », « Règle lue sur une page officielle, pas encore relevée sur Légifrance : … », « Texte modifié (…), règle pas encore revue : à confirmer avant d'agir. », « Règle sans date d'entrée en vigueur relevée alors qu'un texte de cette réponse vient de changer : … », « À confirmer avant d'agir : … », « Une partie de la réponse ne repose sur aucune règle vérifiée : … », « Règles vérifiées le JJ/MM/AAAA … · la réponse dépend de …, les deux cas sont donnés. » (chaque cas est donné : le redire avec chaque cas), « Réponse partielle : … est calculé ; … » (ce qui ne l'est pas et ce que le dirigeant peut faire), « Estimation à confirmer : … » (le fait qui manque, dit par l'outil), « Estimation à confirmer : il manque la réponse à « … ». », « Estimation à confirmer : il manque une information (voir les informations à demander). », « Estimation à confirmer : une valeur a été supposée faute d'information (voir les hypothèses retenues). » ou, pour un calcul sans règle de droit, « Calcul fait sur vos chiffres : ce calcul n'applique aucune règle de droit. ». Réserver cette phrase au calcul. Sourcer les règles et alertes juridiques de la méthode et garder les points de droit à vérifier. Sans chiffre rendu : « Aucun calcul rendu : il manque la réponse à « … ». », « Aucun calcul rendu : il manque une information (voir les informations à demander). », « Aucun calcul rendu : réponse tirée des seuls faits donnés, sans règle de droit vérifiée. », « Aucun calcul rendu : … » (le message de l'outil), « Aucun calcul rendu : une information donnée n'est pas utilisable (…) ; la corriger pour obtenir le calcul. », « Aucun calcul rendu : la source consultée ne répond pas (…) ; réessayer plus tard. », « Hors du champ de cet outil : … ». Ne jamais la reformuler en promesse ni la renforcer : « vérifiée » ne s'écrit que dans cette phrase, une source citée n'est pas une vérification, et une règle « non relue en ligne » ne se dit jamais vérifiée. Sans réponse d'outil, dire « à confirmer sur le texte officiel ». Les dates de relevé des sources et leurs numéros (S1, S2…) servent à dire « à confirmer », jamais à écrire qu'une fiche ou une méthode a été vérifiée.
4. Une échéance qui tombe un samedi, un dimanche ou un jour férié se dit avec son report si les règles en donnent un, sinon « à vérifier ».
5. Ne jamais inventer un fait absent, ni pour appeler un outil. Une règle datée fournie par OriginSkill n'est jamais remplacée par une source secondaire trouvée en ligne ; en cas d'écart, donner les deux valeurs, leurs sources et leurs dates.
6. Avant de laisser un point « à confirmer » ou « non vérifié », chercher la page officielle et l'ouvrir : ce renvoi ne vaut que pour ce qui reste non confirmé après cette lecture. Un point au cœur de la question n'est jamais laissé ainsi sans cette recherche.

## Pas d'outil de calcul

Pas de calcul dédié. Sans outil, la fiche donne critères, codes et marche à suivre ; jamais une liste d'entreprises qu'elle n'a pas lue.

## Avec l'abonnement (si les outils sont branchés)

- `originskill_entreprises_rechercher` : entreprises par code NAF, département ou code postal (filtre sur les établissements, siège seul affiché), tranche d'effectif, catégorie, actives seulement ; 25 résultats par page au plus, avec source et date de lecture ; ni coordonnées, ni note, ni filtre sur la date de création.
- `originskill_entreprise_signaux` : sur 1 à 50 SIREN donnés, signaux datés (création de moins de 24 mois, changement de dirigeant, cessation, recrutement si la source est branchée).
- `originskill_bodacc_annonces` : annonces BODACC d'un SIREN donné (procédures, ventes, modifications, radiations).
- `originskill_contact_verifier` : verdict par canal pour un contact ou un lot de 1 à 500 contacts.

## Lien avec la mémoire d'entreprise (abonnés)

La fiche ne consomme aucun fait de la mémoire d'entreprise. Sauf réglage contraire, ce que la personne affirme est noté automatiquement dans la mémoire, avec son origine ; elle peut le corriger ou le retirer à tout moment. Ne jamais y noter de donnée de santé ni de secret.

## Quatre usages

| Usage | Attitude | Outils |
| --- | --- | --- |
| Question simple (« quel code pour les boulangeries ? ») | Le code, sa limite, son changement en 2027 | aucun |
| Objectif précis (« les PME du BTP de 10 à 49 salariés en Gironde ») | Critères codés, source, nettoyage ; liste lue seulement si l'outil est branché | `originskill_entreprises_rechercher` |
| Suivre une méthode (« aide-moi à bâtir ma liste ») | Proposer la méthode ; la personne choisit le rythme | selon l'étape |
| Explorer (« quelle cible viser ? ») | Montrer les voix qui divergent, sans trancher à sa place | aucun |

## Sans abonnement

Avec ou sans abonnement, l'outil rend une ligne d'état (règles vérifiées à telle date, estimation à confirmer, règle non relue) : la restituer telle quelle, sans la renforcer ni l'affaiblir.
La mémoire d’entreprise est réservée aux offres Pro et Entreprise, selon la disponibilité indiquée sur [la page des tarifs](https://originskill.ai/tarif).

## Documents

La fiche ne produit aucun fichier et n'envoie rien ; une grille ou un tableau s'écrit dans la réponse. Un texte aidé reste un **projet à relire**, jamais « prêt à envoyer ».

## Ce qui n'est pas relevé

- La liste des codes NAF 2025 et les tables de passage (fichiers non ouverts : aucun code NAF 2025 n'est donné ici) ; le nombre de résultats rendus par l'API au-delà d'une page.
- La présence au BODACC des entrepreneurs individuels non inscrits au registre du commerce.
- Les règles de prospection hors de France, le SMS et les automates d'appel (`droit-de-contacter-fr`).

## Annexes

À ouvrir seulement si la question le demande (exemples, vocabulaire, méthodes, questions) :

- [Glossaire](references/glossaire.md)
- [Liens officiels](references/liens-officiels.md)
- [Méthode : définir la cible et la traduire en critères](references/methode-definir-la-cible.md)
- [Méthode : extraire, nettoyer et tenir la liste](references/methode-extraire-et-nettoyer.md)
- [Questions à poser](references/questions-a-poser.md)
- [Règles détaillées](references/regles-detaillees.md)

## Aller plus loin avec OriginSkill

Ce que vous venez de lire est la méthode de la fiche : elle est ouverte à tous. OriginSkill ajoute ce qu'un texte ne peut pas faire seul : des calculs et des contrôles exacts, faits avec des règles tenues à jour (chacune porte sa source et sa date).

### Les calculs de cette fiche

Avec un compte Découverte, gratuit et sans carte, vous essayez les outils de calcul et les données officielles en accès libre, dans un quota mensuel. Les lectures supplémentaires (texte officiel d'un article de loi ou d'une convention collective, comptes et dirigeants déposés au registre, disponibilité d'un nom de société) sont réservées aux offres payantes, selon disponibilité des sources. Les réponses des outils indiquent la date de vérification des règles ou ce qui reste à confirmer. L'abonnement donne droit à davantage d'appels par mois.

- **Repérer les événements récents sur une liste d'entreprises** (outil `originskill_entreprise_signaux`) : Pour une liste de 1 à 50 entreprises (numéros SIREN), rend ce que les registres officiels disent de chacune, avec sa date : activité, effectif, création, signaux utiles pour une prospection.
- **Trouver des entreprises par critères (prospection)** (outil `originskill_entreprises_rechercher`) : Trouve des entreprises dans le registre public selon l'activité, le lieu, la taille ou la date de création, pour bâtir une liste de prospects.
- **Lire les annonces légales d'une entreprise** (outil `originskill_bodacc_annonces`) : Lit les annonces publiées au Bulletin officiel des annonces civiles et commerciales sur une entreprise : procédures collectives, ventes, comptes déposés, modifications.
- **Savoir si l'on a le droit de contacter un prospect ou un client** (outil `originskill_contact_verifier`) : Dit si l'on peut contacter un professionnel ou un particulier par e-mail, téléphone ou courrier : oui, non ou à confirmer, avec la règle et ses conditions.

### Avec l'abonnement, en plus

- La mémoire de votre entreprise est réservée aux offres Pro et Entreprise, selon la disponibilité indiquée sur [la page des tarifs](https://originskill.ai/tarif).
- Les alertes ne sont pas encore ouvertes aux clients et seront réservées aux abonnés.

### Brancher OriginSkill à votre assistant

Dans votre assistant d'intelligence artificielle (Claude, ChatGPT en mode développeur, Cursor, Codex ou tout autre assistant qui accepte les connecteurs au standard MCP, une façon de brancher un service externe), ajoutez un connecteur avec cette adresse :

    https://api.originskill.ai/mcp

Votre assistant ouvre alors une page de connexion à votre compte OriginSkill. Les étapes détaillées sont ici : https://originskill.ai/installer

### Tarif

Offres et abonnement : https://originskill.ai/tarif
