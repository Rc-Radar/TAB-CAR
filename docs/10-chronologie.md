# Chronologie des décisions

Cette chronologie distingue les essais effectués des idées qui n’ont pas été réalisées.

## 1. Choix de la tablette et de la liaison

- Projet nommé CAR TAB : recycler une Samsung Galaxy Tab 4 SM‑T230 comme écran automobile.
- La tablette était sous Android 4.4.2. Les applications modernes directement sur la tablette risquaient d’être incompatibles; Android Auto depuis le téléphone a donc été privilégié.
- Le partage d’écran Xiaomi/Interconnectivité a été évoqué pour Waze et Deezer, mais n’a pas été retenu comme solution. L’objectif est une projection Android Auto stable.
- Le téléphone Redmi Note 14 a été identifié. Il fallait savoir si son hotspot utilisait 2,4 ou 5 GHz, mais la bande n’a pas été relevée. Le SSID est simplement le nom du réseau.

## 2. Essais de jumelage et première session

- L’utilisateur a activé Wi‑Fi et Bluetooth, mais ne voyait aucune demande de connexion sur la tablette.
- Dans Android Auto de la tablette, le menu de téléphone ne montrait aucun appareil associé. Le nom vu dans Bluetooth a été décrit comme « Nelson SMT 230 ».
- L’utilisateur a ouvert les réglages Android Auto du Redmi et trouvé « associer un véhicule ». Le choix ouvrait les réglages Bluetooth.
- Le réglage du type Bluetooth « système automobile » n’a pas suffi; une vraie association a ensuite été réussie.
- Une première session a provoqué plusieurs cycles de connexion/déconnexion, avec un statut Wi‑Fi Direct actif.
- La tablette avait auparavant rejoint le Wi‑Fi de la box domestique. La rejoindre au hotspot du téléphone a fait partie de la résolution.
- Le téléphone a lancé le Headunit Server Android Auto; l’utilisateur a accepté les demandes sur le téléphone. Android Auto s’est ensuite affiché sur la tablette, avec Waze et Deezer.

## 3. Accueil et apparence

- L’utilisateur voulait une icône Headunit sur l’accueil Samsung et un accès tactile au bouton Accueil, car le bouton physique était peu pratique.
- L’option de faire de Headunit le lanceur principal et d’activer un démarrage automatique a été discutée, sans trace complète de l’état final de ces options de lanceur.
- L’utilisateur a demandé à agrandir la bande de gauche et les icônes de Headunit. Il a suggéré 82→90 pixels et environ 62 pixels pour les icônes, puis a effectué les changements lui-même. Les dimensions finales restent à mesurer.
- Un tableau de bord intégré au menu a ensuite été imaginé. Son style final souhaité était sportif et lisible : bleu sombre, chiffres or/ambre, aiguille rouge épaisse, échelle à 200 km/h, horloge, état GPS, batterie/charge, mode nuit et accès Android Auto. Distance et durée de trajet ont été écartées.

## 4. Développement expérimental et retour en arrière

- Android Studio a été installé. SDK API 36, Build‑Tools 36.0.0, NDK 29.0.14206865 et CMake 3.22.1 ont été téléchargés par SDK Manager; Platform‑Tools 37.0.3 étaient relevés dans l’environnement.
- Un patch du code Open Headunit a tenté d’ajouter une icône voiture sans libellé et un écran Honda Jazz.
- Les soucis de signature ont été évoqués lors de l’installation d’un build de test. L’icône a fini par apparaître sur la tablette, mais ne réagissait pas au toucher.
- L’utilisateur a décidé d’abandonner l’idée du tableau de bord intégré. Le patch et les maquettes sont conservés comme historique; ils ne font pas partie de la configuration fonctionnelle de base.
- Figma a été essayé pour proposer une interface, mais le rendu a été rejeté. Les maquettes issues de la direction visuelle antérieure restent dans `assets/`.

## 5. Reconnexion et succès du montage de base

- Après une autre panne de connexion, l’utilisateur a relancé le serveur Headunit; une session a finalement marché.
- Pour rendre la reprise plus fiable, l’utilisateur a indiqué avoir mis l’auto-connexion sur 15 secondes, activé la reconnexion à la dernière session et le démarrage automatique du Self Mode. Il a également rapporté le démarrage au lancement du système et à l’allumage de l’écran.
- La résolution d’affichage de Headunit était réglée sur 1080p, marqué recommandé. 2K/4K a été déconseillé pour ce montage.
- L’utilisateur a redémarré téléphone et tablette puis suivi la procédure. Il a confirmé : « ça fonctionne ! le projet est donc abouti ! » Le projet fonctionnel à cette date est la projection Android Auto sans fil, pas le dashboard personnalisé.

## 6. Piste mécanique

- Après succès logiciel, l’utilisateur a demandé un boîtier imprimé en 3D qui cache les bords blancs de la tablette, laisse la surface écran visible, garde Power/Volume accessibles, s’insère par la droite et s’oriente sur deux axes.
- Un plan paramétrique SolidWorks a été préparé pour une Jazz 2007, avec un berceau, une façade, un embout vissé et deux pivots métalliques.
- Le plan reste préliminaire : ni tablette ni voiture n’ont été mesurées physiquement dans le dossier, aucune pièce n’a été imprimée et aucune fixation n’a été essayée en roulant.

