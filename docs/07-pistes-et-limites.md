# Pistes, décisions et limites

## Décisions prises

| Piste | Décision / résultat |
|---|---|
| Open Headunit en mode sans fil | **Retenue.** Waze et Deezer ont été vus dans Android Auto sur la tablette. La connexion a fini par marcher après configuration et redémarrage complet. |
| Android Auto sur le téléphone | **Utilisé.** Le téléphone exécute Android Auto; la tablette est le récepteur. |
| Hotspot du téléphone | **Utilisé.** La tablette doit rejoindre le réseau du téléphone pour le parcours testé. Bande non relevée. |
| Mode développeur Android Auto | **Utilisé pour lancer le serveur Headunit.** Ce n’est pas un déverrouillage root. |
| Délais et reconnexion Headunit | Auto-connexion, 15 s, dernière session activée ont été rapportés; un essai après redémarrage a réussi. |
| 1080p vs 2K/4K | Conserver 1080p recommandé; 2K/4K non retenu. |
| Tableau de bord Honda dans Headunit | **Abandonné** après apparition d’un bouton voiture non cliquable. |
| Figma | Essayé pour générer une piste visuelle; résultat rejeté par l’utilisateur. Pas nécessaire. |
| Phonebox | Dépôt signalé par l’utilisateur; pas d’essai ni de décision finale consignée. |
| Interconnectivité / recopie d’écran Xiaomi | Évoquée comme alternative, mais pas retenue après réussite d’Android Auto. |
| Raccourci Headunit à l’accueil Samsung | Demandé comme confort; l’installation a ensuite continué vers Android Auto. Le statut final du raccourci de l’accueil n’est pas consigné. |
| Menu Assistant Samsung | L’utilisateur a indiqué l’avoir activé et que le menu tactile fonctionnait. |
| Headunit comme lanceur principal | Évoqué, mais adoption non confirmée. |
| ROM alternative sur SM‑T230 | Pas installée. La compatibilité des ROM citées dans les anciens documents était incertaine ou concernait parfois le SM‑T230NU. |
| Waze/Deezer installés directement sur tablette | Non retenu; tablette sous Android 4.4.2, applications modernes à vérifier et non nécessaires via projection. |
| Dashboard HTML | Maquette de navigateur seulement, pas une application tablette reliée aux capteurs. |
| Boîtier imprimé | Plan de départ créé, aucune pièce fabriquée ou testée. |

## Tableau de bord expérimental

La direction artistique demandée était un écran plein format « Tableau de bord Honda Jazz », fond bleu sombre dégradé, cadran jusqu’à 200 km/h, graduations or/ambre, aiguille rouge épaisse, heure, état GPS, batterie et voyant de charge, thème nuit automatique, bouton de retour et accès Android Auto. Distance et durée du trajet ont été écartées.

Deux images et une maquette HTML sont incluses sous `assets/` et `experiments/`. Les valeurs vues dans les maquettes (par exemple 72 km/h, 10:24, batterie 86 %) sont des exemples inventés. Le HTML ne lit rien du matériel.

Une modification native d’Open Headunit et des APK de travail ont été préparés localement. Un problème de signature s’est présenté; après installation d’une variante, l’icône voiture apparaissait mais ne répondait pas au toucher. L’utilisateur a décidé d’abandonner cette piste. Le patch inclus est donc une archive technique, **pas une version utilisable**. Les APK et clés locales ont été exclus.

## Recherches historiques non poursuivies

Les documents antérieurs mentionnaient notamment Magic Earth, Sygic, OsmAnd, Organic Maps, Maps Go, Dashline, Netodia Car, Dashwheel, CarDash, CleanDash, CarPlug, diverses ROM et Phonebox. Elles n’ont pas donné une alternative validée au montage Android Auto. Les informations de compatibilité/applications évoluent; ne réutiliser ces anciennes pistes qu’après vérification sur le modèle et la version Android concernés.

## Ce qui reste à mesurer ou décider

- bande Wi‑Fi réelle du hotspot Redmi;
- sortie audio vers la voiture;
- tenue de la connexion à long terme et après chaque type de veille;
- mesures mécaniques de l’écran, boutons et ports de la tablette;
- emplacement de fixation qui ne gêne ni la visibilité, ni les commandes, ni les airbags;
- choix de matériau et validation à chaud dans une voiture;
- licence à choisir pour les éléments originaux du dépôt CAR TAB, distincts du code Open Headunit.

Ne pas manipuler la tablette ou le téléphone en conduisant. Le tableau de bord expérimental n’est pas un compteur homologué; utiliser les instruments de la voiture pour la conduite.

