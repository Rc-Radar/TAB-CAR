# Dépannage

## La tablette et le téléphone apparaissent en Bluetooth, mais aucun écran Android Auto

1. Vérifier que le téléphone est bien associé (pas seulement visible/grisé) et que Bluetooth est actif sur les deux appareils.
2. Vérifier que le téléphone a démarré **Start headunit server** dans Android Auto Developer settings.
3. Vérifier que la tablette est connectée au hotspot du Redmi, pas à la box internet. Un SSID est le nom du Wi‑Fi; il n’indique pas la bande radio.
4. Sur la tablette, lancer Open Headunit et sa connexion Wi‑Fi/Connect. Attendre 15 secondes au minimum si ce délai est configuré.
5. Consulter le téléphone : une première session peut demander d’accepter les autorisations Android Auto. Garder les deux appareils réveillés pendant l’établissement initial.

## Bluetooth se connecte puis se déconnecte en boucle

Ce comportement a été observé au début. Ne pas tapoter en boucle sur l’appareil grisé. Confirmer l’association une seule fois depuis la demande Android; si elle n’apparaît pas, ouvrir la liste Bluetooth des appareils enregistrés et retirer seulement l’association erronée, puis refaire une association avec les deux appareils déverrouillés. Après cela, revérifier le hotspot et le serveur Android Auto.

## La tablette est connectée au Wi‑Fi, mais Headunit attend

- Comparer le SSID affiché dans les réglages Wi‑Fi de la tablette avec le nom du hotspot réellement activé sur le téléphone.
- Le hotspot et l’appareil qui le rejoint doivent être prêts avant la recherche de Headunit Server.
- Redémarrer le serveur Headunit du téléphone, puis relancer Connect sur la tablette.
- Si la tablette bascule vers le Wi‑Fi de la maison, oublier temporairement ce réseau pendant le test ou le désactiver à l’arrêt; ne pas effacer tous les réseaux par défaut.
- La fréquence du hotspot n’a pas été vérifiée pendant le projet. Ne pas supposer qu’un SSID particulier correspond au 2,4 GHz ou au 5 GHz.

## La reconnexion échoue après une longue pause ou un redémarrage

Dans l’ordre :

1. réveiller le téléphone et activer son point d’accès;
2. vérifier que le Bluetooth reste activé;
3. attendre la connexion Wi‑Fi de la tablette;
4. redémarrer le Headunit Server sur le téléphone;
5. ouvrir Open Headunit et appuyer une fois sur Connect;
6. attendre le délai d’auto-connexion configuré.

Cette séquence et un test après redémarrage complet ont fonctionné pour l’utilisateur. Elle réduit les reprises manuelles mais ne garantit pas la connexion si le système met fin au hotspot ou à l’application en arrière-plan.

## Projection active, mais écran flou ou saccadé

Garder 1080p, qui était marqué « recommandé » dans les paramètres observés. Augmenter vers 2K/4K n’a pas été retenu. Si une option avancée est testée (codec, décodage logiciel, mode faible latence, réduction vidéo sur 2,4 GHz), noter l’état initial et ne modifier qu’une option à la fois. La bande Wi‑Fi réelle doit d’abord être relevée.

## Pas de son dans la voiture

Le chemin audio final n’est pas documenté. Vérifier à l’arrêt le volume et la sortie audio d’Android Auto, de la tablette et de la voiture, puis déterminer si l’audio sort de la tablette ou de l’autoradio Bluetooth/AUX. Ne pas conclure que la projection image établit aussi le routage audio.

## Une mise à jour Android Auto change le comportement

Les modes Self‑Mode, Wireless Helper, Native et Headunit Server ne sont pas interchangeables. Lire la documentation actuelle du projet Open Headunit avant d’activer un autre mode. Le dépôt amont signale que les déclencheurs sans fil historiques peuvent être bloqués sur certaines versions récentes d’Android Auto; son guide continue de documenter Headunit Server comme une voie distincte.

