# Publier dans son dépôt GitHub

Le dossier est déjà organisé comme un dépôt/documentation publiable. Il n’a pas été poussé sur GitHub et aucun dépôt distant n’a été créé.

## Avant la publication

1. Relire le statut du tableau de bord abandonné et vérifier qu’on souhaite publier son patch expérimental.
2. Choisir une licence pour les documents originaux CAR TAB. Aucune licence générale n’est imposée ici. Ne pas remplacer ni retirer la licence AGPL‑3.0 et les notices du projet Open Headunit.
3. Vérifier les fichiers présents : les APK, fichiers de signature, captures brutes, identifiants locaux et mot de passe Wi‑Fi ne doivent pas apparaître.
4. Si SolidWorks produit un fichier natif, retirer les propriétés qui contiennent le nom du compte Windows ou de l’auteur si le partage n’est pas souhaité. Exporter aussi un STEP/STL seulement si la pièce a réellement été mesurée et vérifiée.

## Ajouter ce dossier à un dépôt existant

Copier le contenu de `CAR_TAB_GitHub` dans le dossier du dépôt existant, puis depuis sa racine :

```bat
git status --short
git add CAR_TAB_GitHub
git diff --cached --stat
git status --short
```

Vérifier la liste préparée avant commit. Ensuite :

```bat
git commit -m "Add CAR TAB project guide"
git push
```

Si le contenu a été copié directement à la racine du dépôt, remplacer `git add CAR_TAB_GitHub` par les chemins retenus. Ne pas lancer un `git add` global avant d’avoir vérifié qu’aucun fichier personnel ou APK n’est présent dans l’arbre.

## Créer un dépôt distinct depuis ce dossier

Créer d’abord un dépôt vide depuis GitHub, sans README/`.gitignore` supplémentaire qui créerait une divergence initiale. Puis, dans CMD, depuis le dossier `CAR_TAB_GitHub` :

```bat
git init
git add .
git status --short
git diff --cached --stat
git commit -m "Add CAR TAB reproduction guide"
git branch -M main
git remote add origin https://github.com/TON-COMPTE/TON-DEPOT.git
git push -u origin main
```

Remplacer l’adresse d’exemple par celle du dépôt créé. Si `git status --short` montre un `.apk`, une clé, `local.properties`, un identifiant ou des données Wi‑Fi, arrêter avant `git commit` et retirer le fichier de l’index. Ne jamais coller un mot de passe ou jeton d’accès dans une commande enregistrée ou un fichier du projet.

## Publication d’un fork de Headunit

Le dossier CAR TAB est une documentation indépendante. Le patch Open Headunit se trouve sous `patches/` et relève du projet amont sous AGPL‑3.0. Si tu publies un fork ou une modification distribuée, respecter les obligations de la licence, garder les avis d’origine et fournir les sources correspondantes. Pour une simple documentation CAR TAB, il est plus clair de garder le dépôt Open Headunit séparé et de lier le projet amont.

