---
name: remuneration-dirigeant-fr
description: "Combien me verser en salaire et en dividendes. Méthode professionnelle française, avec ses pièges et ses questions à poser. À utiliser quand : Un créateur ou un dirigeant se demande s'il doit se payer un salaire, des dividendes, ou les deux ; Savoir combien coûte un salaire à la société et combien il en reste net, avant puis après impôt ; Comparer, pour des dividendes, l'impôt forfaitaire (la flat tax) et le barème de l'impôt sur le revenu."
license: CC-BY-4.0
---

> **Version gratuite : règles datées entre le 29/11/2026 et le 22/12/2026.** Les règles changent (SMIC, TVA, seuils…). Avec un compte OriginSkill, même gratuit, votre assistant reçoit la règle à jour, avec sa source et sa date.

# Combien me verser en salaire et en dividendes

Une seule question : sur ce que la société gagne, combien mettre en salaire, combien en dividendes, et
combien il reste vraiment dans la poche du dirigeant. Tout part de quelques faits : le statut du dirigeant,
ce que la société peut y consacrer, le capital, la situation fiscale du foyer. Le calcul se fait ; le
choix, lui, pèse aussi la retraite, la protection et la trésorerie, et il reste à la personne.

## Quand l'utiliser

- Un créateur ou un dirigeant se demande s'il doit se payer un salaire, des dividendes, ou les deux.
- Savoir combien coûte un salaire à la société et combien il en reste net, avant puis après impôt.
- Comparer, pour des dividendes, l'impôt forfaitaire (la flat tax) et le barème de l'impôt sur le revenu.
- Comprendre pourquoi, en EURL ou en SARL, des dividendes au-delà de 10 % du capital supportent des
  cotisations alors qu'en SASU ils n'en supportent pas.
- Chiffrer l'économie d'impôt sur les sociétés qu'apporte une rémunération.
- Répondre à une question précise : « je peux tout prendre en dividendes ? », « quel salaire minimum pour
  ma retraite ? », « mon capital de 1 € pose-t-il un problème ? ».

Quand **ne pas** l'utiliser : une société à l'impôt sur le revenu, une entreprise individuelle ou une micro-entreprise ;
une SA, une SCI, une société d'exercice libéral ; le calcul détaillé des dividendes distribuables et du calendrier
de leur déclaration (fiche `affectation-resultat-dividendes-fr`) ; la décision en assemblée (fiche
`pv-decisions-associes-fr`) ; le conseil patrimonial (épargne retraite, assurance vie). Orienter en le disant.

Pour les échéances de l'entreprise, préférer `calendrier-obligations-fr`.

## Les faits qui décident

Sept faits décident du résultat, auxquels s'ajoute ce que la personne veut précisément (voir plus bas). Les connaître, sinon donner la comparaison pour ce que l'on sait, avec les
hypothèses dites, et poser en fin de réponse la question de ce qui manque.

