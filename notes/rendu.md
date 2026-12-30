# Rendu en conduite

## Priorité

Préserver les détails de la route, la stabilité de la végétation et des ombres. Accepter une baisse des FPS affichés quand elle améliore la qualité en mouvement. Surveiller les pauses longues séparément.

## Darner

Profil de départ orienté qualité, à valider en jeu. Le menu F10 écrit dans settings.ini et certaines préférences sont dans menu_style.ini. Les noms et les valeurs diffèrent de LARP. Lire les commentaires de la version installée avant de modifier un profil.

- 1440p, DLSS Ultra Qualité, accentuation 0,3, génération DLSS ×2 avec Streamline, Reflex Boost. Désactiver le déverrouillage forcé du multi-frame generation.
- Flou de mouvement désactivé. Détail complet, qualité des textures et du streaming sur High, 20 améliorations par image, distances bâtiments et modèles HD à 1,5, biais manuel neutre.
- Limiter à deux les véhicules HD, conserver leurs textures Ultra. Rétroviseurs et volumétrie sur Medium. Ombres locales et directionnelles RT sur Low.
- Vérifier les attentes de textures, la mémoire évincée par Windows et les temps de rendu dans les journaux natifs. Plusieurs options du moteur sont marquées expérimentales. Ce profil n’a pas encore de mesure après modification.

## LARP 0.9.1

Les quatre premiers trajets utilisaient DLSS Qualité et MVFG ×6. Le cinquième utilisait le rendu du jeu à 100 % en 1440p sans génération, avec le flou de mouvement réactivé. Ce dernier a donné davantage de FPS calculés mais davantage de zones peu contrastées. Les trajets et la lumière différaient. Impossible de conclure isolément sur le streaming ou la reconstruction.

Le profil Series X hérite des réglages avancés du jeu. Il sert de point de comparaison avec la PS5 standard. Le profil PS5 Pro du lanceur vise un autre rendu. Aucun profil testé ne justifie une équivalence exacte avec la PS5.

## Protocole de comparaison

1. Sauvegarder la configuration hors du dépôt. Confirmer le lancement avec les valeurs attendues.
2. Sur demande explicite, enregistrer uniquement la fenêtre du jeu pendant 120 secondes sans audio. Conserver les vidéos en local.
3. Refaire le même trajet avec le même véhicule, la même lumière et une vitesse comparable. Changer une seule variable par passage.
4. Distinguer FPS moteur et générés. Comparer les temps d’image et les attentes GPU, CPU et textures sur les mêmes passages. Une capture à 30 Hz ne mesure pas tous les FPS affichés.
5. Contrôler visuellement les marquages, la chaussée et les objets à distance. Un faible contraste ne prouve pas une texture manquante. Isoler d’abord le flou de mouvement, puis la génération puis le DLSS.

Selon les [notes Darner v2026.12.30.01](https://git.gtahub.st/TrustNo1/Darner/releases/tag/v2026.12.30.01), laisser les shaders se préparer avant de comparer deux trajets. Sur RTX 40, privilégier la génération ×2 car le ×3 peut produire un mouvement irrégulier. Les nouveaux journaux détaillent les images longues et les blocages du chargement du monde.

Darner officiel v2026.12.30.01 refuse MVFG dans le moteur natif, même si les commentaires d’un ancien settings.ini le proposent. Vérifier les choix dans [settings.rs](https://git.gtahub.st/TrustNo1/Darner/src/tag/v2026.12.30.01/native/crates/darner-game/src/settings.rs) et la sélection dans [generate.rs](https://git.gtahub.st/TrustNo1/Darner/src/tag/v2026.12.30.01/native/crates/darner-pc/src/render/generate.rs). Pour tester un générateur, contrôler son activation, les différences entre images successives et le rythme de présentation dans le journal natif.

Lors de la compilation locale de Darner v2026.12.30.01, DARNER_NATIVE_DIR désigne le dossier du moteur compilé et DARNER_NATIVE_LIST une liste render.pipelines compatible commençant par VICPSOS1. Sans cette dernière variable, le lanceur peut remplacer une liste copiée et accompagnée de son fichier .from par les seules données locales. Vérifier la liste après lancement et distinguer les programmes compilés sur disque de ceux déjà chargés en mémoire. Voir [build.rs](https://git.gtahub.st/TrustNo1/Darner/src/tag/v2026.12.30.01/apps/darner/build.rs) et [making.rs](https://git.gtahub.st/TrustNo1/Darner/src/tag/v2026.12.30.01/apps/darner/src/native/making.rs).

Pour tester une interpolation ×4, comparer les trois positions intermédiaires à une scène synthétique à mouvement connu. Mesurer séparément la ligne mobile, le contour de la voiture, la chaussée découverte et une ombre fixe à plusieurs vitesses. Un test Direct3D sur WARP vérifie la logique du shader. La qualité en conduite et la vitesse sur GPU nécessitent un trajet comparable.

Pour vérifier le préchargement en mémoire, contrôler la disponibilité de chaque état Direct3D demandé au démarrage avant le premier rendu. Une file vide peut encore avoir des tâches en cours chez le pilote. Attendre hors du verrou de registre, avant les évictions, et tester séparément les doublons, les échecs et les tâches déjà retirées de la file. Les états découverts plus tard en jeu ne font pas partie de cette vérification.
