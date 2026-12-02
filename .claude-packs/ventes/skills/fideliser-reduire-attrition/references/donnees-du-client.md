# Partir des données que le client a réellement

Table des matières : 1. Reconnaître un client qui revient ; 2. Le fichier minimal ; 3. Contrôler la qualité ; 4. Découper ; 5. Calculer l'attrition ; 6. Exemple calculé.

## 1. Reconnaître un client qui revient

On ne mesure que ce que l'on peut relier à une personne. Demander à la personne comment elle reconnaît aujourd'hui un client, canal par canal :
- **Boutique en ligne avec compte** : l'identifiant du compte. Les commandes « invité » se relient par e-mail ou par téléphone.
- **Boutique en ligne sans compte, paiement à la livraison, vente par messagerie ou téléphone** : le numéro de téléphone, normalisé (indicatif, espaces, zéros). Sinon nom plus adresse, plus fragile.
- **Caisse en magasin** : carte de fidélité ou numéro demandé à l'encaissement. À défaut, ne suivre que les clients identifiés. La carte bancaire comme identifiant dépend du terminal et du droit local : à vérifier, ne pas la promettre.
- **Abonnement ou contrat** : numéro de contrat ou de client. Dire si l'on compte des contrats ou des personnes (une personne peut avoir deux contrats).
- **Compte en ligne ou application** : identifiant du compte ; exclure comptes d'essai et comptes en double.
Dire la **part des ventes identifiées** : si 40 % des ventes en magasin ont une carte, les chiffres valent pour ces 40 %, pas pour tous.

## 2. Le fichier minimal

Une ligne par commande ou par échéance : identifiant client, date, montant, canal d'arrivée, premier produit ou formule, statut (livré, refusé, remboursé, annulé). C'est un export de la plateforme, de la caisse ou du carnet de commandes, lu dans un tableur. Rien d'autre n'est requis pour commencer.

## 3. Contrôler la qualité

Doublons (même client sous deux identifiants), lignes sans identifiant (à compter), commandes refusées ou remboursées (à exclure du retour), achats cadeaux (le destinataire n'est pas le client), dates mal saisies. Annoncer ces limites avant le premier chiffre.

## 4. Découper

1. **Cohorte** : mois de première commande (ou d'inscription).
2. **Canal d'arrivée** : réseaux sociaux, recherche, bouche à oreille, magasin, appel entrant, partenaire.
3. Puis, un à la fois : premier produit, ville ou zone, mode de paiement, offre d'entrée.
Comparer sur la **même fenêtre pour toutes les cohortes** (par exemple « a recommandé dans les 90 jours suivant la première commande »). Ne pas comparer le total « a déjà recommandé » de cohortes d'âges différents, ni une cohorte récente dont la fenêtre n'est pas écoulée.
Une cohorte ou un canal de quelques dizaines de clients donne une indication : le dire, ne pas conclure.

## 5. Calculer l'attrition

- **Avec contrat** : partis dans la période / présents au début. Par cohorte : part encore présente au mois 1, 3, 6, 12.
- **Sans contrat** : il n'y a pas de départ à observer. Calculer, sur ses clients qui ont recommandé au moins une fois, le délai entre première et deuxième commande. Lire sa distribution (médiane, et délai en dessous duquel presque tous sont déjà revenus). Définir « client perdu » = sans achat depuis un délai pris dans cette distribution, le garder pour toutes les cohortes, et dire que le choix est une convention. Taux de réachat = clients revenus dans la fenêtre / clients de la cohorte.
- Toujours donner clients **et** revenu (part du chiffre d'affaires venant des clients qui reviennent).
- Aucune comparaison à un taux « normal » : comparer aux cohortes précédentes et entre canaux de la personne.

## 6. Exemple calculé

Boutique fictive, premier trimestre : 300 nouveaux clients identifiés par téléphone. Fenêtre : retour dans les 180 jours.
- Réseaux sociaux : 180 clients, 36 reviennent : 36 / 180 = **20 %**.
- Bouche à oreille et recherche : 120 clients, 54 reviennent : 54 / 120 = **45 %**.
- Total : 36 + 54 = 90 sur 180 + 120 = 300 : 90 / 300 = **30 %**. Le 30 % cache un écart de 25 points entre canaux.
- Revenu : premier panier 40, panier moyen d'un client qui revient 55 par commande, 1,6 commande de retour en moyenne chez ceux qui reviennent. Revenu de retour = 90 x 1,6 x 55 = **7 920** ; revenu de première commande = 300 x 40 = **12 000** ; part du revenu venant du retour = 7 920 / (12 000 + 7 920) = 7 920 / 19 920 = **39,8 %**.
- Lecture : l'écart se lit comme une hypothèse (le canal attire des clients qui reviennent moins), pas comme un fait. Test : comparer à la saison suivante, les deux canaux, à produit d'entrée égal.
- Si la part des ventes identifiées est de 70 %, ces résultats valent pour ces 70 % seulement.
