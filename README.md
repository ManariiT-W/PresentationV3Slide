# ZENO Signature — Performance V2 | Architecture GitHub / Vercel

Version de présentation validée par le porteur du projet. Les dix scènes sont extraites **sans modification de leur contenu** du HTML autonome Performance V2. Le moteur, les neuf transitions et les modes Auto / Qualité / Fluide restent ceux de cette version ; seul le chargement initial des fichiers a été adapté.

## Déploiement
1. Extraire le ZIP, importer le contenu à la racine d’un dépôt GitHub (conserver tous les sous-dossiers).
2. Importer le dépôt dans Vercel. Le fichier `vercel.json` définit le dossier de publication `public`, le preset Other, et aucune commande d’installation ou de compilation. Root Directory : racine du dépôt.
3. Deploy. La présentation est à `/`, le secours fixe à `/secours.html`.
4. Attendre le bouton Lancer, puis vérifier les dix diapositives et le plein écran. Pas de requête de scène supplémentaire pendant la navigation après le préchargement.

## Organisation
- `public/index.html` : accueil, navigation et structure du lecteur.
- `public/assets/css/player.css` : interface et mise en page commune.
- `public/assets/js/player.js` : préchargement, transitions, navigation et qualité.
- `public/scenes/` : dix scènes autonomes (CSS, JS et images embarqués pour préserver le rendu et le fonctionnement srcdoc). Modifier la scène concernée, pas le lecteur, pour un ajustement de contenu.
- `public/secours.html` : présentation fixe autonome.
- `vercel.json` : paramètres de publication.

## Essai local (facultatif)
Avec Python installé, à la racine : `python -m http.server 8000 --directory public`, puis ouvrir http://localhost:8000. Le lecteur modulaire nécessite HTTP ; ne pas ouvrir directement son index via file://. Pour une utilisation hors ligne sans serveur, garder le HTML autonome Performance V2 original et le fichier secours.html sur une clé USB.

## Commandes
Flèches / Page haut-bas : naviguer ; Espace : suivant ; F : plein écran ; H : masquer/afficher les commandes ; M : sommaire ; P : pause/reprise ; R : rejouer ; S : synthèse figée ; D : mesures ; Q : Auto/Qualité/Fluide ; Home/End : première/dernière.

## Confidentialité
Le portrait et les prévisions financières sont visibles dans la présentation. Ne pas publier le classeur financier source. Un dépôt GitHub privé ne rend pas automatiquement le site Vercel privé : vérifier les paramètres de protection du déploiement avant publication. Ne pas ajouter de secrets ou clés API : aucun n’est nécessaire.

## Référence
Versions : 01 V06 · 02 V02 · 03 S05.1 · 04 V03 · 05 V04 · 06 V02 · 07 V01 · 08 V02 · 09 V04 · 10 V05, optimisations Performance V2. Prévisionnel de référence : CGE_ZU_GEST1_GEST2_CGE_ZENO_V4ZU_Tahiti_Formation(1).xlsx. L'aide est conditionnelle ; le taux 26,7 % de la diapo 5 reste à confirmer dans le questionnaire original.


Finale vidéo : sur la diapo 10, attendre la fin de l’animation (environ 5 s), puis cliquer dans la porte ou appuyer sur Espace / flèche droite. S affiche immédiatement la synthèse. P : pause/reprise de la publicité. R / Échap / flèche gauche : revenir à la diapo 10. F : plein écran. Si la lecture sonore est bloquée, cliquer sur « Lire la publicité ». Film original 1920 × 1080 H.264/AAC, 10 s, sans réencodage. Slogan : Imaginez · Créez · Partagez. Les deux logos institutionnels sont inclus. Les chiffres n’ont pas été modifiés. secours.html reste une version fixe sans finale vidéo.

## Mise à jour
Conserver le dossier public complet. Faire un commit de sauvegarde avant remplacement. La finale est isolée dans assets/js/finale.js, assets/css/finale.css et assets/media. Les scènes 01–09 et le fichier de secours sont inchangés.

## Correctif V3 — lecture vidéo sur Vercel
Le clic sur la porte ou Espace appelle play() immédiatement, avec audio actif. Le MP4 V3 contient 4,8 secondes de première image fixe et de silence, puis les 10 secondes de publicité. La transition suit le temps réel du média, sans démarrer le son trop tôt. Le MP4 est H.264/AAC Full HD avec faststart. En cas de blocage, un bouton permet de reprendre. Ne pas supprimer la version locale validée. Mettre à jour index.html, assets/js/finale.js et assets/media/publicite-finale-v3.mp4 sur GitHub ; attendre le déploiement Vercel puis recharger avec Ctrl+F5.

Test V3 : Chromium avec ressources intégrées au banc de test, politique de lecture avec activation utilisateur, lancement par Espace, lecture 1920×1080 non muette sans clic supplémentaire, pause/reprise, fin et retour à la diapo 10. Hébergement Vercel réel non testé.
