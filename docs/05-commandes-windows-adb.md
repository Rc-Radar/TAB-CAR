# Commandes Windows, CMD et ADB

Ces commandes sont des aides de diagnostic. Elles ne remplacent pas les menus Android Auto/Open Headunit. Les sorties `adb devices` et `logcat` peuvent contenir des identifiants, noms d’appareils, adresses réseau ou informations de localisation : les nettoyer avant partage public.

## Installer Platform‑Tools dans la session CMD

Si le SDK a été installé à son emplacement par défaut :

```bat
set "PATH=%LOCALAPPDATA%\Android\Sdk\platform-tools;%PATH%"
adb version
```

Si `adb` reste introuvable, dans Android Studio ouvrir **SDK Manager → SDK Tools** et vérifier que **Android SDK Platform‑Tools** est installé. Ne recopier aucun chemin contenant le nom de compte Windows dans la documentation publique.

## Connecter et identifier sans publier l’identifiant

1. Sur la tablette, activer **Options pour les développeurs → Débogage USB**.
2. Brancher la tablette avec un câble USB de données et accepter la demande de confiance sur l’écran.
3. Dans CMD :

```bat
adb devices -l
adb shell getprop ro.product.model
adb shell getprop ro.build.version.release
adb shell getprop ro.build.version.sdk
adb shell wm size
adb shell wm density
```

Les quatre dernières commandes donnent le modèle, la version Android, l’API, la taille logique d’écran et la densité. Ne publie pas la ligne complète de `adb devices -l` si elle contient le numéro de série.

## Batterie et état réseau de base

```bat
adb shell dumpsys battery
adb shell dumpsys wifi
adb shell dumpsys bluetooth_manager
```

Ces rapports peuvent être longs. Conserver seulement les lignes nécessaires et masquer adresse MAC, SSID privé, BSSID et numéros de série. Les commandes peuvent ne pas exposer les mêmes détails sur Android 4.4 que sur les versions récentes.

## Capture d’écran

```bat
adb shell screencap -p /sdcard/cartab-screen.png
adb pull /sdcard/cartab-screen.png .
adb shell rm /sdcard/cartab-screen.png
```

La capture copiée dans le dossier courant peut contenir des notifications ou données privées; recadrer/masquer avant publication.

## Lire les paquets et versions

```bat
adb shell pm list packages | findstr /i "headunit"
adb shell dumpsys package com.andrerinas.headunitrevived | findstr /i "versionName versionCode"
```

Le nom du paquet peut varier selon le flavor ou un build de test. Remplacer le nom d’exemple par celui renvoyé par la première commande.

## Construire et installer un APK de test

Dans la racine du dépôt Open Headunit :

```bat
gradlew.bat :app:assembleGithubDebug
```

Avant toute installation, vérifier le nom du paquet, le flavor et la signature du fichier. Puis, si l’application installée a la même signature :

```bat
adb install -r "chemin-vers-app-debug.apk"
```

Si Android renvoie `INSTALL_FAILED_UPDATE_INCOMPATIBLE`, l’APK a une signature différente de celle de l’application déjà installée. **Ne pas contourner en désinstallant à l’aveugle** : cela peut supprimer les préférences/données et ne rend pas le bouton expérimental fonctionnel. Choisir un identifiant d’application de développement distinct ou conserver l’application publiée séparément. La variante expérimentale du tableau de bord est abandonnée dans ce dossier.

## Journal d’un échec

Reproduire le problème, puis enregistrer les messages :

```bat
adb logcat -d -v time > headunit-logcat.txt
```

Le journal peut contenir des données sensibles. Le garder privé; si un extrait doit être partagé, le filtrer autour de l’heure de l’échec et retirer les identifiants, numéros, adresses et données personnelles.

