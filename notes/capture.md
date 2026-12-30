# Capture de jeu sous Windows

Sur demande explicite, cibler la fenêtre du jeu par son handle. Ne pas élargir au bureau. Utiliser une durée bornée, sans audio. Conserver les médias localement.

- FFmpeg avec gfxcapture et h264_nvenc, 30 Hz pour limiter la charge, MP4 fragmenté toutes les deux secondes. Laisser le temps de finaliser et vérifier le décodage complet. Le dernier fragment peut être incomplet.
- Avec Start-ThreadJob, passer le chemin absolu du script en argument puis exécuter le fichier. Un bloc lancé sans chemin peut laisser PSScriptRoot vide et perdre le CSV. Vérifier les premières lignes dès le départ.
- Aligner les horodatages UTC de la capture, des compteurs et des journaux. Les nombres décimaux locaux peuvent utiliser une virgule. Séparer FPS moteur, FPS avec génération et cadence du fichier.
- LARP utilise LARP_STALL_S pour le seuil de diagnostic. Une seconde permet de rechercher les pauses brèves. Vérifier les heures avant d’attribuer une alerte au trajet. Une pause vidéo seule ne suffit pas.
- Darner consigne dans ses journaux natifs les attentes de textures, la mémoire évincée et les temps de trame. Vérifier le profil effectivement chargé après redémarrage.
