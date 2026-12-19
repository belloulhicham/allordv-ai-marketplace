# Montage vidéo : système de demandes clients (note du 2026-12-18)

Source : description orale de l'utilisateur pendant un appel vocal, puis confirmée par écrit ("enregistre tout ça"). Document projet à venir, à fusionner ensuite.

## Objectif
Un système automatique pour aider à faire du montage vidéo pour des clients. Le client envoie une demande avec toutes les informations nécessaires. Il veut une vidéo pour Instagram ou ses réseaux sociaux.

## Informations à recueillir auprès du client
1. Type de vidéo : la personne face caméra, split screen, clonage, etc.
2. Sous-titres : le client choisit la police, si la vidéo est sous-titrée.
3. Animation à mettre dans la vidéo : le client la choisit.
4. Toutes les autres informations nécessaires sur les besoins de la vidéo.
5. Exemples de vidéos vues sur Instagram ou TikTok : le client envoie le lien ou la vidéo.
6. Format de publication : post, réel ou story. Le format fixe la durée visée (voir ci-dessous).

## Canal
Tout est centralisé sur WhatsApp Business, via un catalogue.

## Lien avec le projet existant
Ce système vient en amont du robot de montage décrit dans le résumé « Montage vidéo automatique » (/home/ecommerce/montage-video/, PM2 montage-bot). Il n'est pas encore relié à ce robot.

## Règles rappelées
Ne jamais afficher les clés. Ne jamais utiliser le numéro partagé 212625220999. Ne pas toucher aux instances Evolution allordv, Allordv et sallattente. Demander l'accord avant tout achat.

## Reste ouvert
Le document projet que l'utilisateur doit consulter pourra préciser ou corriger cette liste.

## Exigence importante : transcription et sous-titres bilingues (ajout)
Une même vidéo peut mélanger le français et le darija.
- La transcription doit gérer les deux langues dans la même vidéo.
- Chaque mot ou segment est détecté dans sa langue.
- Un mot arabe : sous-titre et surlignage de droite à gauche.
- Un mot français : sous-titre et surlignage de gauche à droite.
- Ne jamais mélanger les deux sens. Exemple de bug à éviter : un surlignage de gauche à droite sur du texte arabe.
- À vérifier sur le serveur : aujourd'hui, le surlignage vérifié est celui du darija, de droite à gauche. Le comportement sur le français et sur les phrases mixtes n'est pas confirmé.

## Durée selon le format (ajout)
La limite actuelle du robot est de 5 minutes, ce qui est long pour des posts, des réels ou des stories. La durée devient donc un critère du questionnaire client.
- Question au client : quel format (post, réel, story) et quelle durée visée.
- Repères donnés pendant l'appel, à confirmer : réels jusqu'à 3 minutes, mais les plus efficaces font souvent 15 à 90 secondes ; stories découpées en tranches d'environ 1 minute.
- À décider : une durée maximale par format, appliquée par le robot à la place du plafond unique de 5 minutes.

## Phrase mixte darija + français (décision)
Une même phrase contient les deux langues. Elle reste sur une seule ligne, découpée en blocs par langue : chaque bloc garde son propre sens (arabe de droite à gauche, français de gauche à droite), et le surlignage suit le sens du mot en cours.
À confirmer avec l'utilisateur : ordre d'affichage des blocs dans la ligne.

## Simplification du surlignage (décision, remplace les règles de sens ci-dessus)
Le surlignage ne dépend plus d'un sens de lecture. On surligne simplement le mot au moment où il est prononcé (exemple : dès qu'on dit « produit », le mot « produit » est surligné), quelle que soit la langue.
- Plus de logique « droite à gauche / gauche à droite » pour le surlignage.
- Le sens d'écriture ne sert plus qu'à l'affichage du texte dans la ligne (arabe et français sont gérés par le moteur de texte).
- À vérifier sur le serveur : que le mot surligné correspond bien au mot dit, y compris dans une phrase mixte.

## Durée maximale par défaut (décision)
Durée maximale par défaut d'une vidéo : 90 secondes, à la place du plafond de 5 minutes. Raison : pour booster un réel, 90 secondes est le maximum visé.
- Le questionnaire client garde la question du format (post, réel, story) et de la durée visée.
- À décider plus tard : une durée plus courte pour les stories, et ce que fait le robot si la vidéo reçue dépasse 90 secondes (refus, ou avertissement puis montage).

