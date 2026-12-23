# Méthode : tarification par la valeur perçue

Approche décrite par **Hermann Simon**, économiste et cofondateur du cabinet Simon-Kucher &
Partners, dans *Confessions of the Pricing Man* (2015) et *Price Management* (avec Martin Fassnacht,
2019). Paraphrasée ici d'après un
[entretien de Simon](https://hermannsimon.com/wp-content/uploads/2017/02/Leadership_issue45_Interview.pdf)
et le [résumé du chapitre 3 de Price Management](https://ideas.repec.org/h/spr/sprchp/978-3-319-99456-7_3.html),
lus le 22/12/2026 ; les livres eux-mêmes n'ont pas été ouverts. Les étapes sont une adaptation de la fiche.

## Principe

Le prix se fixe d'après ce que le client est prêt à payer pour la valeur qu'il perçoit, pas
d'après le seul coût de revient. Pour Simon, l'erreur la plus répandue est de
partir du coût et d'ajouter une marge standard : elle oublie la valeur pour le client. Elle ignore aussi que deux clients peuvent avoir une disposition
à payer très différente pour la même offre, et qu'un prix fixé sur le coût laisse souvent de la
valeur sur la table (le client aurait payé plus) ou, à l'inverse, écarte des clients pour qui le
prix dépasse la valeur perçue.

## Étapes (adaptées à une TPE)

1. **Identifier la valeur perçue par segment de clients** : ce que résout l'offre pour ce client
   précis (gain de temps, économie, statut, tranquillité), pas seulement ses caractéristiques
   techniques.
2. **Mesurer la disposition à payer** avant de fixer le prix, par l'échange direct avec des clients
   ou des devis tests, plutôt que de la déduire du coût.
3. **Segmenter** : des clients différents peuvent payer des prix différents pour une valeur perçue
   différente (offres, options, versions).
4. **Vérifier avec `prix_marge_calculer`** que le prix envisagé couvre au moins le coût et la marge
   plancher : la valeur perçue fixe un plafond défendable, l'outil vérifie le plancher.

## Limite assumée

Fonctionne bien quand l'offre est différenciée et le client identifiable (mesurer sa valeur perçue
est possible). Pour une offre standard, peu différenciée, face à une concurrence sur catalogue,
la disposition à payer converge vers le prix du marché : la méthode du coût de revient majoré
(`methode-cout-majore`) reste alors un point de départ plus rapide, complété par un contrôle de
marge plancher.
