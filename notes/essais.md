# Cinq essais de conduite sous LARP 0.9.1

| Essai | Images décodées | Faible contraste | FPS moteur médians | Différence principale |
|---|---:|---:|---:|---|
| 1 | 3 511 | 32,84 % | 27 | 1440p, DLSS Qualité, MVFG ×6 |
| 2 | 3 508 | 19,04 % | 27 | Ombres locales et herbe réduites, volumes moyens |
| 3 | 3 506 | 11,98 % | 28 | Même profil que le 2, trajet différent |
| 4 | 3 498 | 11,89 % | 28 | 40 améliorations par image, distances globale 1,5 et HD 2, seuil des petits objets 4, herbe 0,5 |
| 5 | 3 350 | 37,31 % | 36 | Rendu interne 1/1 sans DLSS ni génération, flou de mouvement réactivé |

Les essais 2 et 3 ont eu lieu dans la même session du jeu. Le premier relevé de performances est partiel, le deuxième fichier a été reconstruit sans ses horodatages originaux et la fin du quatrième est tronquée. Les réglages de Darner ne sont pas validés par ces essais.

Indicateur exploratoire sur 14 023 images. En 2560 × 1440, recadrer 1200 × 600 à partir de (680, 520). Dans cette zone, comparer trois rectangles en niveaux de gris devant et à côté du véhicule. Après lissage gaussien 3 × 3, prendre les gradients absolus Sobel X et Y à poids égaux, puis les moyennes par blocs de 40 × 40. Retenir la médiane des blocs par région et la médiane des trois régions. Seuil empirique inférieur à 3. Ce score dépend de la lumière, du décor et de la caméra. Il ne mesure pas un taux de textures manquantes.

À vérifier sur le même trajet et dans la même lumière avant de conclure. Les essais 2 et 3 montrent à quel point le parcours peut changer la mesure.