## Durée : 90 s par défaut, modifiable selon le client (précision)
- 90 secondes est la valeur par défaut, pas une limite fixe : elle peut être augmentée si le client le demande.
- Le questionnaire demande la raison de la vidéo (publication organique, pub, etc.).
- Si la vidéo sert à de la publicité, le client est informé que sur Instagram la durée maximale est de 90 secondes (information donnée par l'utilisateur, à vérifier selon le format et le type de pub).
- Le robot applique donc 90 s par défaut et accepte une durée plus longue quand la fiche client l'indique.

## Changement de direction : interface visuelle à la place d'un questionnaire (décision)
À l'origine, l'utilisateur ne voulait pas d'un questionnaire. Il veut une interface visuelle où le client voit les modèles de vidéos possibles et choisit en cliquant ou en touchant (mobile et tablette).
- Le client voit : les modèles de vidéo (face caméra, split screen, clonage), les polices de sous-titres, les animations, les photos, les bulles, etc.
- Il choisit en touchant ce qu'il veut, sans répondre à des questions écrites.
- Les 7 critères de la liste précédente deviennent des blocs de choix dans l'interface : type de vidéo, police, animation, format (post, réel, story), durée (90 s par défaut), raison de la vidéo (avec l'avertissement pub), et exemples (lien ou vidéo à envoyer).
- WhatsApp Business reste le canal d'entrée : le client reçoit un lien vers l'interface, puis la fiche choisie arrive au robot.
- À décider : où l'interface est hébergée et comment la fiche est transmise au robot.

## Hébergement : page vitrine Atlasaas CRM (décision)
- Atlasaas est le CRM IA de l'utilisateur pour les PME, construit avec Claude Code. Son code n'est pas dans cette session : la mise en place se fait depuis la session qui y a accès.
- Chaque compte Atlasaas peut créer une page vitrine. L'utilisateur veut l'utiliser comme landing page de son offre de montage vidéo, avec l'interface de choix visuelle et tactile, et si possible le traitement de la commande.
- Flux visé : lien WhatsApp Business -> page vitrine (offre + choix tactiles + envoi de la vidéo et des exemples) -> fiche de commande enregistrée dans Atlasaas -> transmise au robot de montage -> vidéo finie renvoyée sur WhatsApp.
- À vérifier dans le code d'Atlasaas : la page vitrine accepte-t-elle du code personnalisé (HTML/JS) et l'envoi de fichiers ? Où la fiche est-elle stockée ? Comment le robot la reçoit-il (appel web vers le serveur de montage) ?
- Règles : ne pas relier le robot au numéro partagé 212625220999 ; ne jamais exposer les clés dans la page.

