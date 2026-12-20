# Matériel et architecture

## But

Réutiliser une tablette Samsung Galaxy Tab 4 7.0 Wi‑Fi comme écran pour Android Auto, sans installer une ROM personnalisée sur la tablette. Le téléphone exécute Android Auto, Waze et Deezer; la tablette exécute Open Headunit et affiche la projection.

```mermaid
flowchart LR
  Phone[Redmi Note 14\nAndroid Auto, Waze, Deezer\npoint d'accès Wi-Fi]
  Tablet[Galaxy Tab 4 SM-T230\nOpen Headunit\nécran Android Auto]
  Car[Honda Jazz 2007\nsupport mécanique à concevoir]
  Phone <-->|Bluetooth pour l'amorçage\nWi-Fi pour la projection| Tablet
  Tablet -->|boîtier et fixation réglable| Car
```

Le flux réel confirmé par l’utilisateur a utilisé le serveur Headunit intégré aux options développeur d’Android Auto, puis la connexion Wi‑Fi depuis Open Headunit. Pendant l’essai, la tablette était connectée au point d’accès du téléphone. La fréquence radio utilisée par ce point d’accès n’a pas été relevée. Une capture Wi‑Fi historique indiquait 5 500 MHz pour une connexion de la tablette, mais elle ne prouve pas la bande du partage de connexion du Redmi.

## Tablette

| Caractéristique | Valeur relevée |
|---|---|
| Modèle | Samsung Galaxy Tab 4 7.0 Wi‑Fi, SM‑T230 (ne pas confondre avec SM‑T230NU) |
| Nom de code | `degaswifi` |
| Android | 4.4.2 KitKat, API 19 |
| Écran | 7 pouces, 1280 × 800 en paysage, format 16:10 |
| Dimensions constructeur | 186,9 × 107,9 × 9,0 mm |
| Masse constructeur | 276 g |
| Connexions utiles | Wi‑Fi, Wi‑Fi Direct, Bluetooth 4.0; port micro‑USB |

Les dimensions constructeur sont celles du corps de la tablette. Elles ne donnent pas les coordonnées de l’écran lumineux, des boutons, des ports ni les rayons de coins. Ne pas s’en servir seules pour imprimer un boîtier définitif.

Le firmware relevé dans les documents est Android 4.4.2 / build `KOT49H.T230XXU0AOD2`, CSC XEF. Le relevé mémoire/stockage est historique et n’est pas utile pour dimensionner le montage. Aucun identifiant matériel ou numéro de série n’est reproduit ici.

## Téléphone

| Caractéristique | Valeur relevée |
|---|---|
| Modèle | Xiaomi Redmi Note 14 4G |
| Système | HyperOS 3 / Android 16 dans la capture transmise |
| Rôle | Serveur Android Auto, applications et partage de connexion |
| Applications vues | Android Auto, Waze, Deezer |

Les versions d’Android Auto, Waze et Deezer visibles dans une capture sont des instantanés, pas des exigences permanentes. Le téléphone a eu besoin que le mode développeur d’Android Auto soit activé pour démarrer **Start headunit server**. Cela n’implique ni root ni modification du système. Les options de développeur peuvent être désactivées dans les réglages du téléphone.

## Honda Jazz

Le véhicule est une Honda Jazz de 2007. Les photos de la conversation montrent des planches de bord de générations différentes; pour le plan du support, retenir l’année 2007 et contrôler la console réelle. Ne pas acheter ni dessiner une fixation prévue pour la génération 2009–2014 sans vérifier l’année et le côté de conduite.

Le dossier mécanique propose, à titre de point de départ, une base de console référencée pour Jazz 2002–2008 à conduite à gauche. Cette base peut occuper un porte-gobelet; sa disponibilité et sa géométrie doivent être vérifiées chez le fournisseur. Le plan détaillé est dans [08-plan-boitier-solidworks.md](08-plan-boitier-solidworks.md).

## Architecture choisie et limites

- **Téléphone ↔ tablette :** Bluetooth sert à l’association/amorce; les données de projection passent par Wi‑Fi. Le nom du réseau Wi‑Fi est son SSID. Le nom personnel du réseau n’est pas inscrit dans les fichiers publics.
- **Tablette ↔ voiture :** coque imprimée et support réglable envisagés; ce support n’a pas été fabriqué.
- **Audio :** le chemin exact vers les haut-parleurs de la voiture n’est pas consigné. À valider séparément, tablette immobile.
- **Vitesse :** le tableau de bord graphique envisagé aurait utilisé une position GPS Android récente. Ce n’est ni le compteur de la voiture ni une source validée pour la conduite.
- **Écran :** l’utilisateur a gardé 1080p comme réglage recommandé; 2K/4K n’a pas été retenu. La bande latérale a été ajustée par l’utilisateur, mais ses dimensions finales ne sont pas mesurées dans le dossier.

