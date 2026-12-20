# CAR TAB — Android Auto dans une Honda Jazz (2007)

Guide de reproduction d’un montage utilisant une Samsung Galaxy Tab 4 7.0 (SM‑T230) comme écran Android Auto, alimentée par un téléphone Android. Le dossier contient les étapes qui ont été essayées, les réglages rapportés, des diagnostics ADB pour Windows et un plan préliminaire de boîtier imprimé en 3D.

## État du projet

- **Montage Android Auto sans fil : fonctionnel lors de l’essai utilisateur.** Open Headunit a affiché Android Auto, Waze et Deezer. Après plusieurs difficultés de reconnexion, l’utilisateur a réglé l’auto-connexion puis redémarré la tablette et le téléphone; il a confirmé que la procédure fonctionnait.
- **Tableau de bord Honda personnalisé dans Open Headunit : abandonné.** Des maquettes et un patch ont été préparés. Le bouton voiture est apparu sur une version d’essai, mais n’a pas réagi au toucher. L’utilisateur a décidé de ne pas poursuivre cette intégration. Les fichiers sont rangés sous `experiments/` et `patches/` comme historique, pas comme une version à installer.
- **Boîtier et support SolidWorks : plan de départ seulement.** Aucune pièce n’est déclarée dessinée, imprimée ou validée dans la voiture. Les ouvertures et fixations doivent être mesurées sur les appareils réels.

Le statut « fonctionnel » concerne la connexion testée par l’utilisateur, pas une homologation automobile, un instrument de vitesse validé ou une garantie de reconnexion en toutes circonstances.

## Parcours rapide

1. Lire [matériel et compatibilité](docs/01-materiel-et-architecture.md).
2. Installer la version d’Open Headunit adaptée à la tablette et préparer Android Auto sur le téléphone avec le [guide de connexion](docs/03-procedure-connexion-sans-fil.md).
3. Conserver les réglages qui ont été rapportés comme efficaces dans [réglages Headunit](docs/04-reglages-headunit.md).
4. En cas de problème, suivre [dépannage](docs/06-depannage.md), puis collecter les informations avec les [commandes ADB/CMD](docs/05-commandes-windows-adb.md).
5. Pour reprendre l’idée mécanique, suivre le [plan du boîtier SolidWorks](docs/08-plan-boitier-solidworks.md) et mesurer la tablette avant fabrication.

## Table des matières

- [Matériel et architecture](docs/01-materiel-et-architecture.md)
- [Logiciels, outils et composants Android Studio](docs/02-logiciels-et-outils.md)
- [Procédure de connexion sans fil](docs/03-procedure-connexion-sans-fil.md)
- [Réglages Headunit relevés](docs/04-reglages-headunit.md)
- [Commandes Windows, CMD et ADB](docs/05-commandes-windows-adb.md)
- [Dépannage](docs/06-depannage.md)
- [Pistes, décisions et limites](docs/07-pistes-et-limites.md)
- [Plan de boîtier et support SolidWorks](docs/08-plan-boitier-solidworks.md)
- [État de validation et reprise](docs/09-validation-et-reprise.md)
- [Chronologie complète des décisions](docs/10-chronologie.md)
- [Publier dans un dépôt GitHub](docs/11-publication-github.md)
- [Sources, documentation et licences](SOURCES.md)

## Contenu des répertoires

- `docs/` : procédures et plan mécanique.
- `assets/` : propositions visuelles du tableau de bord; les valeurs visibles dans les images sont fictives.
- `experiments/` : maquette HTML de démonstration. Elle simule les données et ne lit pas le GPS ou la batterie d’une tablette.
- `patches/` : modification expérimentale du code Open Headunit. Elle n’est pas considérée fonctionnelle et n’est pas nécessaire pour établir la connexion Android Auto décrite ici.

## Confidentialité et reproduction

Ce dossier n’inclut aucun mot de passe Wi‑Fi, identifiant ADB, clé de signature, APK compilé ou chemin Windows personnel. Ne publiez pas de captures de journaux ADB sans les relire : elles peuvent contenir des noms d’appareils, adresses réseau ou données de localisation.

Les menus et versions Android changent. Les versions listées sont des relevés de cette installation, pas une recommandation de figer ces versions pour toujours. Vérifiez le guide Open Headunit et les notes de version avant un nouvel essai. Les sources sont regroupées dans [SOURCES.md](SOURCES.md).

