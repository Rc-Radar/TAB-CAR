# Plan de départ — boîtier de tablette et support Honda Jazz 2007

## 1. Objet et hypothèses

- Tablette : Samsung Galaxy Tab 4 7.0 Wi-Fi, SM-T230.
- Boîtier nu annoncé : 186,9 × 107,9 × 9,0 mm; masse 276 g.
- Montage en paysage, écran vers conducteur.
- Insertion de la tablette par le côté droit vu de face.
- Le boîtier masque la façade blanche et les touches de navigation avant; il laisse toute la surface active visible.
- Power et volume restent accessibles sur le bord long.
- Orientation réglable en lacet gauche/droite et inclinaison haut/bas. Le boîtier garde la tablette en paysage.

La Jazz 2007 utilise une planche de bord de génération antérieure à celle de la Jazz 2009. Le ProClip 854319 des Jazz 2009–2014 n’est donc pas le bon. Pour une Jazz 2007 à conduite à gauche, des références répertoriées sont le 833059 (console centrale, bloque un porte-gobelet) et le 803582 (à gauche du volant). Vérifier l’emplacement réel et la disponibilité avant achat. Le 803582 paraît peu adapté à un écran de 7 pouces s’il gêne les instruments.

## 2. Cotes paramétriques initiales

Créer ces variables globales dans SolidWorks; les valeurs marquées **à mesurer** ne sont pas prêtes pour fabrication.

| Variable | Valeur de départ | Remarque |
|---|---:|---|
| `TAB_L` | 186,9 mm | Longueur du boîtier nu |
| `TAB_H` | 107,9 mm | Hauteur du boîtier nu |
| `TAB_T` | 9,0 mm | Épaisseur nominale |
| `JEU_XY` | 0,5 mm par côté | Ajuster après mesure de la vraie tablette |
| `CAV_L` | 187,9 mm | `TAB_L + 2 × JEU_XY` |
| `CAV_H` | 108,9 mm | `TAB_H + 2 × JEU_XY` |
| `CAV_P` | 10,2 mm | Épaisseur tablette + coussin souple + jeu |
| `ECRAN_L` | 153 mm provisoire | Ouverture visible; à mesurer sur l’écran allumé |
| `ECRAN_H` | 96 mm provisoire | Ouverture visible; à mesurer sur l’écran allumé |
| `FACE_L` | 202 mm provisoire | Encombrement extérieur du masque avant |
| `FACE_H` | 122 mm provisoire | Encombrement extérieur du masque avant |
| `FACE_E` | 3 mm | Épaisseur initiale de la façade |
| `PAROI` | 2,5–3 mm | Épaisseur initiale des parois ASA |
| `ANGLE_YAW` | ±30° | Orientation conducteur/passager, valeur de départ |
| `ANGLE_PITCH` | −15° à +20° | Inclinaison verticale, valeur de départ |

Samsung donne la diagonale 7 pouces et le format 16:10, mais pas la cote mécanique exacte de la zone lumineuse. Le calcul géométrique donne environ 151 × 94 mm. L’ouverture 153 × 96 mm est seulement une première cote pour le modèle; mesurer la zone lumineuse réelle et agrandir l’ouverture si nécessaire afin de ne couper aucun pixel.

## 3. Orientation et accès aux commandes

Choisir une orientation paysage avec le bouton Accueil sur le côté gauche vu de face. Dans cette orientation, les boutons Power/Volume se retrouvent le long d’un bord long. Prévoir une fenêtre latérale dans le rail inférieur, centrée sur leur position mesurée. Ne pas mettre de patin ni de lèvre en contact avec les boutons.

Le port micro-USB, la prise casque, le lecteur microSD et les touches de façade changent de côté avec la rotation. Relever leur position sur l’exemplaire réel avant de modéliser les découpes. La documentation SM-T230 place Power et Volume sur le côté droit en portrait, le port de charge sur le bord inférieur et la prise casque sur le bord supérieur.

L’insertion par le côté droit demande environ 187 mm de dégagement libre à droite du boîtier pendant qu’on glisse la tablette vers l’intérieur. Vérifier ce couloir dans la voiture avant de choisir l’emplacement final.

## 4. Architecture mécanique proposée

```text
Jazz 2007
  └─ base véhicule dédiée ou plaque d’adaptation mesurée
      └─ pivot lacet métallique, axe vertical, serrage M6
          └─ étrier d’inclinaison métallique, axe horizontal, serrage M6
              └─ plaque arrière du berceau
                  ├─ bac arrière avec deux rails de guidage
                  ├─ tablette glissée depuis la droite
                  ├─ façade masque vissée, ouverture écran seule
                  └─ embout droit amovible avec verrou captif
```

### Berceau arrière

1. Esquisser un rectangle extérieur arrondi d’environ 202 × 122 mm. Extruder une plaque arrière de 3 mm.
2. Créer le logement intérieur de 187,9 × 108,9 mm, avec profondeur utile de 10,2 mm. Mesurer le rayon des coins de la tablette et le reprendre avec le jeu prévu.
3. Ajouter deux rails qui retiennent la tablette sur les bords longs. Interrompre le rail du côté des touches Power/Volume pour former une fenêtre d’accès. Ajouter une bande fine de TPU/silicone aux points de contact.
4. Ajouter une butée souple au fond, côté gauche, pour supprimer le jeu quand la tablette est complètement rentrée.
5. Prévoir une découpe distincte pour le câble de charge, sans le faire passer dans le rail d’insertion.

### Façade noire et cache des touches avant