- **La forme et le statut du dirigeant.** SAS, SASU : le président est assimilé salarié. EURL : le gérant associé
  unique est travailleur indépendant. SARL : tout dépend d'un total, **les parts de tous les gérants ensemble**
  ([Code de la sécurité sociale, art. L311-3, 11°](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000051284232), lu le 29/11/2026 ; la
  [version applicable au 01/01/2027](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000053151645) garde le même 11°). Les gérants relèvent du régime général (assimilés
  salariés, « minoritaires ou égalitaires ») « à condition que lesdits gérants ne possèdent pas ensemble plus de la
  moitié du capital social » ; au-delà de la moitié, ils sont travailleurs indépendants (« majoritaires »), même si
  aucun ne dépasse la moitié à lui seul : deux cogérants à 50 % chacun ont ensemble 100 % et sont tous deux
  travailleurs indépendants. La règle vaut aussi pour un cogérant non associé dans une gérance majoritaire ([Cour de cassation, 31 mai 2018, n° 17-17.518](https://www.legifrance.gouv.fr/juri/id/JURITEXT000037042970), lu le 04/12/2026). Comptent comme parts d'un gérant celles que détiennent, en pleine propriété ou en
  usufruit, son conjoint, son partenaire de PACS et ses enfants mineurs non émancipés. Demander donc les parts de chaque
  gérant et de ce cercle ; l'entrée `gerant_majoritaire` de l'outil se renseigne avec ce total. Si la question ne dit pas si le gérant est
  majoritaire, **ne pas le supposer** : dire en tête de réponse que tout dépend de ce fait, chiffrer les deux cas (dividendes
  sans cotisations pour le minoritaire ou l'égalitaire ; au-delà du seuil de 10 % pour le majoritaire), poser la question,
  et ne tirer aucune conclusion ferme avant la réponse. Le nombre d'associés ne tranche pas : avec trois associés, un gérant peut
  détenir plus de la moitié des parts ; ne jamais écrire « probablement pas majoritaire ».
- **L'enveloppe** : le résultat annuel de la société avant rémunération du dirigeant et avant impôt sur les sociétés.
  Ce n'est pas la trésorerie disponible.
- **Le capital social** (et, pour le gérant majoritaire, les primes d'émission et le solde moyen des comptes courants
  du foyer) : il fixe la réserve légale et le seuil de 10 %. Pour ce seuil, le texte compte le capital et les primes
  **détenus par le dirigeant et son foyer** (sa quote-part, pas le capital entier) et les comptes courants du foyer
  (Code de la sécurité sociale, art. L136-3, II, 2°) : avec 70 % des parts, 70 % du capital entre dans la base.
- **La part des dividendes du foyer** : 100 % pour un associé unique, moins s'il y a d'autres associés.
- **Le foyer fiscal** : nombre de parts, autres revenus imposables, et tranche marginale d'imposition (dividende
  compris) : sans elle, la comparaison flat tax ou barème reste conditionnelle.
- **Les autres associés** : leur nature (personnes physiques, sociétés, fonds) décide du taux réduit d'impôt sur les
  sociétés ; leur part décide de ce qui revient au dirigeant.
- **Le taux de cotisations du gérant majoritaire** : aucun taux global officiel ici (quatre postes seulement, dans les repères datés) ; à lire sur le simulateur de
  l'Urssaf ou chez l'expert-comptable, en demandant sur quelle base il est exprimé. À défaut, l'outil ne chiffre ni le net ni le coût du salaire : il pose la question et cite l'ordre de
  grandeur d'environ 45 % de la rémunération nette (sources secondaires non officielles) sans l'appliquer.
- **Ce que la personne veut précisément** : un salaire (en brut, ou en coût total pour la société), des dividendes (bruts ou
  nets avant impôt sur le revenu), une augmentation de capital envisagée. Les poser comme entrées plutôt que de bricoler
  l'enveloppe à la main.
- **Les cotisations propres à l'entreprise** : taux d'accident du travail, versement mobilité de la commune,
  prévoyance et mutuelle obligatoires.

**Faits de la mémoire d'entreprise consommables** (clés fermées de la mémoire ; un fait donné dans la conversation prime
toujours sur la mémoire, et un fait pris en mémoire
se cite avec sa date ; ne demander confirmation que pour une déduction, une contradiction ou une pièce ancienne) :

| Fait mémoire | Ce qu'il change ici |
| --- | --- |
| `forme_juridique` | SAS, SASU, SARL, EURL : statut du dirigeant ; SA, SCI, EI, autre : hors de l'outil |
| `impot` | `is` : traité ; `ir` : hors champ, dit |
| `associe_unique` | `personne_physique_dirigeant` : le dirigeant reçoit tous les dividendes (part de 100 %) ; `non` : poser sa part ; `personne_morale` ou `personne_physique_non_dirigeant` : le dirigeant n'est pas l'associé, hors de l'hypothèse, le dire |
| `effectif` | moins de 50 salariés : hypothèse de la contribution au logement à 0,10 % ; le dire sinon |
| `date_cloture_exercice` | les dividendes se mettent en paiement au plus tard neuf mois après la clôture (fiche `affectation-resultat-dividendes-fr`) |
| `denomination`, `siren` | nommer et retrouver le dossier |

Les autres faits de la mémoire (régime de TVA, convention collective, activité, cible) ne servent pas ici. Ne sont
pas en mémoire et se demandent à chaque fois : l'enveloppe, le capital, le statut du gérant de SARL, le foyer, le
taux de cotisations du gérant majoritaire.

## Connaissances du métier

**La réponse courte.** Un dirigeant à l'impôt sur les sociétés a deux robinets. Le **salaire** est une charge : il
réduit le bénéfice, donc l'impôt sur les sociétés, mais il supporte des cotisations et l'impôt sur le revenu au barème.
Les **dividendes** se prennent sur le bénéfice après impôt sur les sociétés, sans déduction : ils supportent la flat
tax ou le barème, pas de cotisations pour un président de SAS ou de SASU, des cotisations pour un gérant majoritaire
au-delà de 10 % du capital. Aucun des deux n'est meilleur dans l'absolu : tout dépend de l'enveloppe, du statut et du
foyer, et le net d'aujourd'hui ne dit rien de la retraite ni de la protection de demain.

**Deux statuts, deux mécaniques.**

- *Président de SAS ou de SASU* : assimilé salarié, au régime général, avec des cotisations patronales et salariales
  comme un salarié cadre, mais sans assurance chômage (donc sans droit au chômage) et sans la réduction générale de
  cotisations. Ses dividendes ne supportent jamais de cotisations sociales, même s'il détient tout le capital.
- *Gérant majoritaire de SARL ou gérant associé unique d'EURL* : travailleur indépendant. Ses cotisations se calculent
  sur sa rémunération, selon des taux en réforme en 2026 (assiette unique, nouveaux taux appliqués à la régularisation de
  2025) : les taux officiels par poste ne sont pas relevés ici, seul un ordre de grandeur indicatif non officiel est cité (jamais appliqué à un montant). Le
  libellé suit la forme : *président assimilé salarié* en SAS ou SASU, *gérant majoritaire (travailleur indépendant)* en
  EURL ou en SARL majoritaire, *gérant assimilé salarié* en SARL minoritaire ou égalitaire : jamais « président » pour un
  gérant. La part de ses dividendes qui dépasse 10 % du capital social, des primes
  d'émission et des comptes courants détenus par lui et son foyer supporte ces cotisations, à la place des prélèvements
  sociaux sur le capital. Avec un capital de 1 000 €, presque tous les dividendes dépassent le seuil.

**Ce que le calcul apporte que le texte seul ne donne pas.** Le salaire le plus élevé n'est pas le plus cher : les
cotisations se calculent par tranches (jusqu'au plafond de la Sécurité sociale, puis au-delà) et le brut qui coûte
100 000 € à la société n'est pas 100 000 €. L'économie d'impôt sur les sociétés dépend du taux réduit (15 % sur les
premiers 42 500 €). La flat tax ou le barème change selon le revenu du foyer : le barème gagne parfois même avec une
tranche à 30 %, parce que seule une partie des dividendes y est imposée. Sur une enveloppe, ces effets se croisent ; le
balayage de 0 à 100 % de salaire les rend visibles.

**Ordre des calculs pour des dividendes** (à suivre avant d'écrire un chiffre) :

0. Répondre d'abord à la question posée (voir le contrat de réponse, règle 5) ; les étapes suivantes chiffrent, elles ne
   remplacent pas la réponse.
1. Statut du dirigeant et part qu'il détient (si inconnue, la demander ou chiffrer plusieurs cas, sans la supposer).
2. Impôt sur les sociétés, **calculé sur le bénéfice après coût du salaire** (enveloppe moins coût total du salaire pour la
   société, jamais sur l'enveloppe entière quand il y a un salaire) : 15 % sur les 42 500 premiers euros seulement si **toutes** les conditions sont réunies (chiffre
   d'affaires de 10 M€ au plus, capital entièrement libéré, détenu à 75 % au moins par des personnes physiques, directement ou
   par des sociétés elles-mêmes détenues à 75 % par des personnes physiques) ; la participation des sociétés de
   capital-risque, fonds communs de placement à risques, fonds professionnels de capital investissement, sociétés de
   développement régional et sociétés financières d'innovation, sans lien de dépendance, n'est pas comptée pour ce 75 %
   (Code général des impôts, art. 219, I, b) : si le capital compte une société ou un fonds, demander sa forme avant de
   conclure, au lieu de refuser le taux réduit. Le plafond de 42 500 € s'apprécie par période de douze mois. Une condition
   que la question ne dit pas (capital libéré, par exemple) se pose en hypothèse dite. Un salaire n'est déductible que s'il
   correspond à un travail effectif et n'est pas excessif eu égard au service rendu (Code général des impôts, art. 39, 1-1°) :
   à dire quand on recommande un montant.
3. Réserve légale, bénéfice distribuable et approbation des comptes (fiche `affectation-resultat-dividendes-fr`).
4. Part des dividendes qui revient au dirigeant : le dividende total à distribuer est le dividende voulu divisé par sa part.
   Chaîne de contrôle d'un scénario avec salaire : enveloppe − coût du salaire = bénéfice ; bénéfice − impôt sur les sociétés
   − réserve légale = dividendes distribuables ; refaire cette soustraction avant d'écrire le net, un salaire plus bas ne
   donne pas « plus de dividendes » d'autant, car l'impôt sur les sociétés monte. Au taux réduit et au-dessus de
   42 500 €, l'impôt sur les sociétés vaut 6 375 € + 25 % × (bénéfice − 42 500 €). Bouclage de chaque scénario avant de
   l'écrire : coût du salaire + impôt sur les sociétés + dotation à la réserve + dividendes = enveloppe. Un scénario qui
   ne boucle pas ne s'écrit pas. Mini-exemple (taux réduit, capital de 1 000 €, donc 100 € de réserve légale) : enveloppe
   60 000 €, coût du salaire 12 000 € ; bénéfice 48 000 € ; impôt sur les sociétés 6 375 + 25 % × 5 500 = 7 750 € ;
   dividendes 48 000 − 7 750 − 100 = 40 150 € ; bouclage 12 000 + 7 750 + 100 + 40 150 = 60 000 €. Sans salaire :
   impôt 10 750 €, dividendes 49 150 € ; les 12 000 € de salaire ôtent donc 9 000 € de dividendes, pas 12 000 €.
5. Cotisations : aucune pour un président de SAS ou de SASU ; pour le gérant majoritaire, seule la fraction qui dépasse
   10 % de la base ci-dessus. L'assiette des cotisations du travailleur indépendant (rémunération et fraction de dividendes
   au-delà du seuil) subit un abattement de 26 % (Code de la sécurité sociale, art. L136-3, III, borné par un plancher et un
   plafond fixés par décret) : le dire pour toute EURL ou SARL majoritaire, même si l'effet sur le taux n'est pas relevé.
6. Impôt sur le revenu : l'impôt de 12,8 % de la flat tax porte sur **tout** le dividende brut, y compris la fraction qui
   supporte des cotisations (Code général des impôts, art. 117 quater, I : revenus « retenus pour leur montant brut »). Seuls
   les 18,6 % de prélèvements sociaux ne portent que sur la fraction non soumise aux cotisations.
7. Option pour le barème : à comparer sur le foyer entier. Avec l'abattement de 40 % et les 6,8 points de CSG déductibles,
   le barème coûte 0,6 × t − 0,068 × t = 0,532 × t du dividende brut (t, la tranche marginale dividende compris) contre
   0,128 pour l'impôt de la flat tax : il gagne tant que t reste sous 12,8 / 53,2 soit environ 24 %, donc à 0 % et 11 %, pas
   à 30 % sauf dividende à cheval sur deux tranches ; les prélèvements sociaux sont les mêmes des deux côtés. Un seuil
   « autour de 21 % » (12,8 / 0,6) oublierait la CSG déductible. Décote et quotient familial non calculés.
   Pour chiffrer le barème, poser dans l'ordre : dividende brut D ; prélèvements sociaux 18,6 % × D ; revenu imposable
   0,6 × D − 0,068 × D = 0,532 × D ; impôt = 0,532 × D × t ; net = D − prélèvements sociaux − impôt. Repère pour
   1 000 € de dividende brut, à multiplier ensuite : prélèvements sociaux 186 € ; flat tax : 128 € d'impôt, net 686 € ;
   barème à 11 % : 58,52 € d'impôt, net 755,48 € ; avec une tranche à 30 % : 159,60 € d'impôt, net 654,40 €, donc moins
   que les 686 € du forfaitaire. Relire chaque net : il doit aller dans le sens de la conclusion écrite à côté.
8. Acompte de 12,8 % et calendrier de paiement (tableau des échéances ci-dessous).

**Prendre de l'argent dans la société avant l'approbation des comptes** (« j'ai besoin de cette somme maintenant »).
Le solde du compte ne dit rien : passer ces voies une par une, avec leur condition (textes lus le 29/11/2026).

- **Bénéfice de l'exercice en cours** : seulement par un acompte sur dividendes, sur un bilan certifié par un commissaire
  aux comptes, calculé « compte tenu du report bénéficiaire » ([C. com., art. L232-12](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006229031)).
- **Report à nouveau** (bénéfice passé non distribué) : seule l'assemblée qui approuve les comptes de l'exercice dont le
  bénéfice distribuable l'inclut peut décider de le distribuer. Une assemblée tenue en cours d'année, qui n'approuve pas
  ces comptes, prend une décision annulable ([Cour de cassation, chambre commerciale, 12 février 2025,
  n° 23-11.410](https://www.legifrance.gouv.fr/juri/id/JURITEXT000051243647), point 16, publié au bulletin). Avant l'approbation, la voie qui tient compte de ce report est
  l'acompte ci-dessus.
- **Réserves dont l'assemblée a la disposition** : elle peut en décider la distribution en nommant les postes prélevés ;
  rien si les capitaux propres sont ou deviendraient inférieurs au capital augmenté des réserves non distribuables
  ([C. com., art. L232-11](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006229026) ; le même article fait prélever les dividendes par priorité sur le
  bénéfice distribuable de l'exercice).
- **Compte courant d'associé** : si la société doit de l'argent à la personne, elle lui rembourse un prêt, pas un
  dividende, aux conditions des statuts ou de la convention
  ([Service-Public, F32966](https://entreprendre.service-public.gouv.fr/vosdroits/F32966)).
- **Rémunération** : décidée selon les statuts, avec ses cotisations.
- **Interdit, à peine de nullité** : emprunter à la société ou s'y mettre à découvert, pour les gérants et associés
  personnes physiques d'une SARL ([L223-21](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006223124)) comme pour le président et les dirigeants d'une SAS
  ([L227-12](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006227093), qui renvoie à [L225-43](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000020465599)) ; conjoint, ascendants et
  descendants compris.
- **Dépense qui est celle de la société** (local, matériel) : elle la paie elle-même, aucun dividende n'est nécessaire.
  Une dépense personnelle du dirigeant payée par la société reste interdite : user de mauvaise foi des biens de la
  société, contre son intérêt, à des fins personnelles est un délit pour le gérant de SARL
  ([C. com., art. L241-3, 4°](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000028312103)) comme pour le président et les dirigeants de SAS
  ([L242-6, 3°](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000028312097), applicable par [L244-1](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000048539531)).

**Exemple chiffré** (taux de 2026, relevé du 30/09/2026, sans les cotisations propres à l'entreprise). SASU, 100 000 €
avant rémunération et impôt sur les sociétés, capital de 1 000 €, célibataire, taux réduit d'impôt sur les sociétés :

| Scénario | Sortie de la société | Net avant impôt sur le revenu | Net après impôt sur le revenu |
| --- | --- | --- | --- |
| Tout en salaire | brut de 73 801,50 € + 26 198,50 € de cotisations patronales | 58 624,08 € | 49 123,84 € |
| Tout en dividendes | 20 750 € d'impôt sur les sociétés, 100 € de réserve légale, 79 150 € distribués | 64 428,10 € | 58 691,77 € (barème retenu) |
| Moitié-moitié | 50 000 € de coût de salaire, 8 250 € d'impôt sur les sociétés | 63 152,19 € | 56 097,11 € |

Sur ces seuls chiffres les dividendes laissent plus de net. Mais le salaire ouvre des droits (retraite, protection) que
les dividendes n'ouvrent pas, et les cotisations patronales non comptées (accident du travail, versement mobilité,
prévoyance) baissent encore le net du salaire. Un exemple n'est pas une règle : les chiffres changent avec l'enveloppe.

**Repères datés** (pages ouvertes et relues une par une le 22/12/2026, sauf autre date dans la ligne) :

| Repère | Valeur | Source |
| --- | --- | --- |
| Flat tax (PFU) sur les dividendes | 31,4 % = 12,8 % d'impôt + 18,6 % de prélèvements sociaux, pour les dividendes payés depuis le 01/01/2026 (30 % = 12,8 % + 17,2 % pour un versement de 2025 dont les prélèvements ont été retenus au versement ; 18,6 % sinon, sur la déclaration) ; le taux dépend de la date de mise en paiement | Service-Public Entreprendre (actualité A18796) ; impots.gouv.fr, « Les revenus mobiliers » (relu le 13/07/2026) |
| CSG sur les revenus du capital | 10,6 % depuis le 01/01/2026 (9,2 % avant), loi de financement de la Sécurité sociale pour 2026, art. 12 ; la CSG sur les salaires reste à 9,2 % | [Code de la sécurité sociale, art. L136-8, I](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000054336623) (version du 27/06/2026) |
| Option pour le barème | abattement de 40 % sur les dividendes, 6,8 points de CSG déductibles du revenu imposable de l'année de leur paiement ; option globale pour tous les revenus du capital du foyer (case 2OP de la déclaration, faite après le paiement) ; **plus irrévocable à compter de 2026** (impots.gouv.fr : « À compter de 2026, le caractère irrévocable de cette option a été supprimé » ; l'article 200 A, 2 du Code général des impôts disait « option expresse et irrévocable » [jusqu'au 20/02/2026](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000042909847), il dit « option expresse » [depuis le 21/02/2026](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000053546896), exercée au plus tard à la date limite de déclaration : deux versions lues le 29/11/2026, le point est établi) | [impots.gouv.fr, « Les revenus mobiliers »](https://www.impots.gouv.fr/particulier/les-revenus-mobiliers) (relu le 29/11/2026) ; Code général des impôts, art. 154 quinquies, II et art. 200 A, 2 (Légifrance, lus le 29/11/2026) |
| Acompte de 12,8 % sur les dividendes | prélevé par la société à chaque versement sur le dividende brut (en plus des prélèvements sociaux), puis imputé sur l'impôt de l'année ou restitué ; **dispense possible** si le revenu fiscal de référence de l'avant-dernière année est inférieur à 50 000 € (célibataire, divorcé, veuf) ou 75 000 € (imposition commune), sur attestation sur l'honneur remise à la société **avant le 30 novembre de l'année précédant le paiement** | Code général des impôts, art. 117 quater et 242 quater (Légifrance, lus le 18/11/2026) ; impots.gouv.fr, « Les revenus mobiliers » (relu le 18/11/2026) |
| Impôt sur les sociétés | 25 % ; 15 % sur les 42 500 premiers euros par période de douze mois, sous conditions (chiffre d'affaires inférieur ou égal à 10 M€, capital entièrement libéré, détenu à 75 % au moins par des personnes physiques ou par des sociétés elles-mêmes détenues à 75 % par des personnes physiques ; parts de sociétés de capital-risque, fonds de capital investissement et assimilés, sans lien de dépendance, neutralisées) | Code général des impôts, art. 219, I, b (Légifrance, lu le 18/11/2026) ; Service-Public Entreprendre (F23575) ; BOFiP IS-LIQ-20-10 |
| Gérant majoritaire, dividendes | fraction des dividendes perçus par le dirigeant, son conjoint ou partenaire de PACS et ses enfants mineurs qui dépasse 10 % de la somme du capital et des primes d'émission **détenus par eux** et de leurs comptes courants d'associé ; le texte prévoit aussi un abattement de 26 % sur l'assiette | [Code de la sécurité sociale, art. L136-3, II, 2° et III](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000051284498) (lu le 29/11/2026) ; notice Urssaf des revenus 2026 (relue le 13/07/2026) |
| Barème de l'impôt sur le revenu (revenus de 2025) | 0 % jusqu'à 11 600 € ; 11 % jusqu'à 29 579 € ; 30 % jusqu'à 84 577 € ; 41 % jusqu'à 181 917 € ; 45 % au-delà, par part | Service-Public (A18045), loi n° 2026-103 du 19 février 2026, art. 4 |
| Plafond de la Sécurité sociale 2026 | 48 060 € | arrêté du 22 décembre 2025 |
| Président (ou gérant minoritaire ou égalitaire) assimilé salarié, cotisations patronales 2026 | maladie 13 % ; vieillesse plafonnée 8,55 % (jusqu'au plafond) ; vieillesse déplafonnée 2,11 % ; allocations familiales 5,25 % ; Fnal 0,10 % (moins de 50 salariés, jusqu'au plafond) ; contribution solidarité autonomie 0,30 % ; ni assurance chômage ni réduction générale | [Urssaf, taux de cotisations du secteur privé](https://www.urssaf.fr/accueil/outils-documentation/taux-baremes/taux-cotisations-secteur-prive.html) (mise à jour au 01/01/2026) ; pas de réduction générale pour le dirigeant assimilé salarié : [simulateur de l'Urssaf](https://mon-entreprise.urssaf.fr/simulateurs/sasu) |
| Assimilé salarié, cotisations salariales 2026 | vieillesse plafonnée 6,90 % (jusqu'au plafond) ; vieillesse déplafonnée 0,40 % ; ni chômage ni maladie | Urssaf, taux du secteur privé (même page) |
| Retraite complémentaire Agirc-Arrco 2026 (salarié / employeur) | tranche 1 (jusqu'au plafond) 3,15 % / 4,72 % ; tranche 2 (du plafond à 8 plafonds) 8,64 % / 12,95 % ; contribution d'équilibre général 0,86 % / 1,29 % (tranche 1) et 1,08 % / 1,62 % (tranche 2) ; contribution d'équilibre technique 0,14 % / 0,21 % sur toute la rémunération dès qu'elle dépasse le plafond | [LégiSocial, cotisations Agirc-Arrco 2026](https://www.legisocial.fr/reperes-sociaux/cotisations-agirc-arrco-2026.html) (source secondaire, recoupée par une seconde ; le site de l'Agirc-Arrco ne répondait pas) |
| CSG et CRDS sur un salaire | CSG 9,2 % (dont 6,8 % déductible de l'impôt sur le revenu) et CRDS 0,5 %, sur 98,25 % du brut jusqu'à 4 plafonds, 100 % au-delà | Urssaf, taux du secteur privé (même page ; 4 plafonds = 192 240 € en 2026) |
| Déduction de 10 % sur les salaires (impôt sur le revenu) | 10 % du salaire imposable pour frais professionnels, au moins 509 € et au plus 14 555 € par personne pour les rémunérations de 2025 | [impots.gouv.fr, déduction forfaitaire de 10 %](https://www.impots.gouv.fr/particulier/questions/comment-puis-je-beneficier-de-la-deduction-forfaitaire-de-10) |
| Gérant majoritaire, taux officiels par poste (sur le revenu après abattement de 26 %) | retraite de base 17,87 % jusqu'au plafond puis 0,72 % ; retraite complémentaire 8,1 % jusqu'au plafond puis 9,1 % jusqu'à quatre plafonds ; maladie progressive de 0 % à 6,5 % (110 % du plafond) puis jusqu'à 8,5 % (300 %) ; indemnités journalières 0,5 %. **Total non donné** : la page ne dit ni l'invalidité-décès, ni les allocations familiales, ni la CSG-CRDS | [Urssaf, réforme de l'assiette sociale](https://www.urssaf.fr/accueil/independant/comprendre-payer-cotisations/reforme-cotisations-independants.html) (mise à jour le 07/05/2026) |
| Trimestre de retraite validé | 150 fois le SMIC horaire **en vigueur au 1er janvier de l'année** (12,02 € au 01/01/2026, soit 1 803 € bruts par trimestre et 7 212 € pour quatre trimestres), quatre trimestres au plus par an. Le SMIC est monté à 12,31 € le 01/06/2026 puis à 12,51 € le 01/12/2026 (décret n° 2026-1082) : cela ne change pas le seuil de 2026 ; 12,51 € servira pour 2027 s'il est encore en vigueur au 01/01/2027 (1 876,50 € par trimestre, 7 506 € pour quatre), à relire à cette date. **Président de SAS ou de SASU, gérant assimilé salarié : deux trimestres au plus pour un seul mois payé**, quel que soit le montant, car les cotisations de retraite se calculent chaque mois dans la limite du plafond mensuel (4 005 € bruts en 2026) | [Code de la sécurité sociale, art. R351-9](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000053335598) (lu le 29/11/2026 : « en vigueur au 1er janvier de l'année considérée ») ; décret n° 2025-1228 du 17 décembre 2025 (12,02 € au 01/01/2026) ; arrêté du 22 mai 2026 (12,31 € au 01/06/2026), Légifrance, lus le 19/11/2026 ; [décret n° 2026-1082 du 25 novembre 2026](https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000055143987) (12,51 € au 01/12/2026), lu le 29/11/2026 ; [Service-Public, fiche F1761](https://www.service-public.gouv.fr/particuliers/vosdroits/F1761), lue le 22/12/2026 : « l'Assurance retraite valide au maximum 2 trimestres en un mois » |
| SMIC horaire brut en novembre 2026 | 12,31 € du 01/06 au 30/11/2026 : à utiliser pour un salaire au SMIC de ces mois, pas pour le seuil d'un trimestre de 2026 | Service-Public (F2300), lu le 19/11/2026 |
| SMIC horaire brut à compter de décembre 2026 | 12,51 € depuis le 01/12/2026, soit 1 897,35 € pour 35 heures : à utiliser pour un salaire au SMIC de ces mois, pas pour le seuil d'un trimestre de 2026 | [Décret n° 2026-1082](https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000055143987), lu le 29/11/2026 |

Le barème des revenus perçus en 2026 n'est pas voté à cette date : l'estimation prend celui des revenus de 2025. Les
lignes de cotisations du président (maladie, vieillesse, allocations familiales, retraite complémentaire, CSG-CRDS) sont
dans le calcul, avec leur date et leur source ; ce sont les taux du tableau ci-dessus. **Pour un président ou un gérant
assimilé salarié, ces taux chiffrent le salaire ligne par ligne, même sans le calcul, mais le coût pour la société est partiel** :
il manque l'accident du travail, le versement mobilité, la prévoyance et la mutuelle obligatoires, la formation professionnelle et la taxe
d'apprentissage. Donner le coût « avant ces postes », les nommer et demander leurs taux ; puis cotisations, CSG-CRDS, net, impôt. Chiffrer avec eux en disant leur source et leur date, plutôt que de refuser
de chiffrer. Seul le gérant majoritaire (travailleur indépendant) n'a pas de taux global officiel ici : quatre postes
sont donnés dans le tableau, le total se lit sur le simulateur de l'Urssaf.

**Échéances des dividendes** (à dater avant de répondre ; la date du jour de la question compte) :

| Quand | Quoi |
| --- | --- |
| Bénéfice de l'exercice clos | des dividendes ne se versent qu'après approbation des comptes : le bénéfice de 2026 est en général versé en 2027, au taux de flat tax de l'année de mise en paiement |
| Avant le 30 novembre de l'année N-1 | demande de dispense de l'acompte de 12,8 % pour des dividendes payés en année N : en novembre 2026, elle vise les dividendes payés en 2027 ; pour des dividendes payés en 2026, ce délai est passé et l'acompte est imputé ou restitué à la déclaration de revenus |
| Mise en paiement | le taux de flat tax (30 % avant 2026, 31,4 % depuis) dépend de la date de paiement, pas de l'exercice |
| Déclaration de revenus suivante | choix de la flat tax ou du barème (case 2OP), l'option n'étant plus irrévocable depuis 2026 |
| Acompte sur dividendes (avant l'approbation des comptes) | possible seulement si un bilan intermédiaire certifié par un commissaire aux comptes montre un bénéfice depuis la clôture précédente, après réserves et pertes antérieures, et dans la limite de ce bénéfice (Code de commerce, art. L232-12) ; sans cela, dividende fictif. Un solde bancaire ne suffit jamais |
| Dividendes payés en 2027 | le taux de prélèvements sociaux de 2027 n'est pas relevé : le lire sur impots.gouv.fr avant de chiffrer un paiement en 2027 |

## Pièges fréquents

- **Comparer sur le seul net.** Zéro salaire peut rapporter plus net aujourd'hui et ne valider aucun trimestre de
  retraite : un trimestre se valide à 150 fois le SMIC horaire du 1er janvier (1 803 € bruts en 2026, soit 7 212 € pour les
  quatre trimestres : un brut annuel de 7 200 € n'en valide que trois ; toujours viser au moins le seuil, arrondi au-dessus,
  et ne pas utiliser pour 2026 le SMIC de 12,31 € du 1er juin ni celui de 12,51 € du 1er décembre), et l'outil dit combien de trimestres valide chaque scénario. Son compte suppose une rémunération répartie sur plusieurs mois : ne jamais promettre quatre trimestres pour une paie unique. Exemple : un président de SASU qui n'a rien touché de l'année et se verse 7 500 € bruts en décembre valide deux trimestres au plus, pas quatre ; les mêmes 7 500 € versés en plusieurs mois peuvent en valider quatre. Le montant de la pension, lui, n'est pas
  calculé.
- **Répondre « oui, c'est possible » à « puis-je me verser la trésorerie ? ».** Un solde de compte n'est pas un bénéfice
  distribuable : ouvrir par le fait décisif (bénéfice distribuable après approbation des comptes, ou réserves distribuables
  décidées en assemblée, ou acompte appuyé sur un bilan intermédiaire ; le report à nouveau ne se distribue pas par une
  assemblée tenue en cours d'année, mais l'acompte en tient compte), puis chiffrer. Le chiffre ne remplace pas la réponse.
- **Écarter les chiffres de la personne.** Un ratio, un taux ou un coût donnés par son comptable ou dans la question
  s'utilisent tels quels pour tous les scénarios ; ses propres taux ne servent qu'en contrôle, présenté après. Ne pas
  conclure sur un autre ratio que celui de la question.
- **Une phrase d'ouverture que le tableau contredit.** Écrire la conclusion après le tableau et la relire contre lui
  (quel scénario a le net le plus haut, avant et après impôt).
- **Se verser des dividendes sans bénéfice distribuable** ou avant l'approbation des comptes : c'est un dividende fictif
  (fiche `affectation-resultat-dividendes-fr`).
- **Confondre l'enveloppe et la trésorerie.** Une société peut avoir un bénéfice sans argent disponible.
- **Oublier l'impôt sur les sociétés.** Les dividendes se prennent sur ce qui reste après lui.
- **Appliquer 30 % à des dividendes de 2026.** Le taux est de 31,4 % pour les dividendes payés depuis le 01/01/2026.
- **Dire que la flat tax ne porte que sur une partie du dividende** d'un gérant majoritaire : l'impôt de 12,8 % porte sur
  tout le dividende brut ; seuls les prélèvements sociaux de 18,6 % laissent la place aux cotisations sur la fraction
  au-delà du seuil de 10 %.
- **Refuser le taux réduit de 15 % parce qu'un associé est une société ou un fonds** sans regarder sa forme : certains fonds
  sont neutralisés pour le seuil de 75 %.
- **Oublier l'acompte de 12,8 % et sa dispense**, ou en donner la date limite sans dire pour quelle année de paiement elle vaut.
- **Poser une hypothèse comme un fait**, ou titrer un résultat qui en dépend (foyer, statut, part détenue) : le titre et
  l'introduction donnent le résultat qui ne dépend d'aucune hypothèse non confirmée, l'autre vient ensuite, conditionnel.
- **Croire le capital de 1 € sans conséquence en EURL ou en SARL.** Au-delà de 10 % du capital, les dividendes du gérant
  majoritaire supportent des cotisations ; augmenter le capital ou les comptes courants a un coût et des conséquences
  (un capital versé est bloqué) à peser avant de choisir.
- **Confondre coût pour la société et rémunération.** 100 000 € dépensés par la société ne font pas un brut de 100 000 €.
- **Oublier les cotisations propres à l'entreprise** (accident du travail, versement mobilité, prévoyance) : le net d'un
  salaire est alors un maximum.
- **Prendre le barème pour toujours pire que la flat tax.** L'option est globale (tous les revenus du capital du foyer) :
  la comparer sur le foyer entier.
- **Ne pas dire si le gérant de SARL est majoritaire.** Tout change : cotisations de travailleur indépendant ou de salarié.
- **Fixer la rémunération sans décision.** Elle se décide selon les statuts (décision des associés) : les règles article
  par article ne sont pas relevées ici (fiche `pv-decisions-associes-fr`).

## Méthodes proposées (jamais imposées)

1. **Du besoin du foyer au mélange de rémunération** : partir de ce dont le foyer a besoin chaque mois, puis du revenu
   que la société peut financer, et tester trois niveaux de salaire. Détails : [Méthode : du besoin du foyer au mélange de rémunération](references/methode-besoin-du-foyer.md).
2. **Les trois scénarios et le balayage** : salaire, dividendes, mixte sur la même enveloppe, lire le balayage de 0 à
   100 %, puis passer en revue ce qui n'est pas dans le chiffre. Détails : [Méthode : les trois scénarios et le balayage](references/methode-trois-scenarios.md).

Elles ne se valent pas toujours : la première convient à un créateur dont la première question est « de quoi ai-je besoin
pour vivre ? » et dont la société n'a pas encore de bénéfice ; la seconde à un dirigeant dont la société dégage déjà un
résultat. La personne peut ignorer les méthodes, en changer, sauter une étape ou revenir en arrière. Les cas types et les
questions à peser sont dans [Cas types et arbitrages](references/cas-types-et-arbitrages.md) ; le vocabulaire dans [Glossaire](references/glossaire.md).

## Contrat de réponse (3 règles fixes)

1. Toute règle ou tout chiffre affirmé vient avec sa **source datée** : les taux viennent du calcul avec leur source ;
   un repère se cite avec sa source et sa date, et on dit quand la source est secondaire.
2. **Ne jamais inventer** : dire ce qui manque (taux de cotisations du gérant majoritaire, cotisations propres à
   l'entreprise, capital) et ce qui n'est pas relevé. Les taux du président ou du gérant assimilé salarié sont relevés
   (repères datés) : ils se disent avec leur source et servent à chiffrer, ce n'est pas inventer. Un ordre de grandeur de site professionnel n'est jamais présenté comme un taux
   officiel : sans taux fourni pour un gérant majoritaire, l'outil ne chiffre ni le net ni le coût du salaire ; il pose la question et
   cite l'ordre de grandeur « autour de 40 à 45 % du net selon les sources secondaires, à vérifier » sans l'appliquer. Ne jamais en
   déduire un net ou un coût.
3. **Prévenir** quand une règle vient de changer (champ `prudence`) : c'est le cas du taux de la flat tax en 2026.
4. **Pas de règle, de taux ni de calendrier « de mémoire ».** Une règle, un taux, un seuil ou une date que la fiche ne donne
   pas ne s'avance pas : dire où le lire (Légifrance, impots.gouv.fr, Service-Public, Urssaf, simulateur de l'Urssaf) ou le
   chercher sur la page officielle avant de répondre. Un site de cabinet, de presse ou de gestion de patrimoine se cite comme
   tel, jamais comme « notice Urssaf » ni comme source officielle.

5. **Répondre d'abord à la question posée**, dans la première phrase, avec le fait décisif même non demandé (statut,
   bénéfice distribuable, date de paiement et dispense d'acompte, forme juridique manquante). Le calcul vient ensuite à
   l'appui ; il ne remplace pas la réponse et ne la contredit pas.
6. **Les données de la personne priment** sur les taux de la fiche ; **vérifier chaque chiffre avant de l'écrire** (chaîne de
   soustractions, sens de la conclusion, seuil de retraite) et dire le niveau de preuve de chaque affirmation (lu sur une
   page officielle à telle date, ou non relevé).
   Avant d'envoyer, refaire chaque opération de la réponse (chaque ligne de tableau comprise) et vérifier que les chiffres
   sont cohérents entre eux et avec la phrase écrite à côté ; quand l'outil `remuneration_dirigeant_comparer` est
   disponible, reprendre ses montants plutôt que de calculer à la main.

« Plan d'action d'abord », « deux questions au maximum » et l'ordre des étapes sont de bonnes habitudes quand la
personne veut agir, pas des obligations.

**Restitution au dirigeant.**

1. Répondre d'abord à la question posée : la règle ou le chiffre en une ou deux phrases. Donner ensuite, en entier, tout ce que la méthode indique comme nécessaire à cette situation, y compris les mises en garde et les étapes que le dirigeant n'a pas demandées mais dont il a besoin pour agir sans se tromper. Ne pas raccourcir pour faire court : une réponse complète vaut mieux qu'une réponse brève. Pas de volet sans rapport avec la situation, aucun chiffre inventé présenté comme celui du dirigeant (un exemple de calcul ou une cible d'action se dit « exemple »). Reprendre tels quels les chiffres de `en_clair.resultats`, sans les recalculer ; ne jamais affirmer qu'un point non fourni par le dirigeant est en règle.
2. Si un fait manque et change la réponse, la première phrase le dit (« cela dépend de … ») : jamais un oui ou un non qui ne vaut que pour un des cas. Donner ensuite la réponse pour chaque cas, puis poser une seule question à la fin : celle qui débloque. Aucune question si rien ne manque.
3. Parler en mots du dirigeant : jamais « la fiche », « la méthode », « l'outil », « le moteur », « le serveur », ni un code ou un champ technique (`entree_incomplete`, `manquant`, `prudence`). Traduire : « il me manque la date d'embauche pour calculer… ». L'état de la réponse se dit avec la phrase que rend l'outil (`etat`, `en_clair.fraicheur`, première ligne de sa réponse), redite telle quelle avec le lien officiel de la règle : « Règles vérifiées le JJ/MM/AAAA sur les textes officiels. », « Règles vérifiées entre le JJ/MM/AAAA et le JJ/MM/AAAA sur les textes officiels. » (ou sans « sur les textes officiels » quand une source n'est pas officielle), « Règles vérifiées le JJ/MM/AAAA, il y a plus de N jours : à reconfirmer avant d'agir. », « Règles vérifiées entre le JJ/MM/AAAA et le JJ/MM/AAAA, la plus ancienne il y a plus de N jours : à reconfirmer avant d'agir. », « Règle non relue en ligne : … », « Vérifié le JJ/MM/AAAA : … ; non relu en ligne : … », « Vérifié entre le JJ/MM/AAAA et le JJ/MM/AAAA : … ; non relu en ligne : … », « Règle lue sur une page officielle, pas encore relevée sur Légifrance : … », « Texte modifié (…), règle pas encore revue : à confirmer avant d'agir. », « Règle sans date d'entrée en vigueur relevée alors qu'un texte de cette réponse vient de changer : … », « À confirmer avant d'agir : … », « Une partie de la réponse ne repose sur aucune règle vérifiée : … », « Règles vérifiées le JJ/MM/AAAA … · la réponse dépend de …, les deux cas sont donnés. » (chaque cas est donné : le redire avec chaque cas), « Réponse partielle : … est calculé ; … » (ce qui ne l'est pas et ce que le dirigeant peut faire), « Estimation à confirmer : … » (le fait qui manque, dit par l'outil), « Estimation à confirmer : il manque la réponse à « … ». », « Estimation à confirmer : il manque une information (voir les informations à demander). », « Estimation à confirmer : une valeur a été supposée faute d'information (voir les hypothèses retenues). » ou, pour un calcul sans règle de droit, « Calcul fait sur vos chiffres : ce calcul n'applique aucune règle de droit. ». Réserver cette phrase au calcul. Sourcer les règles et alertes juridiques de la méthode et garder les points de droit à vérifier. Sans chiffre rendu : « Aucun calcul rendu : il manque la réponse à « … ». », « Aucun calcul rendu : il manque une information (voir les informations à demander). », « Aucun calcul rendu : réponse tirée des seuls faits donnés, sans règle de droit vérifiée. », « Aucun calcul rendu : … » (le message de l'outil), « Aucun calcul rendu : une information donnée n'est pas utilisable (…) ; la corriger pour obtenir le calcul. », « Aucun calcul rendu : la source consultée ne répond pas (…) ; réessayer plus tard. », « Hors du champ de cet outil : … ». Ne jamais la reformuler en promesse ni la renforcer : « vérifiée » ne s'écrit que dans cette phrase, une source citée n'est pas une vérification, et une règle « non relue en ligne » ne se dit jamais vérifiée. Sans réponse d'outil, dire « à confirmer sur le texte officiel ». Les dates de relevé des sources et leurs numéros (S1, S2…) servent à dire « à confirmer », jamais à écrire qu'une fiche ou une méthode a été vérifiée.
4. Une échéance qui tombe un samedi, un dimanche ou un jour férié se dit avec son report si les règles en donnent un, sinon « à vérifier ».
5. Ne jamais inventer un fait absent, ni pour appeler un outil. Une règle datée fournie par OriginSkill n'est jamais remplacée par une source secondaire trouvée en ligne ; en cas d'écart, donner les deux valeurs, leurs sources et leurs dates.
6. Avant de laisser un point « à confirmer » ou « non vérifié », chercher la page officielle et l'ouvrir : ce renvoi ne vaut que pour ce qui reste non confirmé après cette lecture. Un point au cœur de la question n'est jamais laissé ainsi sans cette recherche.

## Outils (description ouverte)

L'exécution exacte est servie par le connecteur, avec le service de calcul pour les dirigeants.

| Outil | Sert à | Appeler quand |
| --- | --- | --- |
| `remuneration_dirigeant_comparer` (nom servi : `originskill_remuneration_dirigeant_comparer`) | Pour une enveloppe : salaire, dividendes et mixte, avec coût pour la société, cotisations, impôt sur les sociétés et impôt économisé, réserve légale, flat tax ou barème (le moins cher retenu), cotisations sur les dividendes au-delà de 10 % du capital pour le gérant majoritaire, net avant et après impôt sur le revenu, balayage de 0 à 100 % de salaire, hypothèses et ce qui n'est pas calculé | Dès qu'une enveloppe et une forme sont connues |

Entrées : `forme_juridique` est indispensable, avec `enveloppe_eur` pour comparer salaire et dividendes (sans enveloppe,
donner `remuneration_brute_cible_eur`, `cout_total_salaire_eur` ou des dividendes voulus). `remuneration_brute_cible_eur` : le brut annuel voulu ; l'outil rend le coût pour
la société, les cotisations ligne par ligne (assiette, taux, montant), la CSG-CRDS, le net, l'impôt par tranche et le net
après impôt, sans tâtonner ; avec une enveloppe, il s'ajoute un scénario `brut_cible`. `cout_total_salaire_eur` : le même
salaire exprimé en coût total pour la société (brut et cotisations patronales ; pour un gérant majoritaire, la rémunération
versée), à ne pas donner avec le brut. `dividendes_voulus_bruts_eur` ou `dividendes_voulus_nets_eur` (nets des cotisations et
des prélèvements sociaux, avant impôt sur le revenu) : l'outil rend `dividendes_voulus.enveloppe_necessaire_eur`, le détail du
scénario (impôt sur les sociétés, réserve légale, part soumise à cotisations, net après impôt) et, si l'enveloppe est donnée,
dit si elle suffit ; un salaire voulu s'ajoute, sinon aucun salaire. `augmentation_capital_eur` : une augmentation de capital
envisagée, chiffrée dans `augmentation_capital` : le seuil de 10 % avant et après, le gain annuel **à dividendes constants** (la
fraction libérée supporte les prélèvements sociaux à la place des cotisations) et, avec une enveloppe, l'effet **distinct** de la
réserve légale, qui monte avec le capital et réduit les dividendes distribués : ne jamais comparer deux enveloppes à capitaux
différents sans cette séparation ; sans dividendes visés ni enveloppe, l'outil pose la question. Facultatives : `gerant_majoritaire` (indispensable en
SARL), `impot`, `part_salaire_mixte` (0,5 par défaut), `capital_social`, `reserve_legale_existante`, `taux_reduit_is`,
`parts_fiscales`, `autres_revenus_imposables_foyer`, `autres_cotisations_patronales_pct`, `cotisations_tns_pct_assiette`, `cotisations_tns_pct_du_net`,
`quote_part_foyer_gerant`, `capital_primes_comptes_courants`. Une entrée non comprise est dite dans la prudence, jamais
ignorée en silence. Les mêmes noms de faits que la mémoire d'entreprise servent : `forme_juridique`, `impot`.

Lire la réponse : `resultat.reponse` porte la synthèse ; `resultat.scenarios` donne les trois scénarios ligne par ligne ;
`retraite` et `retraite_trimestres_valides` (par scénario et par point du balayage) disent combien de trimestres la rémunération valide si elle est répartie sur plusieurs mois (deux au plus pour un seul mois payé), à
lire à côté du net, jamais à sa place ; `balayage_part_salaire` le net après impôt pour chaque part de salaire ; `net_apres_impot_le_plus_eleve` le meilleur point
du balayage, à ne pas lire comme une recommandation ; `hypotheses` et `non_calcule` se disent toujours ; `manquant` devient
la question à poser ; `prudence` se dit une fois. Chaque appel répond sous la forme unique `resultat` / `regles` / `manquant` /
`prudence` / `garanti`.

Sans taux de cotisations pour le gérant majoritaire, l'outil NE chiffre PAS (ni net, ni coût du salaire) : il rend la question
décisive (taux réel lu sur l'appel de cotisations ou au simulateur de l'Urssaf, **et sur quelle base il est exprimé**) et cite, sans
l'appliquer, la règle indicative `cotisations-gerant-majoritaire-taux-indicatif` (autour de 40 à 45 % du net selon des sources
secondaires non officielles, règle non vérifiée). Relancer avec le taux de la personne, qui déclenche le calcul.
`cotisations_tns_pct_assiette` est le taux sur l'assiette (la rémunération brute versée et la fraction de dividendes
au-delà de 10 % du capital : la forme que donne un expert-comptable) ; `cotisations_tns_pct_du_net` est le même taux sur
la rémunération nette (45 % du net valent environ 31 % de l'assiette ; l'outil convertit et le dit). Ne pas confondre les
deux : appliquer à une fraction de dividendes un taux donné « du net » la surestimerait. L'ordre de grandeur de
45 % de la rémunération nette est non officiel. Le calcul de la réserve légale s'arrête à
5 % du bénéfice : pour le distribuable exact, la fiche `affectation-resultat-dividendes-fr`.

L'outil calcule ; il ne rédige rien, n'envoie rien et ne recommande rien. Le choix reste à la personne.

## Quatre usages

| Usage | Attitude | Outils |
| --- | --- | --- |
| Question simple (« c'est quoi la flat tax sur les dividendes ? ») | Répondre avec la règle, sa date et sa source | aucun, ou `remuneration_dirigeant_comparer` si une enveloppe est donnée |
| Objectif précis (« j'ai 100 000 € de bénéfice en SASU, salaire ou dividendes ? ») | Appeler la comparaison tout de suite, rendre la réponse d'abord, puis les hypothèses et ce qui n'est pas dans le chiffre | `remuneration_dirigeant_comparer` |
| Suivre une méthode (« guide-moi pour décider ») | Proposer l'une des deux méthodes ; la personne choisit le rythme | selon l'étape |
| Explorer (« le salaire minimum, ça sert à quoi ? ») | Conversation libre, faits justes, sans chiffre inventé | outil seulement si une enveloppe est donnée |

## Sans abonnement

Les connaissances, les pièges, les méthodes et les cas types restent utiles. Avec ou sans abonnement, l'outil rend une ligne d'état (règles vérifiées à telle date, estimation à confirmer, règle non relue) : la restituer telle quelle, sans la renforcer ni l'affaiblir.

## Documents

Note de comparaison, projet de décision sur la rémunération ou sur la distribution de dividendes : toujours un **projet à
relire** par la personne, jamais « prêt à signer ». Le modèle de la personne rédige à partir des chiffres de la comparaison
et des faits du dossier ; rien n'est produit ni envoyé par la fiche. Ne jamais y mettre un taux ou un montant que la
comparaison ne contient pas.

## Ce qui n'est pas relevé

Le taux global officiel des cotisations du gérant majoritaire en 2026 (quatre postes officiels sont donnés dans les repères datés ; le total n'est qu'un ordre de grandeur non officiel, avec ses sources secondaires) ; le taux d'accident du travail, le versement mobilité, la
prévoyance et la mutuelle obligatoires, la formation professionnelle et la taxe d'apprentissage ; le montant de la pension
(seuls les trimestres validés sont comptés) ; les modalités 2026 de l'ACRE et des autres aides de début d'activité ; la décote et le
plafonnement du quotient familial de l'impôt sur le revenu ; le barème des revenus de 2026 ; les contributions sur les hauts
revenus ; l'assiette exacte des cotisations sur les dividendes du gérant majoritaire (le texte prévoit un abattement de 26 % sur l'assiette,
son effet sur les taux n'est pas relevé ; l'application de l'abattement de 40 % des dividendes n'est pas relevée) ; les règles de décision de la rémunération selon les statuts. Pour chacun, le dire et orienter vers l'Urssaf, le
simulateur de l'Urssaf, les statuts ou un professionnel pour un enjeu important.

## Annexes

À ouvrir seulement si la question le demande (exemples, vocabulaire, méthodes, questions) :

- [Cas types et arbitrages](references/cas-types-et-arbitrages.md)
- [Glossaire](references/glossaire.md)
- [Méthode : du besoin du foyer au mélange de rémunération](references/methode-besoin-du-foyer.md)
- [Méthode : les trois scénarios et le balayage](references/methode-trois-scenarios.md)

## Aller plus loin avec OriginSkill

Ce que vous venez de lire est la méthode de la fiche : elle est ouverte à tous. OriginSkill ajoute ce qu'un texte ne peut pas faire seul : des calculs et des contrôles exacts, faits avec des règles tenues à jour (chacune porte sa source et sa date).

### Les calculs de cette fiche

Avec un compte Découverte, gratuit et sans carte, vous essayez les outils de calcul et les données officielles en accès libre, dans un quota mensuel. Les lectures supplémentaires (texte officiel d'un article de loi ou d'une convention collective, comptes et dirigeants déposés au registre, disponibilité d'un nom de société) sont réservées aux offres payantes, selon disponibilité des sources. Les réponses des outils indiquent la date de vérification des règles ou ce qui reste à confirmer. L'abonnement donne droit à davantage d'appels par mois.

- **Lire le texte officiel d'un article de loi** (outil `originskill_article_texte`) : Va chercher, au moment de la question, le texte officiel d'un article de loi sur le site de l'État, tel qu'il est en vigueur à la date voulue.
- **Comparer salaire, dividendes ou mélange des deux pour un dirigeant** (outil `originskill_remuneration_dirigeant_comparer`) : Pour un résultat donné, compare ce qui reste au dirigeant (et ce que coûte la société) selon qu'il se paie en salaire, en dividendes ou en mélangeant les deux.

### Avec l'abonnement, en plus

- La mémoire de votre entreprise est réservée aux offres Pro et Entreprise, selon la disponibilité indiquée sur [la page des tarifs](https://originskill.ai/tarif).
- Les alertes ne sont pas encore ouvertes aux clients et seront réservées aux abonnés.

### Brancher OriginSkill à votre assistant

Dans votre assistant d'intelligence artificielle (Claude, ChatGPT en mode développeur, Cursor, Codex ou tout autre assistant qui accepte les connecteurs au standard MCP, une façon de brancher un service externe), ajoutez un connecteur avec cette adresse :

    https://api.originskill.ai/mcp

Votre assistant ouvre alors une page de connexion à votre compte OriginSkill. Les étapes détaillées sont ici : https://originskill.ai/installer

### Tarif

Offres et abonnement : https://originskill.ai/tarif
