# Méthode : contrôle d'une facture avant envoi ou paiement

Source de la structure : la fiche F31808 d'Entreprendre Service-Public (mentions
obligatoires) et l'article 242 nonies A de l'annexe II du CGI, qui classent les mentions
en générales, conditionnelles et propres aux sociétés. La méthode est la nôtre : elle
suit cet ordre pour que les corrections viennent avant les questions.

1. **Situer la facture.** Émise ou reçue ; client professionnel ou particulier ; vendeur
   société ou entrepreneur individuel ; franchise en base ou non ; TVA autoliquidée ou non ;
   date d'émission (avant ou après l'entrée de l'émetteur dans la facture électronique).
   Ce qu'on ignore, on le laisse inconnu : l'outil le dira.
2. **Faire passer `facture_verifier`.** Il rend ce qui est absent ou invalide, les écarts
   de calcul et les faits à confirmer.
3. **Corriger d'abord.** Une mention absente, un numéro invalide, un écart de calcul.
   Pour une facture déjà envoyée : avoir ou facture rectificative, jamais de retouche.
4. **Confirmer ensuite.** Poser seulement les questions de `manquant` qui changent le
   verdict ; les autres peuvent attendre.
5. **Relire ce que l'outil ne contrôle pas** : taux applicable à l'opération, continuité
   de la numérotation, régimes particuliers.

Approche concurrente : la **revue par l'expert-comptable à la clôture**, qui contrôle
l'ensemble des écritures plutôt que chaque facture. Elle attrape les erreurs de TVA
systématiques mais trop tard pour corriger une facture avant envoi. Les deux se complètent.

Aucune promesse de résultat : la méthode réduit les oublis, elle ne remplace pas la
responsabilité de l'émetteur.