1. Créer une façade de 3 mm environ, extérieurement alignée au bac.
2. Découper l’ouverture provisoire de 153 × 96 mm, centrée sur la surface active réelle. Faire un léger chanfrein vers l’arrière pour éviter que le bord du cadre fasse de l’ombre à l’écran.
3. La façade recouvre le pourtour blanc et les touches Home/Retour/Récents, mais laisse un dégagement derrière ces touches pour ne pas les maintenir appuyées.
4. Visser façade et bac avec quatre vis M3 dans des oreilles extérieures; placer les inserts et trous hors de l’enveloppe de la tablette. Ne pas utiliser les clips imprimés comme unique verrouillage en voiture.

### Fermoir d’insertion à droite

Faire un embout droit amovible, guidé dans deux rainures courtes du bac. Après insertion de la tablette, l’embout se met en place et un **M3 captif à molette** le verrouille dans un insert laiton. L’embout est la butée anti-sortie; il ne serre pas la tablette. Ajouter une encoche mesurée pour garder la prise située sur ce côté utilisable si elle tombe à cet endroit.

Ce fermoir vissé est moins rapide qu’un clip à ressort, mais il résiste mieux aux vibrations et ne dépend pas d’une languette imprimée qui pourrait fatiguer.

## 5. Réglage rigide sur deux axes

Éviter un long col de cygne. Garder la coque près de la base et utiliser deux articulations métalliques serrables :

- **Lacet (axe vertical)** : tourne vers le conducteur ou le passager, cible ±30°; rondelles de friction et vis M6 avec poignée étoile.
- **Inclinaison (axe horizontal)** : bascule l’écran vers le haut ou vers le bas, cible −15° à +20°; deux flasques latéraux, axe/vis M6 et rondelles de friction. Ajouter une graduation ou des crans si une position répétable est souhaitée.
- Ajouter des butées mécaniques pour éviter de forcer sur les câbles et pour que l’écran ne puisse pas pivoter vers la vitre.

Modéliser la plaque arrière et l’étrier autour du matériel métallique réellement choisi. Si une rotule RAM est retenue, ses trous de fixation et son encombrement doivent être modélisés depuis la pièce achetée; ne pas figer le motif avant cela.

Pour le point d’ancrage voiture, le Brodit 833059 est la piste centrale correspondant aux Jazz 2002–2008 à conduite à gauche, mais il bloque un porte-gobelet et sa plaque doit être mesurée. Modéliser une **plaque d’adaptation séparée** entre cette base et les pivots, avec paramètres de trous modifiables. Ne pas imprimer une pince qui serre une garniture du tableau de bord sans valider sa tenue et ne pas percer la voiture à cette étape.

## 6. Arbre de fonctions SolidWorks suggéré

- `00_Parametres` : variables globales, configurations `COQUE` et `TABLETTE_ENVELOPPE`.
- `01_Bac_arriere` : contour extérieur, extrusion, logement, rails, butée, fenêtres ports/boutons, oreilles et inserts.
- `02_Facade_masque` : contour, ouverture écran, chanfrein, trous M3.
- `03_Embout_droit` : languettes de guidage, encoche de connecteur, logement de vis captive.
- `04_Plaque_adaptation` : pièce séparée; motif de trous réglable selon la base achetée.
- `05_Etrier_pitch` : joues, axes M6, rondelles de friction et poignées.
- `06_Pivot_yaw` : plateau et axe vertical M6.
- `ASSEMBLAGE` : tablette simplifiée en volume de référence, bac, façade, embout, pivots, plaque voiture; mates de glissière et limites angulaires.

## 7. Matière, impression et validation

- Imprimer bac et façade en ASA noir mat, parois d’au moins 2,5 mm et renforts autour des vis. Le métal porte les efforts des pivots; l’impression maintient la tablette et cache son bord blanc.
- Ajouter des patins TPU/silicone; éviter le contact rigide direct avec l’écran ou les boutons.
- Avant une impression complète, imprimer une bande de rail et un coin de coque pour valider l’insertion et le jeu.
- Découper un gabarit carton de 202 × 122 mm et le placer au-dessus de la console. Vérifier depuis le siège conducteur : instruments visibles, détresse et clim accessibles, levier dégagé, aérateurs non obturés.
- Faire un essai d’insertion tablette débranchée, puis contrôler que le câble ne gêne ni la porte droite ni les pivots.

## Cotes à relever avant le support voiture final

1. Position et dimensions exactes de la surface lumineuse, du rayon de ses coins, et de la bordure blanche.
2. Coordonnées des boutons Power/Volume, microSD, USB, prise casque et haut-parleurs dans l’orientation retenue.
3. Photo de la console réelle de face et depuis la position conducteur; largeur/hauteur disponible devant l’autoradio et espace libre à droite pour l’insertion.
4. Mesures de la base voiture retenue (par exemple Brodit 833059) et de son motif de fixation réel.

Sources : [Samsung SM-T230 — dimensions et écran](https://www.samsung.com/sa_en/business/tablets/others/galaxy-tab-4-7-0-t230-sm-t230nykaksa/), [manuel SM-T230 — disposition des boutons et ports](https://argos-support.co.uk/storage/uploads/2629410_D001.pdf?direct=#page=7), [Brodit 833059 — Jazz 2002–2008 LHD](https://www.brodit.co.uk/brodit/vehicles/honda/jazz/proclip-for-honda-jazz-0208-lhd/16515), [Brodit 803582 — Jazz 2005–2008 LHD](https://www.brodit.co.uk/brodit/vehicles/honda/jazz/proclip-for-honda-jazz-0508-lhd/16028).
