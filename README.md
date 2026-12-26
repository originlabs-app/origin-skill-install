[![OriginSkill. Reprenez le contrôle de votre entreprise.](images/banniere.jpg)](https://originskill.ai/?ref=github&utm_source=github&utm_medium=depot-public)

# OriginSkill : 114 skills gratuits pour Claude et les autres IA

**Gérez vos obligations, comprenez tout, avancez vite. Avec l’IA que vous avez déjà.**

OriginSkill apprend à votre IA les métiers d’une entreprise française : comptabilité, TVA, paie, droit du travail, facture électronique, impayés, marchés publics, prix et vente. Un skill, ou compétence, est un texte ouvert qui s’installe dans Claude, Claude Code, Codex ou Cursor. Les règles de droit viennent de [sources citées et datées](CREDITS.md).

**[Choisir une compétence](https://originskill.ai/skills?ref=github&utm_source=github&utm_medium=depot-public)** · [Installer](#installer-en-une-étape) · [Les 114 skills](#les-114-skills-par-métier) · [Nos tests](#testé-à-laveugle-défaites-comprises) · [In English](#in-english)

## Un exemple

> **Vous demandez**<br>« Une entreprise me doit 3 200 € TTC depuis le 28 octobre. Mes conditions prévoient 12 % de pénalités par an. Combien puis-je réclamer aujourd’hui, le 18 novembre ? »
>
> **Votre IA répond**<br>« Vous pouvez réclamer **3 262,09 €** : 3 200 € de facture, 22,09 € de pénalités pour 21 jours de retard et 40 € d’indemnité forfaitaire. » Elle donne ensuite l’ordre des démarches, du premier rappel à la procédure.

<sub>Résumé d’une réponse obtenue lors de notre test du 18/11/2026, avec la compétence [Me faire payer une facture en retard](https://originskill.ai/skills/relances-impayes-fr?ref=github&utm_source=github&utm_medium=depot-public). Entreprise fictive.</sub>

## Installer en une étape

**Sans terminal.** Choisissez une compétence dans le [catalogue](https://originskill.ai/skills?ref=github&utm_source=github&utm_medium=depot-public), téléchargez son fichier ZIP depuis sa page et donnez-le à votre assistant.

- **claude.ai et l’appli Claude** · Dans le menu de gauche, ouvrez Plugins, cliquez sur « Ajouter », puis sur « Télécharger un plugin », et choisissez le fichier zip tel quel. Si votre menu affiche Personnaliser à la place : ouvrez Compétences, cliquez sur « + », puis « Créer une compétence » et « Télécharger une compétence ». L’exécution de code doit être activée dans Paramètres, puis Capacités.
- **ChatGPT** · Ouvrez le zip et ajoutez le fichier `SKILL.md` aux fichiers d’un projet, ou collez son texte dans la conversation. Pour inclure les annexes, ajoutez aussi les fichiers du dossier `references` si le dossier est présent.
- **Gemini** · Ouvrez le zip. Dans Gemini, cliquez sur « Ajouter des fichiers », joignez le fichier `SKILL.md`, puis posez votre question. Pour inclure les annexes, joignez aussi les fichiers du dossier `references` si le dossier est présent. Gemini accepte 10 fichiers par message : s’il en reste, joignez-les au message suivant. Recommencez à chaque nouvelle conversation.
- **Claude Code, Codex, Cursor** · Sur la page de la compétence, ouvrez « Sans compte : où mettre le fichier ? ». Copiez cette instruction et collez-la à votre assistant.

**Dans un terminal** (la fenêtre où l’on tape des commandes), pour Claude Code, Codex, Cursor et d’autres :

```sh
npx skills add originlabs-app/originskill
```

Pour une seule compétence, ajoutez son nom, par exemple `--skill relances-impayes-fr`.

## Par où commencer

| Je veux | J’obtiens | Le texte |
|---|---|---|
| [Me faire payer une facture en retard](https://originskill.ai/skills/relances-impayes-fr?ref=github&utm_source=github&utm_medium=depot-public) | Ce que le client doit, pénalités comprises. | [lire](skills/relances-impayes-fr/SKILL.md) |
| [Construire ma liste de prospects](https://originskill.ai/skills/liste-de-prospects-fr?ref=github&utm_source=github&utm_medium=depot-public) | Les entreprises à viser, tirées des registres. | [lire](skills/liste-de-prospects-fr/SKILL.md) |
| [Savoir combien me verser](https://originskill.ai/skills/remuneration-dirigeant-fr?ref=github&utm_source=github&utm_medium=depot-public) | Salaire ou dividendes : ce qu’il vous reste. | [lire](skills/remuneration-dirigeant-fr/SKILL.md) |
| [Embaucher mon premier salarié](https://originskill.ai/skills/premiere-embauche-fr?ref=github&utm_source=github&utm_medium=depot-public) | Chaque démarche, avec sa date. | [lire](skills/premiere-embauche-fr/SKILL.md) |
| [Fixer un prix qui laisse une marge](https://originskill.ai/skills/prix-et-marge?ref=github&utm_source=github&utm_medium=depot-public) | Prix, marge et remise maximale, calculés. | [lire](skills/prix-et-marge/SKILL.md) |
| [Payer le juste impôt sur les sociétés](https://originskill.ai/skills/is-acomptes-solde-fr?ref=github&utm_source=github&utm_medium=depot-public) | Acomptes, solde et déficits : montants et dates. | [lire](skills/is-acomptes-solde-fr/SKILL.md) |

[Voir les 114 skills, par métier](#les-114-skills-par-métier)

## Gratuit, et plus si vous voulez

Les ventes sont ouvertes depuis le 25 décembre 2026.

- **Ici, gratuit et sans compte.** Toutes les compétences sont lisibles et téléchargeables.
- **Découverte, gratuit et sans carte.** 50 appels gratuits par mois pour les outils de calcul et les données officielles en accès libre. [Créer mon compte](https://originskill.ai/creer-compte?ref=github&utm_source=github&utm_medium=depot-public).
- **Pro, 1 € TTC le premier mois** pour un abonnement pris jusqu’au 15 janvier 2027 inclus, puis 60 € TTC par mois, sans engagement. 3 000 appels inclus par mois, et les données officielles dont OriginSkill paie l’accès, selon leur disponibilité.

Un appel est une demande envoyée par votre assistant au service OriginSkill, par exemple pour faire un calcul. L’abonnement Pro est prélevé chaque mois jusqu’à sa résiliation. [Voir les offres](https://originskill.ai/tarif?ref=github&utm_source=github&utm_medium=depot-public).

La mémoire d’entreprise est réservée aux offres Pro et Entreprise, selon la disponibilité indiquée sur [la page des tarifs](https://originskill.ai/tarif?ref=github&utm_source=github&utm_medium=depot-public).

## Brancher le service OriginSkill

Un connecteur relie votre assistant au service OriginSkill, qui effectue les calculs et consulte les données officielles.

Consultez le [guide d’installation](https://originskill.ai/installer?ref=github&utm_source=github&utm_medium=depot-public) pour les étapes et l’offre requise, quand elle est connue.
Il faut un compte OriginSkill gratuit.

<details>
<summary>Votre assistant, pas à pas</summary>

| Votre assistant | Ce que vous faites | État |
|---|---|---|
| Claude en ligne, Claude Desktop, Claude mobile | Sur la page des connecteurs de Claude, ajoutez un connecteur personnalisé et autorisez-le. Claude mobile reprend le connecteur du même compte. | Claude en ligne · Essayé le 22/12/2026<br>Claude Desktop · Pas encore essayé par notre équipe<br>Claude mobile · Pas encore essayé par notre équipe |
| ChatGPT | Sur la page Plugins, ajoutez un serveur personnalisé, créez le plugin, autorisez l’accès, puis installez-le. Business, Enterprise ou Edu, sur ordinateur. Non confirmé par OpenAI pour Plus et Pro. Avec Business, un administrateur ou un propriétaire fait l’ajout ; avec Enterprise et Edu, il peut aussi y autoriser des membres. | Pas encore essayé par notre équipe |
| Mistral Le Chat, Grok | Depuis la page des connecteurs, ajoutez un connecteur personnalisé. | Pas encore essayé par notre équipe |
| Perplexity | Dans Plugins, ajoutez un connecteur distant puis autorisez l’accès. | Pas encore essayé par notre équipe |
| Claude Code, Codex | Utilisez la commande du guide, puis autorisez l’accès avec `/mcp` dans Claude Code ou avec la commande de connexion du guide dans Codex si nécessaire. | Pas encore essayé par notre équipe |
| Cursor, VS Code avec GitHub Copilot, Gemini CLI, Windsurf | Suivez le guide pour installer Node.js 20 ou plus récent, créer une clé d’accès et lancer la commande. | Pas encore essayé par notre équipe |
| Kimi Code CLI | Suivez l’aide de l’éditeur, citée dans le guide. Nous n’avons pas encore essayé cette commande. | Pas encore essayé par notre équipe |

**Pas encore possible** · Gemini, Microsoft Copilot, Kimi (kimi.com), DeepSeek, Qwen.

</details>

## Testé à l’aveugle, défaites comprises

- **La même IA passe de 6,4 à 7,7 sur 10 avec nos compétences gratuites.** Test du 19/11/2026 sur 174 questions neuves de droit, de fiscalité et de social : réponse nettement meilleure 77 fois, proche 91 fois, nettement moins bonne 6 fois. Claude a répondu, avec internet dans les deux cas, en un seul passage ; une autre IA a noté sans savoir qui répondait. Réserve : 22 corrigés sur 36 relus étaient à reprendre ; notées de nouveau avec des corrigés vérifiés, ces questions gardent un écart de +1,3 point.
- **Deux tests plus récents donnent un écart plus petit.** Début décembre, sur 156 autres questions chacun : de 7,5 à 8,1, puis de 7,4 à 8,2.
- **En discussion, le gain mesuré est petit.** Le 25/12/2026, avec nos compétences et nos calculs, sur 36 discussions de 4 à 7 messages, rejouées trois fois avec Claude et Codex : de 7,3 à 7,6, sous notre objectif de +0,5 point. Noms retirés avant les notes ; 3 réponses sur 216 citaient tout de même OriginSkill, et le gain est le même sans elles.
- **Nous n’avons pas démontré que nous faisons mieux que [Paperasse](https://github.com/romainsimon/paperasse)** (compétences libres de Romain Simon, licence MIT). Le 03/10/2026, sur 20 questions écrites par nous et notées sur 10 : 7,4 pour Paperasse, 7,3 pour nos compétences gratuites, 7,1 pour notre service, 7,8 pour l’assistant seul. Après correction de nos compétences et nouvelle notation : 7,0 pour Paperasse, 7,1 pour nos compétences gratuites, 7,2 pour notre service, 7,3 pour l’assistant seul. Les écarts avec Paperasse restent dans la marge d’incertitude ; question par question, nos compétences gratuites perdent nettement 7 fois et gagnent nettement 4 fois. Sur 3 questions encore perdues puis rejouées, notre service perd les 3 comparaisons.

[Le détail de nos essais](https://originskill.ai/bancs/detail?ref=github&utm_source=github&utm_medium=depot-public) publie les questions, les résultats et leurs limites.

## Les 114 skills, par métier

Les règles datées s’étendent du 26/06/2026 au 26/12/2026.

### Fiscalité : TVA, impôt sur les sociétés, CFE

Franchise de TVA, déclaration CA3, acomptes d’impôt sur les sociétés, liasse 2033, crédit d’impôt recherche, holding, contrôle fiscal.

<details>
<summary><b>Voir les 11 compétences</b></summary>

| Je veux | Compétence | Page |
|---|---|---|
| Savoir si je facture la TVA | [`tva-franchise-ou-reel-fr`](skills/tva-franchise-ou-reel-fr/SKILL.md) | [voir](https://originskill.ai/skills/tva-franchise-ou-reel-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Déclarer ma TVA | [`tva-ca3-fr`](skills/tva-ca3-fr/SKILL.md) | [voir](https://originskill.ai/skills/tva-ca3-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Payer la juste CFE | [`cfe-premiere-annee-fr`](skills/cfe-premiere-annee-fr/SKILL.md) | [voir](https://originskill.ai/skills/cfe-premiere-annee-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Préparer ma liasse fiscale | [`liasse-2033-fr`](skills/liasse-2033-fr/SKILL.md) | [voir](https://originskill.ai/skills/liasse-2033-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Payer le juste impôt sur les sociétés | [`is-acomptes-solde-fr`](skills/is-acomptes-solde-fr/SKILL.md) | [voir](https://originskill.ai/skills/is-acomptes-solde-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Savoir quand la TVA est due | [`tva-autoliquidation-encaissements-fr`](skills/tva-autoliquidation-encaissements-fr/SKILL.md) | [voir](https://originskill.ai/skills/tva-autoliquidation-encaissements-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Facturer la bonne TVA en Europe | [`tva-ecommerce-europe-oss-fr`](skills/tva-ecommerce-europe-oss-fr/SKILL.md) | [voir](https://originskill.ai/skills/tva-ecommerce-europe-oss-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Savoir si une holding vaut le coup | [`holding-fr`](skills/holding-fr/SKILL.md) | [voir](https://originskill.ai/skills/holding-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Préparer un contrôle fiscal | [`controle-fiscal-fr`](skills/controle-fiscal-fr/SKILL.md) | [voir](https://originskill.ai/skills/controle-fiscal-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Savoir si j’ai droit au crédit d’impôt recherche ou innovation | [`cir-cii-jei-fr`](skills/cir-cii-jei-fr/SKILL.md) | [voir](https://originskill.ai/skills/cir-cii-jei-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Vendre ou transmettre mon entreprise | [`vendre-transmettre-entreprise-fr`](skills/vendre-transmettre-entreprise-fr/SKILL.md) | [voir](https://originskill.ai/skills/vendre-transmettre-entreprise-fr?ref=github&utm_source=github&utm_medium=depot-public) |

</details>

### Comptabilité, trésorerie et facture électronique

Mentions d’une facture, facture électronique 2026 et 2027, dépôt des comptes, besoin en fonds de roulement, contrôle de l’URSSAF.

<details>
<summary><b>Voir les 12 compétences</b></summary>

| Je veux | Compétence | Page |
|---|---|---|
| Savoir si mon compte tient 12 mois | [`tresorerie-12-mois-fr`](skills/tresorerie-12-mois-fr/SKILL.md) | [voir](https://originskill.ai/skills/tresorerie-12-mois-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Vérifier une facture | [`facture-conforme-fr`](skills/facture-conforme-fr/SKILL.md) | [voir](https://originskill.ai/skills/facture-conforme-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Passer à la facture électronique | [`facturation-electronique-2026`](skills/facturation-electronique-2026/SKILL.md) | [voir](https://originskill.ai/skills/facturation-electronique-2026?ref=github&utm_source=github&utm_medium=depot-public) |
| Savoir si la facture électronique me concerne | [`diagnostic-facture-electronique`](skills/diagnostic-facture-electronique/SKILL.md) | [voir](https://originskill.ai/skills/diagnostic-facture-electronique?ref=github&utm_source=github&utm_medium=depot-public) |
| Déposer mes comptes annuels | [`depot-comptes-annuels-fr`](skills/depot-comptes-annuels-fr/SKILL.md) | [voir](https://originskill.ai/skills/depot-comptes-annuels-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Ne rater aucune échéance | [`calendrier-obligations-fr`](skills/calendrier-obligations-fr/SKILL.md) | [voir](https://originskill.ai/skills/calendrier-obligations-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Calculer un délai au jour près | [`delais-jours-feries-fr`](skills/delais-jours-feries-fr/SKILL.md) | [voir](https://originskill.ai/skills/delais-jours-feries-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Calculer mon besoin en fonds de roulement | [`bfr-besoin-fonds-roulement-fr`](skills/bfr-besoin-fonds-roulement-fr/SKILL.md) | [voir](https://originskill.ai/skills/bfr-besoin-fonds-roulement-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Préparer ma clôture annuelle | [`cloture-annuelle-fr`](skills/cloture-annuelle-fr/SKILL.md) | [voir](https://originskill.ai/skills/cloture-annuelle-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Préparer un contrôle de l’URSSAF | [`controle-urssaf-fr`](skills/controle-urssaf-fr/SKILL.md) | [voir](https://originskill.ai/skills/controle-urssaf-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Bâtir un prévisionnel qui tient | [`business-plan-previsionnel`](skills/business-plan-previsionnel/SKILL.md) | [voir](https://originskill.ai/skills/business-plan-previsionnel?ref=github&utm_source=github&utm_medium=depot-public) |
| Suivre mon activité chaque mois | [`tableau-de-bord-mensuel`](skills/tableau-de-bord-mensuel/SKILL.md) | [voir](https://originskill.ai/skills/tableau-de-bord-mensuel?ref=github&utm_source=github&utm_medium=depot-public) |

</details>

### Paie, embauche et droit du travail

Contrat de travail, CDD, Smic, heures supplémentaires, congés payés, arrêt maladie, rupture conventionnelle, licenciement.

<details>
<summary><b>Voir les 23 compétences</b></summary>

| Je veux | Compétence | Page |
|---|---|---|
| Mettre en place la mutuelle et la prévoyance de mes salariés | [`mutuelle-prevoyance-salaries-fr`](skills/mutuelle-prevoyance-salaries-fr/SKILL.md) | [voir](https://originskill.ai/skills/mutuelle-prevoyance-salaries-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Embaucher mon premier salarié | [`premiere-embauche-fr`](skills/premiere-embauche-fr/SKILL.md) | [voir](https://originskill.ai/skills/premiere-embauche-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Préparer un contrat de travail | [`contrat-travail-fr`](skills/contrat-travail-fr/SKILL.md) | [voir](https://originskill.ai/skills/contrat-travail-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Terminer ou renouveler un CDD | [`cdd-fr`](skills/cdd-fr/SKILL.md) | [voir](https://originskill.ai/skills/cdd-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Rompre une période d’essai | [`rupture-periode-essai-fr`](skills/rupture-periode-essai-fr/SKILL.md) | [voir](https://originskill.ai/skills/rupture-periode-essai-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Préparer une rupture conventionnelle | [`rupture-conventionnelle-fr`](skills/rupture-conventionnelle-fr/SKILL.md) | [voir](https://originskill.ai/skills/rupture-conventionnelle-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Préparer un licenciement | [`licenciement-employeur-fr`](skills/licenciement-employeur-fr/SKILL.md) | [voir](https://originskill.ai/skills/licenciement-employeur-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Sanctionner un salarié, gérer une démission ou un abandon de poste | [`sanction-demission-abandon-fr`](skills/sanction-demission-abandon-fr/SKILL.md) | [voir](https://originskill.ai/skills/sanction-demission-abandon-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Compter les congés payés | [`conges-payes-fr`](skills/conges-payes-fr/SKILL.md) | [voir](https://originskill.ai/skills/conges-payes-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Vérifier ma fiche de paie | [`controle-fiche-de-paie-fr`](skills/controle-fiche-de-paie-fr/SKILL.md) | [voir](https://originskill.ai/skills/controle-fiche-de-paie-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Payer un apprenti ou un stagiaire | [`apprentissage-stagiaire-fr`](skills/apprentissage-stagiaire-fr/SKILL.md) | [voir](https://originskill.ai/skills/apprentissage-stagiaire-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Gérer l’arrêt maladie d’un salarié | [`arret-maladie-salarie-fr`](skills/arret-maladie-salarie-fr/SKILL.md) | [voir](https://originskill.ai/skills/arret-maladie-salarie-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Payer les heures supplémentaires | [`heures-supplementaires-fr`](skills/heures-supplementaires-fr/SKILL.md) | [voir](https://originskill.ai/skills/heures-supplementaires-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Vérifier le SMIC et ma convention | [`smic-minimum-conventionnel-fr`](skills/smic-minimum-conventionnel-fr/SKILL.md) | [voir](https://originskill.ai/skills/smic-minimum-conventionnel-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Appliquer ma convention collective | [`convention-collective-appliquer-fr`](skills/convention-collective-appliquer-fr/SKILL.md) | [voir](https://originskill.ai/skills/convention-collective-appliquer-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Verser une prime ou un intéressement | [`ppv-interessement-fr`](skills/ppv-interessement-fr/SKILL.md) | [voir](https://originskill.ai/skills/ppv-interessement-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Suivre mes obligations RH de l’année | [`obligations-rh-periodiques-fr`](skills/obligations-rh-periodiques-fr/SKILL.md) | [voir](https://originskill.ai/skills/obligations-rh-periodiques-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Franchir 11 puis 50 salariés | [`seuils-effectif-11-50-fr`](skills/seuils-effectif-11-50-fr/SKILL.md) | [voir](https://originskill.ai/skills/seuils-effectif-11-50-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Mener un entretien annuel | [`entretien-annuel-feedback`](skills/entretien-annuel-feedback/SKILL.md) | [voir](https://originskill.ai/skills/entretien-annuel-feedback?ref=github&utm_source=github&utm_medium=depot-public) |
| Recruter le bon profil | [`recruter-bon-profil`](skills/recruter-bon-profil/SKILL.md) | [voir](https://originskill.ai/skills/recruter-bon-profil?ref=github&utm_source=github&utm_medium=depot-public) |
| Préparer ma retraite de dirigeant | [`retraite-dirigeant-fr`](skills/retraite-dirigeant-fr/SKILL.md) | [voir](https://originskill.ai/skills/retraite-dirigeant-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Savoir si j’aurai droit au chômage | [`chomage-dirigeant-fr`](skills/chomage-dirigeant-fr/SKILL.md) | [voir](https://originskill.ai/skills/chomage-dirigeant-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Protéger ma santé et mon patrimoine | [`prevoyance-patrimoine-dirigeant-fr`](skills/prevoyance-patrimoine-dirigeant-fr/SKILL.md) | [voir](https://originskill.ai/skills/prevoyance-patrimoine-dirigeant-fr?ref=github&utm_source=github&utm_medium=depot-public) |

</details>

### Droit des sociétés, contrats et RGPD

Choix du statut, assemblée annuelle, cession de parts, bail commercial, conditions générales de vente, registre RGPD, Qualiopi.

<details>
<summary><b>Voir les 15 compétences</b></summary>

| Je veux | Compétence | Page |
|---|---|---|
| Choisir mon statut | [`statut-juridique-choisir-fr`](skills/statut-juridique-choisir-fr/SKILL.md) | [voir](https://originskill.ai/skills/statut-juridique-choisir-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Avoir des CGV qui tiennent | [`cgv-conformes-fr`](skills/cgv-conformes-fr/SKILL.md) | [voir](https://originskill.ai/skills/cgv-conformes-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Tenir mon assemblée annuelle (AG) | [`ag-annuelle-fr`](skills/ag-annuelle-fr/SKILL.md) | [voir](https://originskill.ai/skills/ag-annuelle-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Préparer une décision d’associés | [`pv-decisions-associes-fr`](skills/pv-decisions-associes-fr/SKILL.md) | [voir](https://originskill.ai/skills/pv-decisions-associes-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Affecter mon résultat | [`affectation-resultat-dividendes-fr`](skills/affectation-resultat-dividendes-fr/SKILL.md) | [voir](https://originskill.ai/skills/affectation-resultat-dividendes-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Mettre mon site en règle | [`mentions-legales-site-fr`](skills/mentions-legales-site-fr/SKILL.md) | [voir](https://originskill.ai/skills/mentions-legales-site-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Tenir mon registre RGPD | [`rgpd-registre-traitements-fr`](skills/rgpd-registre-traitements-fr/SKILL.md) | [voir](https://originskill.ai/skills/rgpd-registre-traitements-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Préparer mon audit Qualiopi | [`qualiopi-audit-fr`](skills/qualiopi-audit-fr/SKILL.md) | [voir](https://originskill.ai/skills/qualiopi-audit-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Préparer mon bilan pédagogique | [`bilan-pedagogique-financier-fr`](skills/bilan-pedagogique-financier-fr/SKILL.md) | [voir](https://originskill.ai/skills/bilan-pedagogique-financier-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Modifier le siège ou le dirigeant | [`formalites-modification-societe-fr`](skills/formalites-modification-societe-fr/SKILL.md) | [voir](https://originskill.ai/skills/formalites-modification-societe-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Céder ou racheter des parts | [`cession-parts-sociales-fr`](skills/cession-parts-sociales-fr/SKILL.md) | [voir](https://originskill.ai/skills/cession-parts-sociales-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Signer ou quitter un bail commercial | [`bail-commercial-fr`](skills/bail-commercial-fr/SKILL.md) | [voir](https://originskill.ai/skills/bail-commercial-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Savoir quoi construire en premier | [`prioriser-feuille-de-route`](skills/prioriser-feuille-de-route/SKILL.md) | [voir](https://originskill.ai/skills/prioriser-feuille-de-route?ref=github&utm_source=github&utm_medium=depot-public) |
| Tenir délais et budget d’un projet | [`piloter-projet-delais-budget`](skills/piloter-projet-delais-budget/SKILL.md) | [voir](https://originskill.ai/skills/piloter-projet-delais-budget?ref=github&utm_source=github&utm_medium=depot-public) |
| Agir quand mon entreprise est en difficulté | [`difficultes-entreprise-fr`](skills/difficultes-entreprise-fr/SKILL.md) | [voir](https://originskill.ai/skills/difficultes-entreprise-fr?ref=github&utm_source=github&utm_medium=depot-public) |

</details>

### Vente, prix, devis et factures impayées

Mentions d’un devis, hausse de prix, marge, objections, proposition commerciale, pénalités de retard, injonction de payer.

<details>
<summary><b>Voir les 17 compétences</b></summary>

| Je veux | Compétence | Page |
|---|---|---|
| Augmenter ses prix | [`augmenter-ses-prix`](skills/augmenter-ses-prix/SKILL.md) | [voir](https://originskill.ai/skills/augmenter-ses-prix?ref=github&utm_source=github&utm_medium=depot-public) |
| Préparer mon rendez-vous découverte | [`preparer-mon-rendez-vous-decouverte`](skills/preparer-mon-rendez-vous-decouverte/SKILL.md) | [voir](https://originskill.ai/skills/preparer-mon-rendez-vous-decouverte?ref=github&utm_source=github&utm_medium=depot-public) |
| Relancer un devis qui dort | [`relance-devis-fr`](skills/relance-devis-fr/SKILL.md) | [voir](https://originskill.ai/skills/relance-devis-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Fixer un prix qui laisse une marge | [`prix-et-marge`](skills/prix-et-marge/SKILL.md) | [voir](https://originskill.ai/skills/prix-et-marge?ref=github&utm_source=github&utm_medium=depot-public) |
| Me faire payer une facture en retard | [`relances-impayes-fr`](skills/relances-impayes-fr/SKILL.md) | [voir](https://originskill.ai/skills/relances-impayes-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Vendre à un client européen | [`tva-intracom-client-fr`](skills/tva-intracom-client-fr/SKILL.md) | [voir](https://originskill.ai/skills/tva-intracom-client-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Faire un devis avec les mentions obligatoires | [`devis-conforme-fr`](skills/devis-conforme-fr/SKILL.md) | [voir](https://originskill.ai/skills/devis-conforme-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Vérifier un client ou un fournisseur avant de signer | [`verifier-client-fournisseur-fr`](skills/verifier-client-fournisseur-fr/SKILL.md) | [voir](https://originskill.ai/skills/verifier-client-fournisseur-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Fixer mon tarif journalier | [`tarif-journalier-freelance-fr`](skills/tarif-journalier-freelance-fr/SKILL.md) | [voir](https://originskill.ai/skills/tarif-journalier-freelance-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Bien démarrer avec un nouveau client | [`onboarding-client`](skills/onboarding-client/SKILL.md) | [voir](https://originskill.ai/skills/onboarding-client?ref=github&utm_source=github&utm_medium=depot-public) |
| Garder mes clients plus longtemps | [`fideliser-reduire-attrition`](skills/fideliser-reduire-attrition/SKILL.md) | [voir](https://originskill.ai/skills/fideliser-reduire-attrition?ref=github&utm_source=github&utm_medium=depot-public) |
| Négocier un prix ou un contrat | [`negocier-un-contrat`](skills/negocier-un-contrat/SKILL.md) | [voir](https://originskill.ai/skills/negocier-un-contrat?ref=github&utm_source=github&utm_medium=depot-public) |
| Répondre aux objections d’un client | [`repondre-aux-objections`](skills/repondre-aux-objections/SKILL.md) | [voir](https://originskill.ai/skills/repondre-aux-objections?ref=github&utm_source=github&utm_medium=depot-public) |
| Écrire une proposition commerciale | [`proposition-commerciale`](skills/proposition-commerciale/SKILL.md) | [voir](https://originskill.ai/skills/proposition-commerciale?ref=github&utm_source=github&utm_medium=depot-public) |
| Rémunérer mes commerciaux | [`remuneration-variable-commerciaux`](skills/remuneration-variable-commerciaux/SKILL.md) | [voir](https://originskill.ai/skills/remuneration-variable-commerciaux?ref=github&utm_source=github&utm_medium=depot-public) |
| Prévoir mes ventes des prochains mois | [`previsions-ventes-pipeline`](skills/previsions-ventes-pipeline/SKILL.md) | [voir](https://originskill.ai/skills/previsions-ventes-pipeline?ref=github&utm_source=github&utm_medium=depot-public) |
| Fixer le prix d’un abonnement | [`prix-abonnement`](skills/prix-abonnement/SKILL.md) | [voir](https://originskill.ai/skills/prix-abonnement?ref=github&utm_source=github&utm_medium=depot-public) |

</details>

### Prospection, appels d’offres et marchés publics

Liste de prospects, publicité en ligne, DUME, DC1, DC2, mémoire technique.

<details>
<summary><b>Voir les 13 compétences</b></summary>

| Je veux | Compétence | Page |
|---|---|---|
| Savoir qui appeler en premier | [`prospects-prioritaires`](skills/prospects-prioritaires/SKILL.md) | [voir](https://originskill.ai/skills/prospects-prioritaires?ref=github&utm_source=github&utm_medium=depot-public) |
| Construire ma liste de prospects | [`liste-de-prospects-fr`](skills/liste-de-prospects-fr/SKILL.md) | [voir](https://originskill.ai/skills/liste-de-prospects-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Trouver les appels d’offres qui me correspondent | [`trouver-appels-offres-fr`](skills/trouver-appels-offres-fr/SKILL.md) | [voir](https://originskill.ai/skills/trouver-appels-offres-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Décider d’y aller sur un appel d’offres | [`appel-offres-public-fr`](skills/appel-offres-public-fr/SKILL.md) | [voir](https://originskill.ai/skills/appel-offres-public-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Monter ma candidature à un marché | [`dume-dc1-dc2-fr`](skills/dume-dc1-dc2-fr/SKILL.md) | [voir](https://originskill.ai/skills/dume-dc1-dc2-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Préparer mon mémoire technique | [`memoire-technique-marche-public-fr`](skills/memoire-technique-marche-public-fr/SKILL.md) | [voir](https://originskill.ai/skills/memoire-technique-marche-public-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Augmenter mon chiffre d’affaires | [`augmenter-chiffre-affaires-fr`](skills/augmenter-chiffre-affaires-fr/SKILL.md) | [voir](https://originskill.ai/skills/augmenter-chiffre-affaires-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Trouver des clients avec mon budget | [`plan-acquisition-clients-fr`](skills/plan-acquisition-clients-fr/SKILL.md) | [voir](https://originskill.ai/skills/plan-acquisition-clients-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Lancer une publicité en ligne rentable | [`publicite-en-ligne-fr`](skills/publicite-en-ligne-fr/SKILL.md) | [voir](https://originskill.ai/skills/publicite-en-ligne-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Tester une idée avant de la lancer | [`tester-une-idee`](skills/tester-une-idee/SKILL.md) | [voir](https://originskill.ai/skills/tester-une-idee?ref=github&utm_source=github&utm_medium=depot-public) |
| Interroger ses clients avant de construire | [`entretiens-clients-decouverte`](skills/entretiens-clients-decouverte/SKILL.md) | [voir](https://originskill.ai/skills/entretiens-clients-decouverte?ref=github&utm_source=github&utm_medium=depot-public) |
| Estimer la taille de mon marché | [`taille-de-marche`](skills/taille-de-marche/SKILL.md) | [voir](https://originskill.ai/skills/taille-de-marche?ref=github&utm_source=github&utm_medium=depot-public) |
| Lancer une offre en 90 jours | [`lancement-90-jours`](skills/lancement-90-jours/SKILL.md) | [voir](https://originskill.ai/skills/lancement-90-jours?ref=github&utm_source=github&utm_medium=depot-public) |

</details>

### Marketing, référencement Google et réseaux sociaux

Contenu pour Google, avis clients, textes de site, soldes et jeux-concours, droit de démarcher.

<details>
<summary><b>Voir les 9 compétences</b></summary>

| Je veux | Compétence | Page |
|---|---|---|
| Avis clients et visibilité locale | [`avis-clients-visibilite-locale`](skills/avis-clients-visibilite-locale/SKILL.md) | [voir](https://originskill.ai/skills/avis-clients-visibilite-locale?ref=github&utm_source=github&utm_medium=depot-public) |
| Écrire les textes de mon site qui font vendre | [`textes-site-qui-vendent`](skills/textes-site-qui-vendent/SKILL.md) | [voir](https://originskill.ai/skills/textes-site-qui-vendent?ref=github&utm_source=github&utm_medium=depot-public) |
| Utiliser images, musiques et polices sans risque | [`images-musiques-polices-droits-fr`](skills/images-musiques-polices-droits-fr/SKILL.md) | [voir](https://originskill.ai/skills/images-musiques-polices-droits-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Annoncer une promotion, des soldes ou un jeu-concours en règle | [`promotions-soldes-jeux-fr`](skills/promotions-soldes-jeux-fr/SKILL.md) | [voir](https://originskill.ai/skills/promotions-soldes-jeux-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Lancer une prospection en séquence | [`sequence-multicanale`](skills/sequence-multicanale/SKILL.md) | [voir](https://originskill.ai/skills/sequence-multicanale?ref=github&utm_source=github&utm_medium=depot-public) |
| Savoir si j’ai le droit de démarcher | [`droit-de-contacter-fr`](skills/droit-de-contacter-fr/SKILL.md) | [voir](https://originskill.ai/skills/droit-de-contacter-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Choisir mes réseaux sociaux | [`reseaux-sociaux-fr`](skills/reseaux-sociaux-fr/SKILL.md) | [voir](https://originskill.ai/skills/reseaux-sociaux-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Trouver une idée de campagne | [`idees-creatives-campagne-fr`](skills/idees-creatives-campagne-fr/SKILL.md) | [voir](https://originskill.ai/skills/idees-creatives-campagne-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Être trouvé sur Google | [`seo-contenu`](skills/seo-contenu/SKILL.md) | [voir](https://originskill.ai/skills/seo-contenu?ref=github&utm_source=github&utm_medium=depot-public) |

</details>

### Marque, positionnement et concurrence

Offre claire, étude de la concurrence, dépôt de marque.

<details>
<summary><b>Voir les 4 compétences</b></summary>

| Je veux | Compétence | Page |
|---|---|---|
| Clarifier mon offre | [`clarifier-mon-offre`](skills/clarifier-mon-offre/SKILL.md) | [voir](https://originskill.ai/skills/clarifier-mon-offre?ref=github&utm_source=github&utm_medium=depot-public) |
| Analyser ma concurrence | [`analyse-concurrence-fr`](skills/analyse-concurrence-fr/SKILL.md) | [voir](https://originskill.ai/skills/analyse-concurrence-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Positionner ma marque | [`plateforme-de-marque`](skills/plateforme-de-marque/SKILL.md) | [voir](https://originskill.ai/skills/plateforme-de-marque?ref=github&utm_source=github&utm_medium=depot-public) |
| Protéger mon nom et mon logo | [`depot-marque-fr`](skills/depot-marque-fr/SKILL.md) | [voir](https://originskill.ai/skills/depot-marque-fr?ref=github&utm_source=github&utm_medium=depot-public) |

</details>

### Dépenses, aides et rémunération du dirigeant

Salaire ou dividendes, notes de frais, indemnités kilométriques, aides à la création, formation financée par un OPCO, levée de fonds.

<details>
<summary><b>Voir les 10 compétences</b></summary>

| Je veux | Compétence | Page |
|---|---|---|
| Réduire ses dépenses | [`reduire-ses-depenses`](skills/reduire-ses-depenses/SKILL.md) | [voir](https://originskill.ai/skills/reduire-ses-depenses?ref=github&utm_source=github&utm_medium=depot-public) |
| Aides pour une entreprise déjà créée | [`aides-entreprise-existante-fr`](skills/aides-entreprise-existante-fr/SKILL.md) | [voir](https://originskill.ai/skills/aides-entreprise-existante-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Lever des fonds sans trop me diluer | [`lever-des-fonds-dilution-fr`](skills/lever-des-fonds-dilution-fr/SKILL.md) | [voir](https://originskill.ai/skills/lever-des-fonds-dilution-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Toucher les aides à la création | [`aides-creation-entreprise-fr`](skills/aides-creation-entreprise-fr/SKILL.md) | [voir](https://originskill.ai/skills/aides-creation-entreprise-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Savoir combien me verser | [`remuneration-dirigeant-fr`](skills/remuneration-dirigeant-fr/SKILL.md) | [voir](https://originskill.ai/skills/remuneration-dirigeant-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Rembourser frais et kilomètres | [`notes-de-frais-ik-fr`](skills/notes-de-frais-ik-fr/SKILL.md) | [voir](https://originskill.ai/skills/notes-de-frais-ik-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Amortir un achat | [`amortir-un-achat-fr`](skills/amortir-un-achat-fr/SKILL.md) | [voir](https://originskill.ai/skills/amortir-un-achat-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Faire financer une formation | [`opco-financement-fr`](skills/opco-financement-fr/SKILL.md) | [voir](https://originskill.ai/skills/opco-financement-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Savoir ce que chaque produit me rapporte | [`marge-par-produit-fr`](skills/marge-par-produit-fr/SKILL.md) | [voir](https://originskill.ai/skills/marge-par-produit-fr?ref=github&utm_source=github&utm_medium=depot-public) |
| Acheter ou louer un équipement | [`acheter-ou-louer-fr`](skills/acheter-ou-louer-fr/SKILL.md) | [voir](https://originskill.ai/skills/acheter-ou-louer-fr?ref=github&utm_source=github&utm_medium=depot-public) |

</details>

## Questions fréquentes

### Qu’est-ce qu’un skill Claude ?

Un dossier qui contient un fichier `SKILL.md` : une méthode que l’assistant ouvre quand votre demande la concerne. Le format est ouvert et s’appelle [Agent Skills](https://agentskills.io/specification).

### Comment installer un skill dans Claude ?

Téléchargez le fichier ZIP d’une compétence dans le [catalogue](https://originskill.ai/skills?ref=github&utm_source=github&utm_medium=depot-public), puis ajoutez-le dans Claude. Dans Claude Code, Codex ou Cursor, une seule commande suffit. [Voir les étapes](#installer-en-une-étape).

### Est-ce que ça marche avec ChatGPT ou Gemini ?

Le texte, oui : dans ChatGPT, ajoutez le fichier `SKILL.md` à un projet ou collez-le dans la conversation ; dans Gemini, joignez-le à votre question. Le service OriginSkill se branche à part ; l’état de chaque assistant est écrit [plus haut](#brancher-le-service-originskill).

### Quel skill pour la facture électronique ?

Les entreprises concernées doivent pouvoir en recevoir depuis le 1er septembre 2026. À partir du 1er septembre 2027, les PME et les micro-entreprises devront en émettre pour leurs ventes soumises à l’obligation, en général celles faites à d’autres entreprises en France. Les ventes à des particuliers n’en demandent pas : leurs données se transmettent à l’administration. Commencez par [savoir si vous êtes concerné](skills/diagnostic-facture-electronique/SKILL.md), puis [préparez votre passage](skills/facturation-electronique-2026/SKILL.md).

### Ces skills remplacent-ils un expert-comptable ou un avocat ?

Non. Ils préparent une décision, un calcul ou un document. Lisez les limites ci-dessous.

## In English

**114 free Claude skills for running a business in France.** They are written in French and cover French rules: VAT, payroll, labour law, e-invoicing, corporate tax, company law, public tenders, pricing and sales. Each skill is an open `SKILL.md` file under CC BY 4.0, for Claude, Claude Code, Codex and Cursor. Install them with `npx skills add originlabs-app/originskill`.

## Limites

Une compétence est une aide pour préparer une décision. OriginSkill ne fournit ni consultation juridique, ni expertise comptable, ni conseil fiscal personnalisé et ne se substitue à aucun professionnel habilité. Les règles changent : lisez les dates lorsqu’elles figurent en tête de la compétence et vérifiez la source avant d’agir.

Claude est un produit d’Anthropic ; ChatGPT et Codex sont des produits d’OpenAI ; Gemini est un produit de Google. OriginSkill n’est affilié à aucun d’eux.

## Signaler une erreur

Une règle fausse ou dépassée ? [Ouvrez un signalement](https://github.com/originlabs-app/originskill/issues/new) avec la compétence, la phrase et la source officielle. Ne mettez aucune donnée personnelle ni donnée de votre entreprise. Contact : support@originlabs.app.

## Licence et sources

La licence [CC BY 4.0](LICENSE) couvre les compétences des dossiers `skills` et `.claude-packs`, ce README et le fichier de crédits. Vous pouvez copier, adapter et redistribuer ces contenus, y compris à des fins commerciales.

Citez [OriginSkill](https://originskill.ai), indiquez la [licence CC BY 4.0](LICENSE) et vos modifications, et ne laissez pas croire qu’OriginSkill soutient votre usage. Conservez les mentions et liens fournis comme le prévoit la licence. Ces phrases résument la licence. En cas de différence, son texte l’emporte. Ces contenus sont fournis sans garantie dans les termes de la licence.

La licence ne couvre pas les outils de calcul, les logiciels, le connecteur, les données fournies par le service, les textes et citations de tiers (voir les [crédits](CREDITS.md)), les images et la marque OriginSkill.

Le dossier `plugin` contient le connecteur propriétaire. Il ne peut être ni copié ni modifié sans accord. Il s’installe seulement pour relier un client autorisé au service.

> Titre de la compétence : [indiquez le titre]. Compétence adaptée d’[OriginSkill](https://originskill.ai), sous [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Modifications : [décrivez vos changements].

- [Licence du connecteur](plugin/LICENSE).
- [Sources citées](CREDITS.md).
- [Historique](CHANGELOG.md).
