# Résumé pour la session du serveur : commandes clients de montage vidéo (2026-12-18)

À coller dans la session ouverte sur le serveur (/home/ecommerce/). Complète le résumé « Montage vidéo automatique ». Lire d'abord la mémoire du projet : /home/ecommerce/.claude/projects/-home-ecommerce/memory/project_montage_video.md

## Objectif
Ouvrir le montage automatique aux clients de l'utilisateur. Aujourd'hui, le robot `montage-bot` ne traite que ses propres vidéos.
Flux visé : message WhatsApp Business -> lien vers la page vitrine Atlasaas (landing page avec choix tactiles) -> fiche de commande + vidéo -> robot de montage -> vidéo finie renvoyée au client sur WhatsApp.

## Décisions déjà prises
1. Pas de questionnaire écrit. Une page visuelle et tactile (mobile d'abord) où le client touche ses choix. Maquette (contenu validé, design à refaire dans Atlasaas) : https://claude.ai/artifact/FfaaSPjeTdwd4V28B1ys8x. Style de la maquette actuelle : noir et orange, mobile d'abord, inspiré de NextFrame (couleurs) et CreatorFlow (cartes mobiles). Sections : en-tête, exemples de montages (vignettes verticales), comment ça marche en 4 étapes, choix tactiles, envoi et récapitulatif, FAQ. Emplacements vides à remplir par l'utilisateur : logo, vidéos d'exemple, délai, retouches, tarifs. Le bouton d'envoi est une simulation. Le design final sera adapté au style d'Atlasaas.
2. Choix proposés : type de vidéo (face caméra, split screen, clonage), police des sous-titres, animations, format (post, réel, story), durée (liste de 15 s à 5 min, 90 s par défaut), raison (publication normale ou pub), vidéo à envoyer, lien d'exemple Instagram ou TikTok.
3. Pub : si la vidéo est une pub, avertir que sur Instagram la limite est de 90 s (info donnée par l'utilisateur, à vérifier avant affichage).
4. Sous-titres bilingues darija + français dans la même vidéo, voire la même phrase : une seule ligne, découpée en blocs par langue. Le surlignage suit simplement le mot au moment où il est dit, quelle que soit la langue (plus de logique droite-gauche / gauche-droite pour le surlignage). À vérifier : bon mot surligné dans une phrase mixte, et rendu du français.
5. Durée : 90 s par défaut, plafond 5 min (le plafond actuel du code est de 5 min : le garder, ajouter le choix par fiche).
6. Hébergement : la page vitrine d'un compte Atlasaas (CRM IA de l'utilisateur, fait avec Claude Code). Le code d'Atlasaas n'est pas dans la session qui a préparé ce résumé.

7. Paiement : le client paie AVANT le montage. Le robot démarre dès que la preuve de paiement est jointe. Pas de carte bancaire : virement bancaire ou transfert d'argent en agence (Cash Plus, Wafacash, etc.). Décision de l'utilisateur : dès que le client joint sa preuve de paiement sur la plateforme (capture d'écran du virement, ou photo du reçu remis par l'agence Cash Plus, Wafacash ou autre), le traitement démarre, sans validation manuelle préalable. Une IA vérifie d'abord que la preuve est bien un virement ou un reçu de transfert (montant = tarif, bénéficiaire = coordonnées affichées, date récente, preuve jamais utilisée avant), sinon le montage ne démarre pas et le client est invité à renvoyer une meilleure image. L'IA lit l'image mais ne peut pas prouver l'authenticité : conserver chaque preuve avec la commande pour un contrôle après coup. Tarifs et coordonnées de paiement : non décidés.

8. Lancement : semaine gratuite avec une publication boostée. Une seule vidéo gratuite par personne (identifiée par son numéro WhatsApp), sans paiement pour cette première vidéo ; la vidéo gratuite dure entre 30 et 45 secondes, donc 45 secondes maximum (choix de l'utilisateur : l'essai doit rester utile) ; enregistrer les numéros et la réponse « combien paierais-tu ? ». Risque : afflux sur un numéro Evolution, blocage possible par WhatsApp : prévoir un numéro de secours.

## À faire côté serveur, dans l'ordre
1. Lire la mémoire du projet et le code de `montage-bot` ; écrire le trajet exact d'une vidéo, fichier par fichier.
2. Dans Atlasaas : vérifier que la page vitrine accepte du code personnalisé (HTML/JS) et l'envoi de fichiers ; décider où la fiche de commande est stockée.
3. Définir comment la fiche arrive au robot (appel web authentifié vers le serveur de montage ; aucune clé dans la page).
4. Adapter le robot : accepter les vidéos de clients (aujourd'hui, uniquement celles de l'utilisateur), appliquer les choix de la fiche (police, animation, durée, format), renvoyer la vidéo au client.
5. Gérer les sous-titres mixtes darija + français.
6. Paiement (virement ou transfert en agence, confirmation manuelle) : prévoir sur la page l'envoi de la preuve de paiement et un statut de commande (en attente de preuve, en montage, livrée) ; ajouter l'étape de vérification par IA de la preuve (Gemini est déjà dans la pile, avec sa clé dans .env ; ne jamais l'afficher) ; transmettre la fiche au robot dès que la preuve est jugée valide, et la garder pour contrôle. Tout service payant : demander l'accord d'abord. Ne rien acheter ni activer sans l'accord de l'utilisateur.
7. Test réel avec une vidéo d'environ une minute.

## Règles à respecter
- Ne jamais afficher les clés (ElevenLabs, Gemini, Pixabay, Evolution) ; elles restent dans .env.
- Ne jamais relier le robot au numéro partagé 212625220999 (DocGCM et Sallattente).
- Ne pas toucher aux instances Evolution allordv, Allordv et sallattente.
- Demander l'accord avant tout achat ou téléchargement payant.
- Une seule action claire à la fois, simple, en précisant où l'exécuter.

## Questions encore ouvertes
- Numéro WhatsApp Business des clients : celui d'Atlasaas (décision de l'utilisateur). Numéro donné par l'utilisateur : 0660204597. Ce n'est PAS le numéro partagé 212625220999. Vérifier aussi si ce numéro est déjà relié à une autre instance Evolution avant d'y relier le robot.
- Durée maximale pour les stories ; que fait le robot si la durée de la vidéo dépasse celle choisie.
- Style de sous-titres (1 à 8) et avis sur la version 13 : toujours en attente de réponse.

## Où se trouve Atlasaas (trouvé dans l'historique d'une session de l'utilisateur, à vérifier sur le serveur)
- Dossier du projet : /home/ecommerce/projects/crm-ia (application web dans /home/ecommerce/projects/crm-ia/web).
- Page publique d'un compte (page vitrine) : route /p/<identifiant>/vitrine ; composants : web/src/components/PageView.tsx et web/src/components/cockpit/PagePreview.tsx ; routes dans web/src/app/p/.
- Source : historique de la session « Résumé Atlasaas CRM parrainage ». Cette session cloud n'a pas accès au serveur : vérifier que le dossier existe et que ces fichiers sont à jour avant de s'y fier.
