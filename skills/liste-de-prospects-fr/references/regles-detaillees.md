# Règles détaillées

Chaque règle porte son lien officiel et la date de sa version. Ce qui n'a pas été relu est dit.

## Le code NAF ou APE

- Attribué automatiquement par l'Insee à l'immatriculation ; doit correspondre à l'activité réellement exercée ; un seul code par entreprise ; activité principale déterminée par les effectifs (industrie) ou le chiffre d'affaires (commerce, services) ; « n'a pas de valeur juridique » ; indicateur, non correspondance automatique, pour la convention collective ; erreur à signaler à l'Insee ([Service-Public, vérifié le 21/01/2026](https://entreprendre.service-public.gouv.fr/vosdroits/F33050)).
- Format : cinq caractères, quatre chiffres européens et une lettre française ([Insee, 14/01/2026](https://www.insee.fr/fr/information/8727948)).
- NAF rév. 2 en vigueur jusqu'à fin 2026 ; NAF 2025 de référence pour les codes APE à compter du 01/01/2027 ; décret n° 2025-736 du 31/07/2025 ; table de correspondance publiée en janvier 2026 ([Insee, 12/02/2026](https://www.insee.fr/fr/information/8181066) ; [Insee, 30/07/2025](https://www.insee.fr/fr/information/2406147)). Le nouveau code ne crée ni droit ni obligation supplémentaire (Insee, 14/01/2026).

## Tranches d'effectif salarié (Sirene)

| Code | Effectif |
| --- | --- |
| NN | Non employeuse (unité légale) ou non employeur (établissement) |
| 00 | 0 salarié au 31/12, mais des salariés dans l'année |
| 01 | 1 ou 2 |
| 02 | 3 à 5 |
| 03 | 6 à 9 |
| 11 | 10 à 19 |
| 12 | 20 à 49 |
| 21 | 50 à 99 |
| 22 | 100 à 199 |
| 31 | 200 à 249 |
| 32 | 250 à 499 |
| 41 | 500 à 999 |
| 42 | 1 000 à 1 999 |
| 51 | 2 000 à 4 999 |
| 52 | 5 000 à 9 999 |
| 53 | 10 000 et plus |

Source : [Insee, description des listes Sirene, version du 01/12/2018](https://insee.fr/fr/statistiques/fichier/3711695/Description-liste-sirene-fr.pdf). Millésime : valeurs au 31/12/2024, diffusées depuis le 01/10/2026 ([data.gouv.fr, 05/11/2026](https://www.data.gouv.fr/datasets/base-sirene-des-entreprises-et-de-leurs-etablissements-siren-siret)). La règle exacte de l'année de validité affichée est ambiguë dans le document de 2018 : à vérifier.

## Catégories d'entreprise ([Insee, page sans date](https://www.insee.fr/fr/metadonnees/definition/c1057))

Décret n° 2008-1354 (article 51 de la loi de modernisation de l'économie), sur l'effectif, le chiffre d'affaires et le total de bilan du dernier exercice clos :
- microentreprise : moins de 10 personnes, chiffre d'affaires ou bilan de 2 M€ au plus ;
- PME : moins de 250 personnes, chiffre d'affaires de 50 M€ au plus ou bilan de 43 M€ au plus ;
- ETI : n'est pas une PME, moins de 5 000 personnes, chiffre d'affaires de 1 500 M€ au plus ou bilan de 2 000 M€ au plus ;
- grande entreprise : les autres.

## Sources gratuites

| Source | Ce qu'elle donne | Limite | Lien |
| --- | --- | --- | --- |
| Annuaire des entreprises | Listes d'établissements jusqu'à 200 000 ; critères lieu, activité, catégorie juridique, effectif, date de création ; mise à jour d'une liste de 500 SIREN ou SIRET | Données diffusibles seulement | [Insee, 17/10/2024](https://www.insee.fr/fr/information/3591226) |
| API Recherche d'entreprises | Recherche par texte, NAF, code postal, effectif | 7 appels par seconde ; non-diffusibles absentes | [data.gouv.fr](https://www.data.gouv.fr/dataservices/api-recherche-dentreprises) |
| Base Sirene (stock) | Unités légales, établissements, historiques, depuis 1973 ; mensuel ; Licence Ouverte 2.0 | Contient les cessées ; représentants légaux non diffusés ; statut « P » masqué | [data.gouv.fr, 05/11/2026](https://www.data.gouv.fr/datasets/base-sirene-des-entreprises-et-de-leurs-etablissements-siren-siret) |
| BODACC | A : ventes et cessions, immatriculations, créations, procédures collectives ; B : modifications, radiations ; C : dépôts des comptes ; 5 parutions par semaine | Annonces légales, pas un annuaire | [data.gouv.fr, 27/11/2026](https://www.data.gouv.fr/datasets/bodacc) |

## Diffusion et opposition

- Statut « P » : diffusion partielle à la suite d'une opposition ; personne physique : nom, prénoms, adresse dans la commune, géolocalisation masqués ; personne morale : adresse dans la commune et géolocalisation masquées (data.gouv.fr, 05/11/2026).
- R123-320 du Code de commerce ([version au 01/01/2023](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000046073548)) : oppositions portées à la connaissance des administrations et du public ; pour une personne physique opposée, seuls l'identifiant et la commune restent accessibles.
- A123-96 : interdiction pour les tiers d'utiliser à des fins de prospection les informations d'une personne physique qui l'a demandé ; tenir compte du statut le plus récent (cité par [data.gouv.fr, API Sirene dont unités à diffusion partielle](https://www.data.gouv.fr/dataservices/api-sirene-dont-unites-a-diffusion-partielle) ; texte de Légifrance non relu).

## Contacter (renvoi à `droit-de-contacter-fr` pour le cas par cas)

- Courriel B2B : intérêt légitime si l'objet est en rapport avec la profession ; information et opposition ; adresses génériques hors champ ([CNIL, 10/06/2026](https://www.cnil.fr/fr/la-prospection-commerciale-par-courrier-electronique-sms-mms-et-automate-dappel)). Personne physique : accord préalable, sauf exception client ([L34-5 CPCE, en vigueur depuis le 26/07/2020](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000042155961)).
- Téléphone B2B : intérêt légitime si lié à la profession, information, opposition, identification ([CNIL](https://www.cnil.fr/fr/prospection-commerciale-par-telephone-hors-automate-dappel-quelles-sont-les-regles)). Consommateur : consentement préalable depuis le 11/08/2026, contrat nul en cas de démarchage illicite ([L223-1 C. conso.](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000051830285)).
- Conservation : 3 ans à compter de la collecte ou du dernier contact venant du prospect ([CNIL, questions-réponses](https://www.cnil.fr/fr/questions-reponses-sur-les-referentiels-relatifs-la-gestion-des-activites-commerciales-et-des)).

## Bascule NAF 2025 dans Sirene ([data.gouv.fr, 02/12/2026](https://www.data.gouv.fr/datasets/base-sirene-des-entreprises-et-de-leurs-etablissements-siren-siret))

- Jusqu'à la bascule, les fichiers stock portent les deux codes : l'ancien et, dans `activitePrincipaleNAF25UniteLegale` et `activitePrincipaleNAF25Etablissement`, le futur.
- 31/12/2026 : fichiers de précaution (données au 30/12/2026). 01/01/2027 : derniers fichiers à double codification (données au 31/12/2026), déplacés sur une page dédiée et accessibles jusqu'au 31/03/2027 inclus, avec une table de passage.
- 05/01/2027 : API Sirene et nouveaux fichiers stock en NAF 2025 seule ; les deux variables provisoires disparaissent ; `activitePrincipale…` et `nomenclatureActivitePrincipale…` ne sont plus codées qu'en NAF 2025 pour les unités actives.
- Tables « NAF rév. 2 → NAF 2025 » et inverse, éditées en octobre 2026 ([Insee](https://www.insee.fr/fr/information/8181066)). Un code peut se répartir sur plusieurs : comparer les SIRET qui entrent et sortent de chaque filtre.

## Téléphone à un particulier : points souvent oubliés

- Preuve du consentement à la charge du professionnel ; professionnel qui a tiré profit de l'appel présumé responsable, sauf preuve qu'il n'en est pas à l'origine ; contrat nul ([L223-1](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000051830285)).
- Rappel demandé : 5 jours ouvrables, objet limité à la demande, justificatif numérique gardé trois ans. La CNIL l'énonce pour tout particulier ([page du 10/06/2026](https://www.cnil.fr/fr/prospection-commerciale-par-telephone-hors-automate-dappel-quelles-sont-les-regles)) ; [R223-4](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000054491448) l'écrit pour les produits du cinquième alinéa de L223-1. Dans le doute, faire aussi cocher la case d'accord.
- Amende administrative : 75 000 € au plus (personne physique), 375 000 € au plus (personne morale) ([L242-16, version en vigueur depuis le 26/07/2020](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000042155954) ; version ultérieure éventuelle à vérifier).

## Fichier acheté, salon, outil d'extraction

- L'acheteur est responsable de son propre usage : origine et date par champ, preuve de l'information, purge des oppositions, croisement avec sa liste repoussoir avant chaque import, information de chaque personne avec la source au premier contact et dans le mois.
- Décision CNIL du 05/12/2024 (240 000 €) : collecte de coordonnées que les personnes avaient limitées à leurs relations, conservation de 5 ans reconduite à chaque mise à jour, information commencée quatre ans après le lancement et en anglais, réponses aux demandes d'accès sans indiquer la source ; plaintes venues de personnes démarchées par les clients de l'outil ([CNIL, 19/12/2024](https://www.cnil.fr/fr/aspiration-de-donnees-sanction-de-240-000-euros-lencontre-de-la-societe-kaspr)).
