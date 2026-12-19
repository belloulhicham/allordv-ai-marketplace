# Mission pour la session du serveur : mettre la page de commande en ligne et la tester

À coller dans la session ouverte sur le serveur (/home/ecommerce/), avec resume-session-serveur.md. Priorité de l'utilisateur : d'abord une page en ligne et fonctionnelle, testée de bout en bout. La capacité de traitement et le reste viennent après.

## But de cette mission (version minimale, semaine gratuite)
Un client ouvre un lien sur son téléphone, touche ses choix, envoie sa vidéo, et reçoit la vidéo montée sur WhatsApp. Pas de paiement pendant la semaine gratuite (une vidéo offerte par personne, 45 secondes maximum) : l'étape paiement et la vérification par IA des preuves viennent dans une 2e phase.

## 1. Page de commande (dans Atlasaas)
- Projet : /home/ecommerce/projects/crm-ia, application web dans /web (probablement Next.js : à vérifier). Page vitrine existante : route /p/<identifiant>/vitrine, composants web/src/components/PageView.tsx, web/src/app/p/. Choisir la façon la plus simple de publier une page de commande à une adresse publique (page dédiée du compte, ou route à part) ; à confirmer en lisant le code.
- Contenu et ordre, d'après la maquette validée (contenu OK, design à adapter au style d'Atlasaas ; mobile d'abord) : https://claude.ai/artifact/FfaaSPjeTdwd4V28B1ys8x et notes/montage-video-demandes-clients.md.
  1. En-tête, bandeau « Semaine de lancement : 1 vidéo offerte par personne », bouton « Commencer ».
  2. Exemples de montages (emplacements vides tant que l'utilisateur n'a pas fourni de vidéos).
  3. Comment ça marche, en 4 étapes.
  4. Formulaire tactile : type de vidéo (face caméra, split screen, clonage) ; police des sous-titres (Poppins, Montserrat, Cairo, Tajawal) ; animations (mots qui surgissent, bulles et pastilles, images en rectangles, sobre) ; format (post, réel, story) ; durée (15 s à 5 min, 90 s par défaut, mais 45 s maximum pour la vidéo gratuite) ; raison (publication normale ou publicité, avec rappel de la limite de 90 s sur Instagram pour la pub) ; envoi de la vidéo ; lien d'exemple Instagram ou TikTok ; numéro WhatsApp du client.
  5. Confirmation après envoi : « Ta commande est reçue, tu recevras ta vidéo sur WhatsApp. Délai : quelques heures. »
  6. Pas de FAQ ni de tarifs tant que l'utilisateur ne les a pas fournis ; ne rien inventer (laisser les emplacements).

## 2. Réception de la commande
- Endpoint côté serveur Atlasaas : reçoit le formulaire et la vidéo (téléversement : fixer des limites de taille et de format, par exemple mp4 et mov ; refuser le reste), enregistre la commande (choix, numéro WhatsApp, lien d'exemple, chemin de la vidéo, statut : reçue, en montage, livrée, échec).
- Une seule vidéo gratuite par numéro WhatsApp (normaliser le numéro) ; refuser poliment une 2e commande gratuite ; limiter la durée de la vidéo envoyée à 45 s pour le gratuit (vérifier la durée côté serveur, pas seulement dans la page).
- Protection contre l'abus : limite de fréquence par adresse IP, taille maximale, aucune clé ni secret dans le code de la page.

## 3. Lien avec le robot de montage
- Robot : PM2 `montage-bot`, dossier /home/ecommerce/montage-video/. Lire son code d'abord. Aujourd'hui il ne traite que les vidéos de l'utilisateur reçues par WhatsApp (instance Evolution `montage`).
- Trouver la façon la plus simple de lui donner une commande venant d'Atlasaas (file existante du robot, dossier surveillé, ou petit appel web authentifié) ; appliquer les choix de la fiche (police, animation, durée, format) ; ne pas casser le fonctionnement actuel pour l'utilisateur.
- Envoi du résultat : renvoyer la vidéo finie au numéro WhatsApp du client. Vérifier quel numéro sert à l'envoi (numéro Atlasaas 0660204597 d'après la décision de l'utilisateur) et s'il est déjà relié à une autre instance Evolution avant d'y relier quoi que ce soit.

## 4. Test de bout en bout (obligatoire avant de dire que c'est prêt)
1. Ouvrir la page sur un téléphone (ou un écran mobile émulé) et vérifier l'affichage.
2. Passer une vraie commande avec une vidéo d'environ 30 à 45 secondes (par exemple samples/test.mp4), en darija puis une vidéo mêlant darija et français.
3. Vérifier : commande enregistrée, montage lancé et terminé, vidéo reçue sur WhatsApp, sous-titres corrects.
4. Tester les refus : 2e vidéo gratuite avec le même numéro, fichier trop lourd ou mauvais format, vidéo de plus de 45 s.
5. Donner à l'utilisateur l'adresse publique de la page, ce qui marche, ce qui ne marche pas, et les mesures de temps.

## Règles
- Ne jamais afficher les clés ; elles restent dans .env.
- Ne jamais relier le robot au numéro partagé 212625220999. Ne pas toucher aux instances Evolution allordv, Allordv et sallattente.
- Demander l'accord de l'utilisateur avant tout achat, abonnement ou téléchargement payant.
- Une seule action claire à la fois pour l'utilisateur, en précisant où l'exécuter.
- Si quelque chose manque dans cette mission, le dire et proposer un choix simple, ne pas improviser sur les points sensibles (numéro WhatsApp, secrets, accès publics).

## Après cette mission (phase 2, pas maintenant)
Paiement par virement ou transfert en agence avec vérification IA de la preuve, quota Gemini et abonnement ElevenLabs, catalogue WhatsApp Business, remplissage des emplacements (logo, exemples, tarifs, RIB, délai, retouches).
