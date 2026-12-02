# Méthode : les trois scénarios et le balayage

Méthode proposée, jamais imposée. Elle convient à un dirigeant dont la société dégage déjà un résultat et qui veut voir
l'effet de chaque répartition sur le net, l'impôt sur les sociétés et les prélèvements.

## Les étapes

1. **Fixer l'enveloppe et le statut.** Forme juridique, statut du gérant de SARL, résultat annuel avant rémunération et avant
   impôt sur les sociétés. Poser en début de réponse les hypothèses prises faute d'information.
2. **Appeler le calcul.** Trois scénarios sur la même enveloppe : tout en salaire, tout en dividendes, mixte (une part de salaire
   au choix de la personne, la moitié par défaut). Le calcul rend aussi un balayage de 0 à 100 % de salaire par pas de 10 %.
3. **Lire dans l'ordre.** D'abord le net après impôt sur le revenu de chaque scénario ; ensuite le coût pour la société ;
   puis l'impôt sur les sociétés économisé et les cotisations ; enfin, pour un gérant majoritaire, la part des dividendes
   soumise à cotisations.
4. **Repérer les effets qui bougent.** La flat tax contre le barème (l'option est globale pour le foyer ; avec la CSG déductible le barème ne gagne en général que sous environ 24 % de tranche marginale, dividende compris), les tranches du
   plafond de la Sécurité sociale, le taux réduit d'impôt sur les sociétés qui s'arrête à 42 500 € de bénéfice, le seuil de
   10 % du capital. Un point du balayage qui saute d'un pas à l'autre s'explique par l'un d'eux.
5. **Ne pas prendre le meilleur point pour une recommandation.** Le point le plus haut du balayage est le plus haut net
   après impôt, pas le meilleur choix : il ne tient compte ni de la retraite ni de la prévoyance ni de la trésorerie.
6. **Passer en revue ce qui n'est pas dans le chiffre.** Retraite (trimestres, montant), prévoyance et mutuelle, chômage
   (aucun droit pour un président ou un gérant majoritaire), aides de début d'activité, cotisations propres à l'entreprise,
   décote et plafonnement du quotient familial de l'impôt sur le revenu.
7. **Conclure avec les hypothèses et le statut de la source.** Dire que les taux de 2026 sont appliqués, que le barème de
   l'impôt sur le revenu est celui des revenus de 2025. Reprendre l’état de la réponse indiqué par l’outil
   (`en_clair.fraicheur`).

## Cas du gérant majoritaire

Si la question ne dit pas que le gérant de SARL est majoritaire, ne pas le supposer : chiffrer les deux cas (sans cotisations s'il est minoritaire ou égalitaire, avec seuil de 10 % s'il est majoritaire), dire que tout dépend de ce fait et le demander en tête de réponse. L'impôt de 12,8 % de la flat tax porte sur tout le dividende brut dans les deux cas ; seuls les prélèvements sociaux de 18,6 % ne portent que sur la fraction non soumise aux cotisations.

Le taux officiel de cotisations du gérant n'est pas relevé. Demander le taux (simulateur de l'Urssaf, expert-comptable) et sa
base (sur la rémunération nette ou sur l'assiette). Sans taux, l'outil NE chiffre PAS : ni net ni coût du salaire, la question décisive est posée (un ordre de grandeur
autour de 40 à 45 % du net selon les sources secondaires, à vérifier, est dit en clair sans être appliqué à un montant ; ne jamais en
tirer un net mensuel). Avec le taux de la personne, le calcul se fait. Le même taux sur
l'assiette est appliqué à la part des dividendes au-delà de 10 % du capital, des primes et des comptes courants du foyer, ce
qui est une approximation à dire.

## Quand la personne donne un objectif plutôt qu'une enveloppe

- **Un salaire voulu** : en brut ou en coût total pour la société.
- **Des dividendes voulus** : bruts ou nets avant impôt sur le revenu ; l'outil rend l'enveloppe nécessaire, avec l'impôt sur les sociétés, la réserve légale et, pour
  un gérant majoritaire, la part soumise à cotisations.
- **Une augmentation de capital** : elle déplace le seuil de 10 % (gain annuel à dividendes
  constants) et elle fait monter la réserve légale (moins de dividendes distribués à enveloppe constante). Ces deux effets se
  lisent séparément : comparer « avant » et « après » à enveloppe constante mélange les deux et fausse le gain. Sans dividendes
  visés ni enveloppe, poser la question au lieu de chiffrer.

## Limites

Un exercice de douze mois, tout le bénéfice distribué dans le scénario dividendes, pas de pertes antérieures, pas de réserves
statutaires. Pour le distribuable exact : fiche `affectation-resultat-dividendes-fr`.
