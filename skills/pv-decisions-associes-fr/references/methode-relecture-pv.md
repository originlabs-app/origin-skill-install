# Méthode : relire un procès-verbal de décision

À utiliser quand un PV ou une décision de l'associé unique existe déjà et qu'on veut savoir s'il tient.
Contrôle de cohérence, pas garantie de validité : un juriste tranche les cas douteux.

1. **Identifier la société et la forme** : dénomination, forme, capital, siège, immatriculation ; comparer
   avec les faits connus (`entreprise_profil`). Un PV recopié garde souvent l'ancien siège ou l'ancien capital.
2. **Vérifier qui a décidé** : associé unique (décision écrite, pas de vote) ou associés (liste, parts,
   voix). Le total des voix du PV doit redonner le capital réparti entre les associés.
3. **Refaire le calcul** avec `decision_associes` : mêmes voix, même clause de majorité, même base. Si le PV
   dit « adoptée » et que le calcul dit l'inverse, c'est le premier point à corriger.
4. **Contrôler le mode et la forme** : assemblée (convocation en SARL quinze jours avant), consultation
   écrite ou acte unanime ; en SAS, le mode est-il prévu par les statuts ? Un acte « unanime » avec un
   associé contre ou absent n'en est pas un.
5. **Contrôler la résolution** : le texte dit-il exactement ce qui est décidé (qui, quoi, à compter de
   quand) et cite-t-il l'article des statuts modifié quand la décision les modifie ?
6. **Contrôler les mentions et le registre** : signature ; inscription au registre des décisions (relevée) ;
   mentions d'usage confirmées sur R.223-24 (SARL) ou les statuts (SAS).
7. **Lister ce qui reste** : formalités de publicité et de greffe du type de décision, non relevées ici.

Exemple : un PV de SARL nomme un gérant à « la majorité » avec 45 parts pour sur 100 et 30 contre, 25 absents.
Si la décision relève de la majorité ordinaire (à confirmer sur l'article du type de décision, non relevé),
la règle relevée (première consultation) exige plus de la moitié de toutes les parts, soit 51 : non atteinte ; une seconde consultation à la majorité des votes émis (75 votes émis, 38 requis) aurait pu
la passer, sauf clause contraire des statuts. Le PV ne doit pas dire « adoptée » sans cela.
