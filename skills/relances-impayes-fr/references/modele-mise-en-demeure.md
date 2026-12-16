# Projet de mise en demeure (à relire)

Lettre recommandée avec accusé de réception

Objet : mise en demeure de payer, facture [numéro]

Madame, Monsieur,

[Si des relances ont eu lieu : Malgré nos relances du [dates],] la facture [numéro] du
[date d'émission], échue le [date d'échéance], reste impayée pour [reste dû] EUR TTC.

Par la présente, nous vous mettons en demeure de régler la somme de [total réclamable] EUR,
détaillée ainsi : principal [reste dû] EUR ; [client professionnel : pénalités de retard
[pénalités] EUR au [date du calcul] et indemnité forfaitaire de 40 EUR] [client particulier :
intérêts au taux légal à compter de la réception de la présente], dans un délai de [8 ou 15]
jours à compter de sa réception.

À défaut, nous engagerons sans nouvel avis [la procédure choisie].

[Signature]

À la rédaction :

- Chaque montant vient de `penalites_retard`.
- Choisir la procédure selon les parties. Dans tous les cas : injonction de payer. Deux
  commerçants : aussi la procédure des créances commerciales incontestées, une fois vérifié
  qu'elle est ouverte. Au moins un non-commerçant et 5 000 EUR au plus, principal et intérêts :
  aussi la procédure simplifiée des petites créances, avec l'accord du client.
- Noter la date de réception : pour un particulier, elle fait courir les intérêts
  (`date_mise_en_demeure` de `penalites_retard`).
- La personne relit et décide de l'envoi.
