# État de validation et reprise

## Résultats rapportés

| Élément | État | Ce que cela signifie |
|---|---|---|
| Appairage Bluetooth Redmi ↔ SM‑T230 | Réalisé après plusieurs essais | Le téléphone apparaissait associé/connecté; les premières tentatives avaient des boucles de connexion. |
| Hotspot du Redmi rejoint par la tablette | Réalisé | L’utilisateur a constaté que la tablette était auparavant sur le Wi‑Fi domestique, puis l’a connectée au réseau du téléphone. |
| Headunit Server du téléphone + connexion Open Headunit | Réalisé | Android Auto a fini par s’afficher sur la tablette. |
| Waze et Deezer | Vus dans Android Auto | Fonctionnement visuel rapporté; la sortie audio n’est pas consignée. |
| Auto-connexion après redémarrage complet | Test réussi | L’utilisateur a redémarré le téléphone et la tablette puis confirmé : « ça fonctionne ». |
| Interface voiture | Échec fonctionnel, ensuite abandonnée | Icône affichée mais toucher sans effet. |
| Boîtier SolidWorks / impression | Pas fait | Plan paramétrique de départ seulement. |

## Refaire le montage fonctionnel

1. Utiliser la SM‑T230 avec Open Headunit publié par son projet; ne pas flasher de ROM.
2. Sur le Redmi, vérifier Android Auto, Bluetooth et hotspot.
3. Associer les appareils et accepter les demandes Android Auto.
4. Démarrer le serveur Headunit dans les options développeur Android Auto.
5. Connecter la tablette au hotspot du téléphone.
6. Dans Open Headunit, choisir la connexion Wi‑Fi liée au serveur, attendre et vérifier Waze/Deezer.
7. Activer/laisser les réglages d’auto-connexion rapportés; retenir 15 secondes de délai.
8. Redémarrer les deux appareils à l’arrêt et répéter la procédure pour contrôler la reprise.

## Reprendre l’intégration logicielle abandonnée (facultatif)

Ne pas présenter le patch du dossier comme une extension terminée. Pour relancer cette piste, commencer par un fork du dépôt Open Headunit, vérifier le commit de départ et sa licence, rétablir l’action de navigation au toucher et compiler une variante de test ayant un identifiant d’application distinct. Garder l’application fonctionnelle actuelle sur la tablette. Tester l’ouverture/retour à l’arrêt, puis les données GPS/batterie. Ne pas se fier à un compteur GPS comme instrument de conduite.

## Reprendre la conception mécanique

Utiliser le plan de [boîtier](08-plan-boitier-solidworks.md) pour bâtir une enveloppe paramétrique, mais remplacer les cotes provisoires par des mesures au pied à coulisse et gabarit. Vérifier à l’intérieur de la voiture le champ de vision, les commandes, le dégagement de la porte d’insertion à droite et la position des airbags avant de fabriquer un support final.

## Contrôle des fichiers avant publication

- vérifier que le dépôt ne contient pas `wifi.txt`, une clé de signature, un APK privé, `local.properties`, un identifiant ADB ou un journal brut;
- relire les captures d’écran pour les notifications/SSID/adresses;
- garder la maquette explicitement marquée « simulation »;
- laisser une licence claire pour les documents originaux, sans écraser la licence Open Headunit;
- publier une note de statut datée si le montage ou les versions ont évolué.