## Durée : choix multiple de 15 s à 5 min (décision)
Le client choisit la durée dans une liste : 15 s, 30 s, 60 s, 90 s, 2 min, 3 min, 5 min. 90 s est présélectionné. Cela remplace la durée fixée par format. Si la vidéo est une pub et dépasse 90 s, la page prévient le client (limite Instagram indiquée par l'utilisateur, à vérifier).
Maquette (contenu validé, design à refaire dans Atlasaas) : https://claude.ai/artifact/FfaaSPjeTdwd4V28B1ys8x. Style de la maquette actuelle : noir et orange, mobile d'abord, inspiré de NextFrame (couleurs) et CreatorFlow (cartes mobiles). Sections : en-tête, exemples de montages (vignettes verticales), comment ça marche en 4 étapes, choix tactiles, envoi et récapitulatif, FAQ. Emplacements vides à remplir par l'utilisateur : logo, vidéos d'exemple, délai, retouches, tarifs. Le bouton d'envoi est une simulation. Le design final sera adapté au style d'Atlasaas.
Le plafond du robot reste donc 5 minutes, avec 90 s par défaut.

## Paiement (décision)
Le client paie avant le montage. Le robot ne démarre le montage qu'une fois le paiement confirmé.
Reste à décider : moyen de paiement (virement, carte, lien de paiement, paiement à distance ou autre), tarifs, et où le paiement est géré (Atlasaas, si la plateforme le permet). Aucun achat ni service payant ne doit être mis en place sans l'accord de l'utilisateur.

## Moyens de paiement (décision)
Pas de paiement par carte bancaire. Le client paie par virement bancaire, ou par transfert d'argent dans une agence (Cash Plus, Wafacash, etc.).
Conséquence proposée, à valider par l'utilisateur : ces paiements ne se confirment pas automatiquement. Le client envoie une preuve de paiement (photo du reçu ou du virement) sur la page ou sur WhatsApp, l'utilisateur la vérifie, puis valide la commande, et seulement alors le robot démarre le montage.
À définir : coordonnées à afficher au client (RIB, nom et numéro pour le transfert), tarifs, et où la validation se fait (Atlasaas ou un message WhatsApp).

## Preuve de paiement (décision)
- Paiement par virement : le client envoie une capture d'écran du virement.
- Paiement par transfert en agence (Cash Plus, Wafacash, etc.) : le client envoie une photo du reçu de transfert.
La page de commande a une étape « Paiement » avant le récapitulatif : tarif, choix virement ou transfert, coordonnées à afficher (à définir), et envoi de la preuve. Le montage commence après vérification et validation par l'utilisateur.

## Démarrage du montage (décision, remplace la validation manuelle proposée plus haut)
Le reçu remis par l'agence (Cash Plus, Wafacash ou autre) ou la capture du virement est joint par le client sur la plateforme. Dès que la preuve est jointe, le traitement peut commencer : pas de validation manuelle préalable.
Point d'attention : sans vérification, une fausse preuve déclenche un montage. À décider : garder la preuve avec la commande pour contrôle après coup, et vérifier les paiements régulièrement.

## Vérification de la preuve par IA (décision)
Quand le client joint sa preuve, une IA vérifie automatiquement que c'est bien une capture de virement ou un reçu de transfert, avant de lancer le montage.
Contrôles proposés (à valider) :
- le document est bien un reçu ou un virement, pas une autre image ;
- le montant correspond au tarif de la commande ;
- le bénéficiaire (nom, numéro ou RIB) correspond aux coordonnées affichées ;
- la date est récente ;
- la même preuve n'a pas déjà servi pour une autre commande (comparaison d'une empreinte de l'image).
Si la preuve est refusée ou douteuse : le montage ne démarre pas, le client reçoit un message clair pour renvoyer une meilleure image, et l'utilisateur est prévenu.
Limite à garder en tête : l'IA lit l'image, elle ne contacte pas la banque ni l'agence. Une image falsifiée peut passer. Conserver chaque preuve pour contrôle après coup.
Outil : Gemini est déjà utilisé dans le montage (clé dans .env) ; à confirmer côté serveur s'il convient ou si un autre modèle est préférable. Tout service payant nécessite l'accord de l'utilisateur.

## Lancement : semaine gratuite (décision)
Pour attirer du trafic, la plateforme est gratuite pendant une semaine, avec une publication boostée.
- Une seule vidéo gratuite par personne. La personne est reconnue par son numéro WhatsApp (contournable avec un autre numéro : à garder en tête).
- Chaque montage coûte de l'argent : la vidéo gratuite est limitée à une durée courte : entre 30 et 45 secondes, donc 45 secondes maximum (choix de l'utilisateur : l'essai doit rester utile).
- Pendant la semaine, récolter les numéros et demander à chaque client combien il paierait.
- Risque : afflux de messages sur un numéro relié à Evolution (API non officielle), WhatsApp peut le bloquer. Préparer un numéro de secours.
- Pendant la semaine gratuite, l'étape paiement ne s'applique pas à la première vidéo ; elle reste pour les suivantes.

## Coût mesuré et durée du lancement (test du 2026-12-19)
Test réel sur 45 secondes (samples/test.mp4) : transcription ElevenLabs environ 0,005 $, 1 requête Gemini (gemini-flash-lite-latest, 1 124 tokens), 6 photos Pixabay, 154 s de travail serveur au total (environ 2,6 s de serveur par seconde de vidéo). Serveur : 2 cœurs, 8 Go de RAM, un montage à la fois (file d'attente déjà dans le robot).
- Coût d'API : environ 0,005 $ par vidéo de 45 s, soit moins d'un dollar pour 100 vidéos gratuites (selon le tarif de l'abonnement ElevenLabs ; le solde exact reste à relever sur elevenlabs.io avant et après un montage).
- Limite réelle : le serveur. 100 vidéos demandées en même temps = environ 4,3 heures de calcul.
- Décision : lancement gratuit d'une semaine, limité à environ 20 vidéos gratuites par jour au début, annoncer un délai d'attente aux clients.
- À vérifier : quota gratuit journalier de Gemini Flash-Lite ; abonnement ElevenLabs (le plan gratuit est réservé à un usage non commercial) ; charge sur le serveur si Atlasaas tourne en même temps ; sous-titres sur phrases mixtes darija et français.
