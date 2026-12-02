# Test écrit d'avance avant de dépenser

Tout conseil se termine par ce test, rempli avec les chiffres du dirigeant, avant le bail, l'embauche ou l'achat.

1. **Hypothèse** : « sur tel segment, tel nombre de personnes ou d'entreprises paieront tel montant avant telle date ».
2. **Geste observable** : un paiement ou un acompte, une précommande, un contrat signé, une réservation ferme ; jamais « ils ont dit qu'ils viendraient ». Selon l'activité :
   - **commerce** : ventes d'un stand ou d'une boutique éphémère dans la zone, ou précommandes payées ; mesure en tickets payés par jour, comparés aux tickets par jour qu'exige le point mort ;
   - **prestation** : rendez-vous réservés avec acompte ou contrats signés dans la zone visée, comparés aux heures nécessaires ;
   - **logiciel, agence** : essai payant, précommande ou lettre d'engagement avec acompte, compté en comptes (entreprises qui signent), pas en utilisateurs.
3. **Mesure** : nombre de gestes payants k sur n personnes contactées dans le segment visé, relevé au fil de l'eau dans un tableau.
4. **Durée** : fixée avant, au moins un cycle d'achat normal du segment (une saison si la demande est saisonnière).
5. **Taux nécessaire t** = clients nécessaires au point mort (ou au calcul à l'envers) / population atteignable du segment. Le seuil vient de là, pas d'un repère. Si t dépasse 100 %, aucun test ne sauve le projet sous ces hypothèses : changer de zone, de segment ou de coûts avant de tester.
6. **Les trois issues, écrites avant** :
   - **continuer** si la borne basse de Wilson sur k/n est au moins égale à t ;
   - **arrêter** si la borne haute est au plus égale à t (avec zéro succès : n au moins égal à 3/t) ;
   - **second tour** sinon, en ne changeant qu'une variable (le segment, ou le message, ou le prix), avec le nombre de contacts pour lequel le même taux observé donnerait une borne basse au moins égale à t, et davantage si le taux baisse.

Exemples : t = 5 %, 60 contacts, 0 paiement : arrêt (3/60 = 5 %). 5 paiements sur 50 : 4,3 à 21,4 %, la borne basse est sous 5 % et la borne haute au-dessus : second tour d'au moins 80 contacts (8 sur 80 donnerait 5,15 % à 18,5 %). Atelier de vélos : 39 entreprises nécessaires pour 15 comptées, t dépasse 100 % : avant tout test, recompter les entreprises à flotte à portée de l'atelier.

Le test ne dit pas que le marché est « validé » : il dit si le taux nécessaire est atteint, avec l'incertitude dite.
