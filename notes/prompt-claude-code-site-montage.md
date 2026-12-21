Tu travailles sur mon serveur (/home/ecommerce/). Mission : finaliser et mettre en ligne le site de montage vidéo, fonctionnel et testé de bout en bout. C'est la phase 1. La liaison avec Atlasaas (phase 2) et la campagne pub (phase 3) viendront après : ne les fais pas maintenant.

## Avant de coder
1. Lis la mémoire du projet : /home/ecommerce/.claude/projects/-home-ecommerce/memory/project_montage_video.md, et le code du robot dans /home/ecommerce/montage-video/ (processus PM2 montage-bot).
2. Pose-moi ces questions, une à la fois, et attends mes réponses : le nom de l'offre ou de la marque (sinon propose un nom provisoire) ; l'adresse du site (par exemple un sous-domaine de gestcompta.com) ; le numéro WhatsApp qui enverra les vidéos aux clients (décision actuelle : 0660204597, à vérifier qu'il n'est relié à aucune autre instance Evolution).
3. Propose-moi ensuite un plan court (fichiers, technologie, hébergement, comment la commande arrive au robot) et attends mon accord.

## Ce que le site doit faire
Un client ouvre le site sur son téléphone, touche ses choix, envoie sa vidéo, et reçoit la vidéo montée sur WhatsApp.

Page unique, mobile d'abord, style noir et orange (fond très sombre, accent orange, gros boutons tactiles de 44 px minimum), en français :
1. En-tête avec le logo (emplacement si je ne l'ai pas fourni) et un bouton « Commander ».
2. Bandeau « Semaine de lancement : 1 vidéo offerte par personne ».
3. Titre et phrase d'accroche : vidéo brute envoyée, coupée, sous-titrée, habillée, renvoyée sur WhatsApp, prête pour Instagram, TikTok ou une pub. Mention « Darija et français, sous-titres mot par mot ».
4. Exemples de montages : vignettes verticales qui défilent (emplacements vides tant que je n'ai pas fourni de vidéos).
5. Comment ça marche, en 4 étapes : choisis ton style, envoie ta vidéo, on la monte, tu la reçois sur WhatsApp.
6. Formulaire tactile (cartes à toucher, pas de listes déroulantes) :
   - type de vidéo : face caméra, split screen, clonage ;
   - police des sous-titres, avec aperçu : Poppins, Montserrat, Cairo (arabe), Tajawal (arabe) ;
   - animations : mots qui surgissent, bulles et pastilles, images en rectangles, sobre ;
   - format : post, réel, story ;
   - durée : 15 s, 30 s, 60 s, 90 s, 2 min, 3 min, 5 min (90 s par défaut) ; la vidéo gratuite dure 45 s maximum ;
   - raison : publication normale ou publicité ; pour une publicité, afficher que sur Instagram la durée maximale est de 90 secondes ;
   - envoi de la vidéo (mp4 ou mov, 100 Mo maximum, avec barre de progression) ;
   - lien d'exemple Instagram ou TikTok (facultatif) ;
   - numéro WhatsApp du client (obligatoire, format marocain accepté) ;
   - récapitulatif des choix, puis bouton « Envoyer ma commande ».
7. Après l'envoi : « Commande reçue. Tu recevras ta vidéo sur WhatsApp. Délai : quelques heures. »
8. Pas de tarifs, de FAQ inventée ni de faux témoignages : laisse des emplacements tant que je n'ai rien fourni.

## Côté serveur
- Réception de la commande : enregistrer les choix, le numéro (normalisé), le lien d'exemple, le fichier vidéo, la date, et un statut (reçue, en montage, livrée, échec).
- Règles de la semaine gratuite, vérifiées côté serveur et pas seulement dans la page : une seule vidéo gratuite par numéro WhatsApp ; 45 s maximum ; 100 Mo maximum ; formats mp4 et mov. Messages de refus clairs.
- Limite de taille cohérente sur tout le trajet (page, application, serveur web comme nginx), sinon le message « Vidéo trop lourde pour l'envoi » revient.
- Protection : limite de fréquence par adresse IP, aucune clé ni secret dans la page, fichiers hors du dossier public.
- Liaison avec le robot : la commande entre dans la file d'attente existante du robot (un montage à la fois : le serveur a 2 cœurs). Les choix de la commande sont appliqués au montage. Ne casse pas le fonctionnement actuel du robot pour mes propres vidéos.
- Envoi du résultat : vidéo finie envoyée au numéro WhatsApp du client, puis statut « livrée ». En cas d'échec : statut « échec » et je suis prévenu.
- Prépare la phase 2 sans la coder : chaque commande a un identifiant unique et un statut, pour pouvoir plus tard créer un contact et une affaire dans Atlasaas par son API ou un webhook.

## Test obligatoire avant de dire que c'est prêt
1. Le site s'affiche bien sur un téléphone (ou un écran mobile émulé) : vérifie avec une capture.
2. Une vraie commande avec une vidéo de téléphone de 34 Mo et 45 s : commande enregistrée, montage fait, vidéo reçue sur WhatsApp, sous-titres corrects.
3. Une vidéo qui mélange darija et français : le mot surligné est bien le mot prononcé.
4. Les refus : deuxième vidéo gratuite avec le même numéro, fichier de plus de 100 Mo, mauvais format, vidéo de plus de 45 s.
5. Donne-moi l'adresse du site, ce qui marche, ce qui ne marche pas, et le temps de traitement mesuré.

## Règles
- Ne jamais afficher les clés (ElevenLabs, Gemini, Pixabay, Evolution) : elles restent dans .env.
- Ne jamais relier quoi que ce soit au numéro partagé 212625220999 (DocGCM et Sallattente).
- Ne pas toucher aux instances Evolution allordv, Allordv et sallattente.
- Demande mon accord avant tout achat, abonnement, nom de domaine ou téléchargement payant.
- Ne touche pas au code d'Atlasaas dans cette mission.
- Donne-moi une seule action claire à la fois, simple, en précisant où l'exécuter.
- Si quelque chose manque ou bloque, dis-le et propose un choix simple au lieu d'improviser.
