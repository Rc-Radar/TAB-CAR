# Procédure de connexion sans fil

La séquence ci-dessous correspond à l’essai qui a finalement fonctionné sur SM‑T230 + Redmi Note 14. Les libellés changent parfois selon la version d’HyperOS, Android Auto ou Open Headunit.

## Première association

1. Sur le Redmi, activer Bluetooth et le point d’accès Wi‑Fi. Garder l’écran déverrouillé pendant la première association.
2. Sur la tablette, activer Bluetooth et Wi‑Fi. Ouvrir les paramètres Bluetooth et associer la tablette et le Redmi depuis l’écran qui affiche réellement la demande. Si toucher le nom ne fait qu’assombrir la ligne, vérifier l’autre appareil et les demandes en attente; le type « système automobile » choisi dans la fiche d’appareil ne remplace pas l’association.
3. Accepter les demandes Android Auto affichées sur le téléphone, notamment les autorisations nécessaires à la projection. La tablette peut afficher une instruction demandant de consulter le téléphone.
4. Sur le téléphone, ouvrir les paramètres Android Auto. Si **Start headunit server** est absent, ouvrir la page de version d’Android Auto et toucher le numéro de version plusieurs fois pour faire apparaître les options développeur, puis ouvrir le menu ⋮ et lancer le serveur Headunit. Le nom exact de la commande peut varier.
5. Sur la tablette, rejoindre le point d’accès du téléphone dans **Paramètres → Wi‑Fi**. Vérifier qu’elle n’est pas restée connectée à la box de la maison. Ne jamais mettre le mot de passe du hotspot dans un fichier public.
6. Ouvrir Open Headunit sur la tablette, choisir le parcours **Wi‑Fi / Connect** correspondant au mode Headunit Server, puis attendre la négociation. Pendant l’essai, la tablette affichait « connexion à votre téléphone » et le Wi‑Fi Direct était indiqué comme actif; il faut laisser la séquence se terminer.
7. Une fois la session ouverte, vérifier Android Auto, Waze et Deezer à l’arrêt. Tester le son séparément.

Pour la première connexion, l’utilisateur avait aussi activé le mode développeur Android Auto et accepté les dialogues d’association. Il n’est pas nécessaire d’installer une deuxième application Android Auto distincte si le composant Android Auto apparaît déjà dans les réglages du téléphone.

## Démarrages suivants

1. Réveiller le téléphone, activer son hotspot et laisser Bluetooth activé.
2. Allumer la tablette et vérifier qu’elle a rejoint le hotspot du téléphone.
3. Ouvrir Open Headunit ou attendre son lancement automatique, puis utiliser Connect/Wi‑Fi si la connexion ne part pas seule.
4. Laisser jusqu’à 15 secondes à l’auto-connexion configurée; éviter de tapoter plusieurs fois pendant la négociation.
5. Sur le téléphone, si une autorisation est demandée, la valider. Vérifier que l’écran Android Auto finit par apparaître sur la tablette.

## Test propre après redémarrage

Ce test a été fait par l’utilisateur : redémarrage du téléphone et de la tablette, puis reprise de la procédure; l’utilisateur a confirmé que cela fonctionnait. Pour vérifier à nouveau :

1. À l’arrêt, redémarrer les deux appareils.
2. Attendre la fin du démarrage du téléphone, puis activer le hotspot.
3. Attendre que la tablette rejoigne le bon réseau.
4. Démarrer le serveur Headunit sur le téléphone si la reconnexion automatique ne le lance pas.
5. Ouvrir Open Headunit/Connect sur la tablette et laisser le délai réglé.
6. Noter à quel point la séquence s’arrête si elle échoue : association Bluetooth, hotspot, bouton Connect, demande Android Auto, écran noir ou projection active sans son.

## Fréquence Wi‑Fi

La fréquence du hotspot Redmi n’a pas été confirmée pendant le projet. Le nom du réseau (SSID) ne révèle pas s’il s’agit de 2,4 GHz ou 5 GHz. Pour relever la bande, regarder l’information du point d’accès dans les paramètres du téléphone si HyperOS expose ce réglage, ou vérifier les détails de la connexion sur la tablette pendant qu’elle est réellement jointe au hotspot. Ne déduire aucune bande d’une ancienne capture d’un autre réseau.

