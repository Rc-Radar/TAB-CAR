# Logiciels et outils

## Pour faire fonctionner le montage

| Logiciel / outil | Rôle | État observé |
|---|---|---|
| Open Headunit (Headunit) | Récepteur Android Auto sur la tablette | Version 4.2.2 mentionnée/relevée pendant le projet; l’interface et la connexion sans fil ont fonctionné. Utiliser la page officielle de versions pour une nouvelle installation. |
| Android Auto | Service de projection du Redmi | Présent sur le téléphone; serveur Headunit démarré depuis ses réglages développeur. |
| Waze | Navigation projetée | Vu et utilisé sur Android Auto pendant l’essai. |
| Deezer | Musique projetée | Vu et ouvert pendant l’essai. |
| Point d’accès Wi‑Fi du téléphone | Réseau de transport téléphone-tablette | Utilisé pendant l’essai. La bande n’est pas connue. |
| Bluetooth Android | Association initiale et amorce de connexion | Association téléphone/tablette requise; la connexion a d’abord bouclé, puis a fini par aboutir. |

Une capture Android Auto conservée dans l’historique affichait Android Auto **18.2.664654-release**, Waze **5.29.5.0** et Deezer **9.0.29.2**. C’est un relevé ponctuel; ne pas chercher à réinstaller exactement ces anciennes versions pour refaire le montage.

« Headunit » est parfois prononcé ou écrit « Headnet » dans la conversation. Le nom du logiciel du dépôt est **Open Headunit**.

## Pour modifier ou compiler le code Android (piste expérimentale)

La configuration observée sur le PC pendant l’installation était :

- Android Studio **2026.2.3 Patch 1 (Rabbit 3)** dans les captures;
- Android SDK Platform **Android 16 / API 36**;
- Android SDK Build‑Tools **36.0.0**;
- Android SDK Platform‑Tools **37.0.3**;
- NDK Side by side **29.0.14206865**;
- CMake **3.22.1**;
- Gradle Wrapper du dépôt **8.14.4**;
- SDK configuré par défaut sous `%LOCALAPPDATA%\Android\Sdk` dans l’installation capturée.

L’API 37 (Android 17) apparaissait déjà installée dans SDK Manager, mais la copie du projet analysée déclare `compileSdk = 36`. Ne pas confondre l’API cible avec l’API de la tablette : la tablette reste Android 4.4.2/API 19.

Dans Android Studio, ouvrir **More Actions → SDK Manager** depuis l’écran d’accueil, puis installer les composants ci-dessus. Dans **SDK Tools**, activer **Show Package Details** pour choisir les versions exactes de NDK et CMake. Android Studio et les versions du SDK évoluent : si l’une des versions exactes n’est plus disponible, ne la remplacer qu’après avoir vérifié les déclarations Gradle du commit que l’on compile.

Outils complémentaires :

- Git pour récupérer le code;
- `adb` fourni par Android SDK Platform‑Tools pour lire des informations ou transférer un APK;
- CMD ou PowerShell sous Windows;
- SolidWorks pour le boîtier — seulement si l’on reprend le projet mécanique;
- Figma a été essayé pour une maquette, mais sa proposition a été rejetée. Figma n’est pas nécessaire au fonctionnement;
- Phonebox a été mentionné comme alternative, mais aucun essai concluant ni adoption n’est documenté.

## Récupérer Open Headunit

Source et versions officielles : [github.com/andreknieriem/open-headunit](https://github.com/andreknieriem/open-headunit). Pour l’usage normal, privilégier les versions publiées par le projet. Ne télécharger un APK que depuis la page officielle des versions, et vérifier que son architecture et sa signature conviennent à la tablette.

Le README amont consulté indique une compatibilité générale à partir d’Android 4.1, mais précise Android 5.0 minimum pour la version Play Store. Comme la SM‑T230 est sous Android 4.4.2, vérifier la fiche de la version exacte avant installation et privilégier, si nécessaire, la version GitHub qui maintient la compatibilité annoncée.

Pour étudier le code depuis CMD :

```bat
git clone https://github.com/andreknieriem/open-headunit.git
cd open-headunit
git status --short
git log -1 --oneline
```

Pour reproduire la base de code consultée pendant ce projet :

```bat
git checkout 26f0f707193df21f0f75a9f6b017b23b63f576bf
```

Ce commit était une base de travail observée localement, pas une garantie qu’il corresponde à l’APK installé sur la tablette. Le patch CAR TAB est expérimental et son bouton voiture n’a pas fonctionné au toucher lors du test rapporté.

## Compilation facultative

Le dépôt décrit une compilation debug avec le flavor GitHub. Depuis la racine du dépôt sous Windows :

```bat
gradlew.bat :app:assembleGithubDebug
```

Ce guide ne présente pas la modification du tableau de bord comme compilée et validée. La tentative de remplacement a rencontré un sujet de signature d’APK; une variante a ensuite affiché le bouton, sans action au toucher. Les commandes de build ci-dessus servent à compiler Open Headunit selon le dépôt et peuvent évoluer. Consulte le README amont avant chaque nouvelle compilation.

