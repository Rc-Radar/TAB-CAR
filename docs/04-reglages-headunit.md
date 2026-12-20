# Réglages Headunit relevés

Les valeurs de cette page sont celles que l’utilisateur a rapportées au cours du dépannage. Elles décrivent la configuration à ce moment-là; elles ne constituent pas une exportation exhaustive des réglages et peuvent avoir changé depuis.

## Connexion et relance

| Réglage affiché | Valeur rapportée | Note |
|---|---|---|
| Auto-connexion | Activée | Laisser activée pour tenter une reprise sans toucher. |
| Délai d’auto-connexion | 15 secondes | Choisi après des essais avec délai instantané. Le délai laisse au téléphone le temps de démarrer le hotspot et son serveur. |
| Reconnexion à la dernière session | Activée | Garder activée pour retrouver la session précédente. |
| Démarrage auto du Self Mode | Activé | Valeur rapportée; le montage principal était le Headunit Server du téléphone. L’essai après redémarrage a réussi avec les paramètres tels qu’ils étaient alors. |
| Démarrer au lancement du système | Activé | Valeur rapportée. |
| Attendre en arrière-plan | Désactivé | Valeur rapportée. |
| Démarrer à l’allumage de l’écran | Activé | Valeur rapportée. |
| Démarrage via Bluetooth | Non défini | Pas de déclencheur attribué. |
| Déconnexion via Bluetooth | Non défini | Pas de déclencheur attribué. |
| Déconnecter au retrait du chargeur | Non défini | Tablette, câble/accessoire et usage exact à confirmer. |
| Démarrage automatique via Wi‑Fi | Désactivé | Valeur rapportée. Ne pas activer sans cibler le SSID exact et vérifier le comportement. |
| SSID | Nom du réseau Wi‑Fi | Le SSID est le nom visible du hotspot; ne pas le confondre avec son mot de passe. Ne pas publier la valeur privée du réseau. |

## Affichage

- Résolution : **1080p, marquée recommandée** dans l’écran observé. L’utilisateur a demandé si 2K/4K valaient l’essai; il a été recommandé de conserver 1080p, car les résolutions plus élevées peuvent charger la liaison et l’appareil sans améliorer utilement ce petit écran.
- La bande latérale a été visée autour de 90 px, avec des icônes autour de 62 px, après une référence antérieure d’environ 82 px. L’utilisateur a dit avoir fait ce réglage lui-même; les valeurs finales n’ont pas été contrôlées dans un export.
- L’overlay de diagnostic (FPS, CPU, température, batterie) avait été activé puis l’utilisateur a demandé de le masquer. Son emplacement exact dans la version utilisée n’est pas consigné de façon suffisamment fiable pour donner un chemin de menu garanti.

## Paramètres avancés

Les options avancées citées pendant la conversation incluaient la réduction vidéo pour une liaison 2,4 GHz, le décodage logiciel et le mode faible latence. Leur état final et l’ensemble des options audio n’ont pas été documentés. Ne change pas ces options au hasard : d’abord conserver 1080p et les réglages de connexion qui ont permis la session. Si l’image ou le son pose un problème, changer une option à la fois, puis noter le résultat et revenir à la valeur précédente si cela empire.

## Recommandation de reprise

Conserver d’abord cette configuration connue, puis vérifier une reconnexion après un arrêt complet. N’activer le démarrage via Wi‑Fi que si Open Headunit peut cibler le réseau du téléphone et si le hotspot arrive dans le bon ordre. Le test confirmé ne prouve pas que le démarrage sera automatique quand le téléphone est éteint ou que son hotspot n’est pas encore prêt.

