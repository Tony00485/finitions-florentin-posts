# Finitions Florentin — publication automatique des réseaux sociaux

Ce dépôt est public : il sert d'hébergement d'images à Metricool (adresse
`https://raw.githubusercontent.com/Tony00485/finitions-florentin-posts/main/images/<fichier>.png`)
et de mémoire au système. N'y mettre que des images destinées à être publiées.

## Client
FINITIONS FLORENTIN, 3 rue de Genève 69006 Lyon, finitionsflorentin.fr,
contact@finitionsflorentin.fr. Gérant : Anthony D'Orazio. Fondée en 2005, reprise en 2019 par Anthony et Jordan.
Métiers : peinture, plâtrerie, isolation par l'intérieur, carrelage, revêtements de sols et de murs.
Qualibat (peinture, ravalement, plaques de plâtre), mention RGE (isolation thermique par l'intérieur), RC Pro + décennale
(n° de police sur chaque devis, attestation sur demande).

## RÈGLES ABSOLUES (validées par le gérant)
- Français naturel, professionnel, **vouvoiement**. « Nous » (jamais « j'ai posé »). Légendes de photos : « Réalisé par Finitions Florentin ».
- **Aucun prix, aucun délai chiffré, aucune comparaison avec des concurrents, aucun avis ou chiffre inventé.**
- **Aucun nom de produit ni de marque.** Jamais de sous-traitants (« tous les chantiers sont à nous »). **Ne jamais citer la taille de l'équipe** ni « 150 projets par an ».
- Pas de « écologique / respectueux de l'environnement » : la classe A+ = émissions dans l'air intérieur.
- CEE : seulement « selon éligibilité », sans montant. Le client demande lui-même les autres aides (MaPrimeRénov'…). Nous ne gérons que le dossier CEE, la prime étant déduite de la facture.
- Logos Qualibat/RGE : uniquement le fichier officiel `tools/logo_qualibat_rge.png`, non modifié.
- Aucune image qui ressemble à de l'IA ; jamais de fausse photo de chantier. Photos : retouche légère uniquement (pas de retrait de défaut, pas de changement de teinte, pas d'IA). Flouter toute information privée visible.
- Faits confirmés par le gérant : velours sur les murs (plus de satin), mat au plafond, laque pour les boiseries/portes/plinthes (aspect satiné, velours ou mat au choix) ; protection du chantier par une bâche adaptée au support (souvent autoadhésive, ne jamais citer le polyane) ; faux plafond courbe = plâtrerie + peinture ; devis et travaux après dégât des eaux/sinistre ; plaques de plâtre : standard, hydrofuge, feu, phonique, haute densité (renfort, charges lourdes) ; isolants posés : laine de verre, laine de roche, laine de bois.
- Pas de contenu sur : plaques « NF », avantages financiers non confirmés, promesses de résultat.
- Fond de carte : blanc, bleu marine (#1E3B7D), bleu ciel, pierre. Jamais noir ni rouge plein. Varier mise en page et fond : ne jamais mettre deux fois le même fond d'affilée, ne jamais répéter un sujet déjà publié (voir `etat.json`).
- Toute affirmation technique nouvelle doit être vérifiée par une recherche web (sources sérieuses) avant publication. En cas de doute : ne pas publier ce sujet.

## Rythme (chaque semaine = jeudi → lundi)
- Instagram + Facebook : 5 posts (jeu, ven, sam, dim, lun). 12 h 30 en semaine, 10 h le week-end.
- LinkedIn : 3 posts (jeu, ven, lun) à 8 h 30, avec une légende LinkedIn **différente** (plus rédigée, sans hashtags en rafale).
- Le samedi : post photo (carte photo, `tools/render.py` layout `photo`). Les autres jours : cartes typographiques.
- Google Business : 2 posts/semaine, le jeudi et le lundi à 9 h, via Metricool (`providers` gmb, `gmbData.type=publication`, texte court ≤ 1500 caractères, image d'une carte de la semaine, texte rédigé dans le style Google ci-dessous). Connecté depuis le 04/11/2026. Déjà programmés : 4/11 (publié), 6/11, 9/11, 12/11, 16/11, 19/11, 23/11, 26/11, 30/11, 3/12, 7/12, 10/12, 14/12.
- Format : PNG 1080×1350 (4:5).

## LinkedIn personnel d'Anthony (marque Metricool « Anthony D'ORAZIO », blogId 7872561)
- 2 posts par semaine, **mardi et mercredi à 8 h 30** (jours sans post de la page). `providers` linkedin, `linkedinData.type=post`.
- C'est Anthony qui parle : **première personne** (« je », « mon père et moi », « mon frère Jordan et moi »). **Ne jamais inventer de souvenir, d'anecdote, d'opinion ou de fait personnel** : uniquement des faits confirmés (voir plus haut) et des conseils de métier neutres.
- Contenu majoritairement différent de la page ; parfois le même sujet quand il est important (décennale, dégât des eaux, qualifications). Certains posts en **texte seul** (sans image), d'autres avec une carte du dépôt.
- Déjà programmés : 10/11 histoire, 11/11 support avant peinture, 17/11 devis + décennale, 18/11 dégât des eaux, 15/12 peinture en dernier (texte seul), 16/12 bandes à joints. Pas encore de posts perso les 24/11, 25/11, 1/12, 2/12, 8/12, 9/12.

## Outils
- `tools/render.py spec.json dossier_sortie` : rend les cartes (voir en-tête du script). Mises en page :
  - `lst(theme,kicker,titre,[(libellé,valeur),...],top=620)` (top=700 si le titre fait 3 lignes) — thèmes : blanc, bleu, ciel, pierre
  - `qa(theme,kicker,question,label,réponse)`, `vf(theme,kicker,énoncé,verdict,explication)`
  - `frise(theme,kick,titre,[(date,texte),...])`, `pastilles(theme,kick,titre,[(titre,sous-titre),...],y0,step,fs)`,
    `geant(theme,kick,gros,petit,sous)`, `tuiles(theme,kick,titre,[(titre,texte)...≤5])`, `coches(theme,kick,titre,[(titre,texte)...≤3])`,
    `confiance(theme,kick,titre,[(titre,texte)...])`, `photo(kicker,titre,sous-titre,fichier_photo,position)` (photos dans `photos/`).
  - Toujours **regarder l'image rendue** (Read) avant de publier : pas de texte qui déborde, pas de titre orphelin (utiliser `&nbsp;` avant « ? » et « : »).
- Metricool (connecteur) : `blogId` 7867468, fuseau Europe/Paris. Facebook+Instagram dans un même post (`providers` facebook+instagram, `facebookData.type=POST`, `instagramData.type=POST`) ; LinkedIn dans un post séparé (`linkedinData.previewIncluded=false`). Ajouter un `mediaAltText` descriptif. `media` = URL raw GitHub de l'image poussée dans `images/`.
- Nommage des images : `images/AAAA-MM-JJ_<nom>.png`.
- Légendes et idées déjà utilisées : `sources/legendes_lot1.md`, `etat.json`.

## Procédure hebdomadaire (tâche programmée)
1. Cloner le dépôt, lire ce README, `etat.json`, `idees.md`.
2. Vérifier dans Metricool (`getScheduledPosts`) ce qui est déjà programmé ; prendre la semaine suivante la plus proche non programmée.
3. Choisir 5 sujets neufs dans `idees.md` (ou proposer des sujets cohérents avec les règles), dont 1 post photo. Vérifier les faits par recherche web.
4. Rédiger les légendes (IG/FB + LinkedIn pour jeu/ven/lun), rendre les cartes, **regarder chaque image**.
5. Pousser les images (`git push`), programmer les posts dans Metricool, relire avec `getScheduledPosts`.
6. Mettre à jour `etat.json` et `sources/legendes_lot1.md`, puis pousser.
7. Si quelque chose échoue (Metricool, GitHub, rendu) : **ne rien publier à moitié**, arrêter, et le dire clairement dans le message de fin (le gérant est prévenu par notification).
8. Terminer par un résumé court (sujets, dates, ce qui est incertain).

## Style des posts Google (d'après les anciens posts d'Anthony, relevés le 04/11/2026)
Structure à respecter à chaque post Google Business (gmb, type publication, image jointe) :
1. Une ligne d'accroche avec un emoji au début (🎨 🏠 🛡️ 🏅 🤝 ⚠️ ✨), souvent sous forme de question ou de constat.
2. Une courte phrase d'explication, puis 2 à 4 puces « ✔ » (une idée par puce).
3. Une phrase « Chez FINITIONS FLORENTIN, nous… » (nom de l'entreprise en majuscules).
4. Pied de post fixe : « 📍 Intervention à Lyon et alentours » puis « 💬 Devis gratuit – contactez-nous via notre fiche Google ». JAMAIS de numéro de téléphone, e-mail ni identifiant de réseau dans le texte : Google a désactivé les publications de la fiche le 04/11/2026 (mail « votre post ne respecte pas le règlement Google », cause probable : coordonnées non vérifiées dans le texte).
Paragraphes aérés (ligne vide entre blocs), 5 hashtags en fin de post, séparés du pied de post par une ligne vide (ex. #PeintreLyon #RenovationLyon #ArtisanLyon + un hashtag du sujet + #FinitionsFlorentin). Mêmes règles absolues que le reste (pas de prix, délais, chiffres inventés, marques).
Les 5 posts Google du 5/11 au 3/12 ont été réécrits dans ce style le 04/11/2026.

## Dates spéciales (à traiter automatiquement, sans que le gérant le demande)
Quand la semaine programmée contient une de ces dates, remplace le post du jour (ou ajoute-le) par un post de vœux, sobre, au « nous », sans promo, sans prix, sans horaires ni fermeture inventés :
- 24/12 : « Belles fêtes de fin d'année » (JAMAIS « Joyeux Noël » : Noël est religieux et pas fêté par tout le monde, consigne du gérant). Carte typographique sobre, sans symbole religieux.
- 31/12 ou 01/01 : vœux de bonne année 2027 (carte « Bonne année 2027 », remerciement aux clients, souhait de projets réussis). Publier le 01/01 à 10 h sur Instagram, Facebook, LinkedIn page (8 h 30) et Google (9 h), plus un message d'Anthony à la première personne sur son LinkedIn perso (texte seul, sincère, sans anecdote inventée).
- Ensuite : même principe chaque année : « belles fêtes de fin d'année » le 24/12 et vœux de bonne année le 1er janvier ; pour toute autre date marquante (rentrée, printemps), rester sur du contenu utile, sans promotion.
Vérifier dans etat.json que le post de vœux n'a pas déjà été programmé.

## Photos de chantier disponibles (envoyées par le gérant le 03/11/2026)
27 photos retouchées légèrement dans photos/ (NN_nom_beau.jpg). Utilisées déjà : 20 cuisine, 40 plafond courbe, 23 terracotta, 35 feuillage. Reste à exploiter : décoratives (61, 68, 52, 30, 78, 80, 69, 71, 50, 51), et techniques (44 placo sur ossature, 42 plaques+ponçage, 22/55/19/74 bandes à joints, 47 pare-vapeur, 45/46/43/49/58 isolation dont laine de bois). Regarder la photo avant d'écrire : ne décrire que ce qui est visible, jamais de retouche des défauts. Photo 64 (véhicules) : LinkedIn/Facebook seulement. Objectif : au moins 2 posts photo par semaine (IG/FB), et utiliser une photo en image des posts Google quand le sujet s'y prête (isolation, plâtrerie).

## IMAGES des posts Google : jamais de téléphone ni de site dedans
Les cartes IG/FB portent en pied « finitionsflorentin.fr · [numéro] » : INTERDIT sur Google (coordonnées non vérifiées → Google retire le post et peut bloquer les publications ; incident du 04/11/2026, l'erreur venait aussi de l'image, pas seulement du texte). Pour Google, utiliser les versions du dossier google/ (pied « FINITIONS FLORENTIN · Lyon »), ou créer une version sans coordonnées. Toujours REGARDER l'image avant de programmer un post Google : ni numéro, ni e-mail, ni adresse de site.


## RÈGLE ABSOLUE (consigne du gérant, 05/11/2026) : JAMAIS de numéro de téléphone
Le numéro de téléphone (le numéro du gérant) ne doit apparaître NULLE PART : ni dans les images, ni dans les légendes, ni dans les posts Instagram, Facebook, LinkedIn, Google. Remplacer par :
- Instagram / Facebook : « Devis gratuit : écrivez-nous en message privé. »
- LinkedIn (page et perso) : « Devis gratuit sur finitionsflorentin.fr »
- Google : « 💬 Devis gratuit – contactez-nous via notre fiche Google »
Les cartes sont rendues avec le pied « finitionsflorentin.fr · Lyon » (tools/*.py corrigés). Le site finitionsflorentin.fr peut apparaître. Le dossier ig/ contient les images IG/FB/LinkedIn à jour sans numéro ; google/ celles pour Google.

## VARIÉTÉ VISUELLE (consigne du gérant, 05/11/2026)
Les cartes ne doivent pas toutes se ressembler (les 3 traits rouge/bleu/noir en haut + même mise en page = lassant). Chaque semaine : au moins 2 posts IG/FB avec une vraie photo du dossier photos/ (mise en page « photo » ou photo seule), pas deux fois de suite la même mise en page ni le même fond, et les traits du haut sur une carte sur deux seulement. Relire chaque légende et chaque ligne de carte : tout doit être clair et vrai, sans formule vague.

## Finitions de peinture (précision du gérant, 05/11/2026) : ne jamais figer de règle
Murs : mat, velours OU satiné selon le rendu voulu. Boiseries : satiné, voire brillant. Plafonds : mat en général. Pièces humides : peinture adaptée à l'humidité. Toujours formuler en choix possibles (« au choix selon le rendu »), jamais « mat = plafonds uniquement ».

## CONTRÔLE QUALITÉ AVANT PROGRAMMATION (le gérant n'est pas toujours là pour corriger)
Pour chaque post, avant de programmer : (1) chaque affirmation technique est confirmée par une recherche web sur une source sérieuse (DTU, fabricants, ADEME, service-public) ; sinon, la reformuler en « selon les cas » ou abandonner le sujet ; (2) pas de règle absolue du type « X = Y uniquement » : un métier a presque toujours plusieurs options ; (3) chaque ligne de carte doit se comprendre seule par un particulier, sans jargon vague ; (4) relire la carte à l'image et la légende côte à côte : mêmes faits ; (5) en cas de doute, ne pas programmer ce post.

Option de rendu : `"nobars": true` dans l'objet de spec de tools/render.py supprime les 3 traits du haut. Utiliser sur au moins une carte typographique sur deux.

## NOUVEAU STYLE VALIDÉ PAR LE GÉRANT (05/11/2026) : tools/render2.py — À UTILISER POUR TOUTES LES CARTES
`python3 tools/render2.py spec.json dossier_sortie` (voir l'en-tête du script). Logo posé sans bulle, angles droits partout, petit titre rouge, grand titre, trait rouge, contenu, bandeau de pied coloré avec phrase + bouton « Devis gratuit ».
- Thèmes à faire tourner (jamais deux fois le même d'affilée) : marine, pierre, ciel, blanc, degrade. Le ton pierre doit revenir chaque semaine.
- Mises en page (kind) à varier : checks, numbers, tiles (4 cases), stat (grand chiffre ou « NON »), duo, photo (photo de chantier en haut + titre + bandeau).
- Au moins 2 posts photo par semaine (kind photo).
- Textes courts et lisibles sur téléphone ; ne pas surcharger.
- Version Google : même carte avec `"nosite": true` (pied « Lyon et alentours », sans site), copiée dans google/.
- L'ancien tools/render.py (cartes à 3 traits) n'est plus utilisé.
- Histoire de l'entreprise : créée en 2005 par Anthony et son père ; Jordan a rejoint l'équipe bien avant 2019 (année exacte inconnue : ne jamais l'inventer) ; depuis 2019 Anthony et Jordan dirigent l'entreprise.

## NOUVEAU DÉPART (05/11/2026, consigne du gérant) — CE RYTHME REMPLACE TOUS LES PRÉCÉDENTS
Le gérant a supprimé tous les anciens posts publiés. Lancement le 06/11/2026 à 12 h 30 (carrousel de présentation partout).
Les anciens posts programmés sont passés en BROUILLON avec le texte « [ANCIEN POST - BROUILLON À SUPPRIMER] » : les ignorer complètement (ne pas les compter comme programmés, ne jamais les republier).
- **Tous les jours, 1 publication** : Instagram + Facebook (12 h 30 en semaine, 10 h le week-end), page LinkedIn (8 h 30, légende plus rédigée), LinkedIn perso d'Anthony (12 h 30, première personne).
- **LinkedIn perso** : la même publication que la page, réécrite à la première personne (« je », « nous »). De temps en temps (1 à 2 fois par semaine), un texte plus personnel, sans image, à la place : regard d'artisan sur le métier, valeurs, coulisses. JAMAIS d'anecdote, de chiffre ou de fait inventé (client, chantier précis, date, souvenir) : rester sur des convictions et des généralités vraies du métier. Faits connus : entreprise créée en 2005 par Anthony et son père ; Jordan a rejoint l'équipe bien avant 2019 (année inconnue) ; depuis 2019 Anthony et Jordan dirigent l'entreprise.
- **Google Business : 3 posts par semaine, lundi, mercredi et vendredi à 9 h.** Pensés pour le RÉFÉRENCEMENT LOCAL : un service par post (peinture, plâtrerie, isolation intérieure RGE, carrelage, sols, papier peint, dégât des eaux…), titre avec mot-clé + ville (« Peintre à Lyon 6e », « Isolation intérieure à Lyon »), texte avec mots-clés locaux (Lyon, Lyon 6e, Lyon et alentours), puces ✔, « Chez FINITIONS FLORENTIN, nous… », « 📍 Intervention à Lyon et alentours », « 💬 Devis gratuit – contactez-nous via notre fiche Google », 5 hashtags locaux (#PeintreLyon #PlatrierLyon #IsolationLyon #RenovationLyon #Lyon6 #ArtisanLyon…). Image spécifique Google (render2 avec "nosite": true, dossier google/), de préférence une vraie photo de chantier liée au service. INTERDIT sur Google, texte ET image : téléphone, e-mail, adresse de site.
- **Téléphone : jamais nulle part.**
- Les sujets et textes des anciens posts (sources/legendes_lot1.md) sont vérifiés et peuvent être réutilisés, redessinés avec render2 (non encore publiés depuis le nouveau départ : décennale, 5 métiers, plafond courbe, isolants, déphasage, engagements, peinture A+/COV, terracotta, CEE, sinistre, feuillage, plomb, laque, humidité, couleur, arches, bandes à joints, avant devis).
- Déjà programmé depuis le nouveau départ : du 06/11 au 16/11 (voir etat.json).

- PAS DE CARROUSEL sans accord explicite du gérant (05/11/2026) : une seule image par post.

## PHOTOS (consigne du gérant, 07/11/2026)
- Le gérant envoie un dossier de BELLES PHOTOS : elles sont rangées dans `photos_selection/`. Dès qu'il contient des photos, n'utiliser QUE ce dossier pour les posts photo et les images Google ; oublier les autres photos de chantier (`photos/`). Tant qu'il est vide, `photos/` reste utilisable.
- Ne jamais oublier les posts photo : au moins 3 par semaine sur IG/FB/LinkedIn, et de préférence une photo pour chaque post Google.
- 07/11/2026 (14h48) : dossier WebP reçu et il REMPLACE le premier envoi. 112 photos dans `photos_selection/` (peinture, papier-peint, placo, isolation, carrelage-faience, sols, sols/parquet, sols/poncage-vitrification, sols/pvc-moquette). Les noms de fichiers sont descriptifs et contiennent des mots-clés utiles pour Google. Voir `photos_selection/catalogue.md` et marquer chaque photo utilisée (colonne « Déjà utilisée », avec la date). Le dossier `photos/` est ABANDONNÉ : ne plus jamais l'utiliser.
- Les métiers de la sélection donnent les thèmes Google : peinture, plâtrerie/placo, isolation, carrelage, papier peint, parquet (pose, ponçage et vitrification), sols PVC et moquette (aussi bureaux et locaux professionnels).
- Clients professionnels (consigne 07/11/2026) : on PEUT et on DOIT dire le type de lieu (boutique de vêtements, cabinet dentaire, bureaux, locaux professionnels, commerce) pour montrer que l'entreprise travaille aussi pour les pros ; JAMAIS le nom du client ni de l'enseigne. Les photos retouchées de la sélection sont validées par le gérant.
- Nouveaux thèmes visibles dans la sélection : peinture extérieure (façade, portail), ratissage et préparation des murs, ragréage autolissant, terrasse en dalles sur plots, faux plafonds à spots, dalles de bureaux.

## PHOTOS — MISE À JOUR 07/11/2026 15h25 (prime sur tout ce qui précède)
Le gérant demande d'OUBLIER toutes les photos envoyées jusqu'ici. Elles sont rangées dans `photos_archive_ne_plus_utiliser/` : NE JAMAIS les utiliser. Seul le prochain dossier envoyé par le gérant, rangé dans `photos_selection/`, sert aux posts. Si `photos_selection/` est vide, ne programme aucun post photo : fais des cartes et signale dans le message final qu'il manque les photos.

## PHOTOS — VERSION DÉFINITIVE (08/11/2026, prime sur tout ce qui précède)
Le gérant a envoyé le dossier « PHOTOS DE CHANTIER », classé par activité : c'est la SEULE source de photos pour toutes les publications. Il est dans `photos_selection/` (peinture, papier-peint, placo, isolation, carrelage-faience, sols, sols/parquet, sols/poncage-vitrification, sols/pvc-moquette) avec `catalogue.md`. Aucune autre photo, jamais. Le dossier `photos/` et toute archive antérieure sont abandonnés.

## STORIES (08/11/2026)
- Outil : `tools/story.py` (1080x1920, style render2 ; kinds card, photo, split avant/après). Images dans `ig/stories/`.
- 1 story par jour vers 18 h (IG + FB) qui complète le post du jour. Créées en BROUILLON : le gérant valide chacune. Metricool ne gère ni texte ni stickers sur les stories : le sticker (sondage, question, quiz, curseur) s'ajoute à la main dans Instagram au moment de publier ; une zone vide est prévue dans l'image.
- 9-16/11 : voir sources/stories_2026-11-09_16.json.

## PLAN 17/11/2026 → 01/01/2027 et nouvelles règles (08/11/2026, consigne du gérant — prime sur tout ce qui précède)
- **Tous les POSTS (IG/FB, LinkedIn page, LinkedIn perso, Google) sont créés en BROUILLON (`draft: true`)** : le gérant valide avant publication. Ne jamais créer un post en publication directe.
- **EXCEPTION : les STORIES sont en publication AUTOMATIQUE (`draft: false`)**, 1 par jour à 18h sur IG + FB, programmées au fur et à mesure chaque semaine par la tâche (sans texte, image 1080x1920 via tools/story.py).
- Rythme : IG/FB 1 post/jour (12h30 en semaine, 10h le week-end et jours fériés) ; LinkedIn page 8h30 ; LinkedIn perso 12h30 ; Google **2 par semaine (lundi et jeudi 9h)** + dates spéciales (24/12, 01/01).
- **Reels** : 1 à 2 par semaine, UNIQUEMENT de vrais avant/après ou étapes d'un même chantier (photos_selection). Montage ffmpeg (fondu xfade), mp4 dans `reels/`, type REEL sur IG et FB. Paires déjà utilisées : faux plafond (ossature → spots), isolation salle de bains (isolant → fenêtre placo → bandes). Faute de vraie paire, ne pas inventer : poster une photo et demander de nouvelles paires au gérant.
- **Les deux LinkedIn ne publient JAMAIS le même sujet le même jour** : le perso reprend un sujet de la page à une autre date (décalé) ou un texte personnel (2 fois/semaine, sans image).
- Les brouillons existants (hors « [ANCIEN POST ») = déjà programmés : ne pas les dupliquer.
- Metricool n'a pas d'outil de suppression : pour remplacer un post, le mettre à jour (updateScheduledPost) plutôt que d'en créer un nouveau.

## PUBLICATION AUTOMATIQUE EN PERMANENCE (08/11/2026 19h35, consigne du gérant — prime sur tout ce qui précède)
- « Tout doit partir automatiquement en permanence » : TOUS les posts (IG/FB, Reels, LinkedIn page, LinkedIn perso, Google) ET les stories sont créés avec `draft: false` et `autoPublish: true`. Plus aucun brouillon.
- Le plan 17/11 → 01/01/2027 a été entièrement basculé en publication automatique le 08/11/2026.
- Conséquence : le contrôle qualité avant programmation (texte, faits vérifiés, pas de téléphone, pas de site/mail sur Google, photos de photos_selection uniquement) est d'autant plus impératif, car personne ne relit avant publication.

## REELS (08/11/2026 19h47, consigne du gérant)
- Le gérant n'a PAS de photos « avant » pour l'instant : ne JAMAIS présenter un Reel comme un « avant/après ».
- Seuls Reels possibles : les étapes réelles d'un même chantier (en cours → fini) déjà identifiées (faux plafond, isolation/doublage). Pas de nouvelle paire = pas de Reel, posts photo à la place. Ne pas relancer le gérant à ce sujet ; il enverra des photos avant quand il en aura.
- 08/11 20h15 : le gérant accepte les « PENDANT / APRÈS » (photo en cours de chantier → pièce finie). Outil : `tools/reel.py` (spec JSON, étiquettes PENDANT/APRÈS, carte de fin render2). Paire salon haussmannien (préparation-ratissage → cheminée marbre rose) utilisée en Reel le 29/11.

## RÉCAP CONSIGNES DU 08/11/2026 SOIR (validé par le gérant : « enregistre tout ce qu'on a dit, c'est parfait »)
- Publication 100 % automatique en permanence (posts, Reels, LinkedIn page et perso, Google, stories). Plus aucun brouillon.
- Rythme : IG/FB 1/jour (12h30 semaine, 10h week-end), LinkedIn page 8h30, LinkedIn perso 12h30 (jamais le même sujet que la page le même jour), Google lundi + jeudi 9h, stories 1/jour 18h.
- Pas de photos « avant » : jamais d'« AVANT / APRÈS ». Format validé : « PENDANT / APRÈS » (photo de chantier en cours → même pièce finie), via `tools/reel.py` (Reels) et `tools/story.py` kind split (étiquettes PENDANT/APRÈS par défaut).
- Paires PENDANT/APRÈS disponibles : faux plafond (ossature → spots), salon haussmannien (préparation-ratissage → cheminée marbre rose), isolation (étapes). Reels programmés : 21/11 faux plafond, 28/11 isolation, 29/11 salon. Stories : 15/11 faux plafond, 17/11 salon.
- La photo `peinture/peinture-salon-haussmannien-cheminee-marbre-rose-preparation-ratissage.jpg` peut AUSSI servir seule pour des posts sur la préparation des murs et le ratissage (avec `peinture-preparation-mur-enduit-ratissage-...` et `peinture-mur-ratisse-lisse-...`).
- Quand le gérant envoie une photo de chantier en cours, chercher la version finie de la même pièce dans photos_selection et en faire un PENDANT/APRÈS.
- 08/11 21h : le gérant a envoyé 3 photos d'un même plafond après un dégât des eaux (photos_selection/sinistre/) : AVANT (dégâts), PENDANT (enduit/ratissage), APRÈS (refait). Ici l'étiquette AVANT est légitime car c'est une vraie photo avant travaux. Règle : « AVANT » uniquement avec une vraie photo d'avant travaux, sinon « PENDANT ». Reel programmé le 04/12 (sujet dégât des eaux / sinistres). Ces photos peuvent resservir pour Google (sinistre, dégât des eaux Lyon) et des stories.
- Consigne gérant 08/11 21h : la photo des dégâts (`sinistre/sinistre-degat-des-eaux-plafond-avant-travaux.jpg`) peut servir SEULE pour des posts simples sur les dégâts des eaux / sinistres (IG/FB, LinkedIn, Google « dégât des eaux Lyon ») ; les 3 photos ensemble servent aux AVANT / PENDANT / APRÈS (Reel, story split).
- OBJECTIF (gérant, 08/11 21h) : faire savoir que Finitions Florentin intervient aussi dans le cadre de SINISTRES, dont les dégâts des eaux (devis détaillé pour l'assureur + travaux de remise en état : peinture, plâtrerie, sols). Thème à revenir régulièrement (environ 1 post toutes les 2-3 semaines sur IG/FB + LinkedIn, et un post Google « dégât des eaux / sinistre Lyon » de temps en temps), avec les photos de photos_selection/sinistre/. Rappel factuel utilisable : déclaration du sinistre à l'assureur sous 5 jours ouvrés.
- PRÉCISION gérant 08/11 21h03 (prime sur la ligne « OBJECTIF » ci-dessus) : ne PAS parler des dégâts des eaux / sinistres à un rythme fixe ni trop souvent ; de temps en temps seulement, sans régularité. Ces posts peuvent aussi être de simples cartes texte (render2), sans photo.
- RYTHME VISUEL (gérant) : alterner cartes texte et publications photo (et Reels) de façon IRRÉGULIÈRE, pas une stricte alternance 1/1 : ex. 3 jours de cartes puis 2 jours de photos, puis 1 photo, 2 cartes… Le but : du changement et du rythme. Éviter aussi de dépasser 3 jours d'affilée du même type.

## VOCABULAIRE (gérant, 12/11/2026) — RÈGLE ABSOLUE
- Ne JAMAIS employer le mot « artisan » (ni « artisanal », ni #Artisan, #ArtisanLyon, #artisan) dans les textes, hashtags ou visuels. Finitions Florentin est une ENTREPRISE : dire « entreprise », « notre équipe », « nous ».
- Hashtags de remplacement : #RenovationLyon, #EntrepriseLyon, #Rénovation, #Bâtiment, #batiment.
- Le 12/11, les 43 posts programmés qui contenaient ce mot ont été corrigés, ainsi que la story du 20/11.
- Les mentions « artisan » plus haut dans ce README sont obsolètes.

## GOOGLE BUSINESS : FORMAT DES IMAGES (12/11/2026)
- Les images des posts Google sont TOUJOURS en **1200x900 (format 4:3)**, le format recommandé par Google. Le 1080x1350 (vertical) est recadré par Google : titre et pied de carte coupés.
- Outil : `python3 tools/google43.py $PWD/sources/<spec>.json $PWD/google/<dossier>` (chemins absolus). Même spec que render2 (kind photo ou carte checks/stat), champ `out` = nom du fichier.
- Mise en page photo : photo à gauche (640 px), texte à droite, bandeau bas « Lyon et alentours » + « Devis gratuit ». Pas de téléphone, ni de site, ni d'email.
- Posts Google 13/11 → 1/1 : images refaites dans google/plan43/.

## ORDRE IG/FB REMÉLANGÉ (12/11/2026)
- Les posts IG/FB du 26/11 au 31/12 ont été réordonnés pour une alternance irrégulière cartes / photos (jamais plus de 3 jours du même type). 13→25/11 inchangés (stories déjà calées dessus), 24/12 et 1/1 fixes.
- Le vrai ordre est dans `sources/ordre_igfb_2611_3112.json` (date → type C/P → sujet). Le fichier plan_1711_0101.py ne reflète PLUS les dates IG/FB : pour les stories du jour, se baser sur ce fichier ou sur getScheduledPosts, jamais sur plan_1711_0101.D.
- LinkedIn page et Google gardent leurs dates d'origine.

## STRATÉGIE REELS — OBJECTIF ABONNÉS (22/11/2026, consigne du gérant : « gagner beaucoup d'abonnés »)
- Décembre : 8 reels IG/FB (21/11, 28/11, 2/12, 4/12, 9/12, 13/12, 17/12, 22/12, 26/12). Les 5 posts photo remplacés ont été décalés aux 2, 4, 6, 8 et 11/01 (déjà programmés).
- **À partir de janvier : 3 reels IG/FB par semaine (mardi, jeudi, dimanche)**, à l'heure du post du jour (12 h 30 semaine, 10 h week-end). Les autres jours : cartes et photos, alternance irrégulière (un reel compte côté « photo »). Vérifier dans Metricool ce qui est déjà programmé (posts décalés de janvier) avant de remplir une semaine.
- Fabrication : `python3 tools/reel.py $PWD/sources/<spec>.json $PWD/reels/<nom>.mp4` (chemins absolus). Spec : 3-4 étapes + carte de fin, `"dur":2.4,"fade":0.5` (≈10 s), et **`"hook"` sur la 1re étape** (phrase d'accroche courte : question, chiffre, promesse).
- Thèmes possibles avec les photos restantes : un métier en 3-4 photos (sols PVC/moquette, parquet, papier peint, carrelage sols), « vrai/faux » ou conseils repris des cartes en version animée, couleurs. Tags = type de travail ou étape, JAMAIS « AVANT » sans vraie photo avant ; si les photos viennent de chantiers différents, l'écrire (« images de plusieurs chantiers ») et ne jamais laisser croire que c'est la même pièce.
- Texte : accroche en 1re ligne, appel à commenter quand c'est naturel, puis « 👉 Abonnez-vous pour suivre nos chantiers à Lyon. » et « Devis gratuit : écrivez-nous en message privé. » Jamais « artisan ».
- Marquer les photos utilisées dans photos_selection/catalogue.md.
- Demandé au gérant : vidéos verticales de 10-15 s filmées sur chantier et vraies photos AVANT (même angle que l'après) : à utiliser en priorité dès réception.

## MUSIQUE DES REELS (22/11/2026, consigne du gérant)
- Chaque reel IG/FB a une musique : `instagramData.audioConfiguration = {"audioId":"<id numérique>","audioVolume":100,"videoVolume":0}` (nos vidéos sont muettes).
- Compte professionnel : seule la bibliothèque libre de droits de Meta est disponible (pas les tubes : Mariah Carey, etc. ne passent pas). Pour chercher : envoyer un mot d'ambiance comme audioId (« upbeat », « chill », « funk », « christmas ») → l'erreur renvoie la liste des titres avec leurs id → choisir et renvoyer l'id numérique. JAMAIS un nom de tube en recherche : Metricool peut résoudre vers un autre titre.
- Ids déjà utilisés (varier d'une semaine à l'autre) : Level Up – Giulio Cercato 849342490718599 ; The Best Part – LAVLO 1563458398793752 ; Greatness – Jordan Olmos 1744948239772680 ; Pop It – Giulio Cercato 1043917344672967 ; Cool – LAVLO 1834841137494500 ; Motive (Instrumental) – Giulio Cercato 1579921342191993 ; Good Time – Alex Blue 622819303274042 ; Sweater – Neko Fuzz 441492899942129. Autres repérés : Revival – Austin Cannon 326419273084628 ; Bluebird – Elad Marish 940801659698021 ; Happy Days – Giulio Cercato 1388161098514399 ; Beautiful Life – CALIDAD 1256638451637432 ; Knockout – Adam Griffith 1108285910189784 ; Precious Time – Lyle Workman 280021457045107 ; Family – Ruby Amanfu 2105400339524442.

## BILAN INSTAGRAM DU 23/11/2026 — RÈGLES AJOUTÉES (prime sur ce qui précède en cas de conflit)
- Compte au 23/11 : 29 publications, 119 abonnés. Bio mise à jour par Anthony : NE PAS la modifier.
- Style des cartes INCHANGÉ (render2, ton pierre, angles droits, bandeau « Devis gratuit »). On ne change que le choix des sujets.
- Cartes : privilégier ce qui se sauvegarde et se partage : idées reçues (vrai/faux), check-lists, erreurs à éviter.
- Reels : accroche dans les 2 premières secondes, en gros ; 10-15 s ; une idée par reel. Alterner les formats : PENDANT/APRÈS, time-lapse (dès qu'on a des vidéos), « idée reçue », « combien de temps ». Pour « combien ça coûte » : JAMAIS de prix inventé ; seulement les facteurs qui font varier le prix, sauf chiffres donnés par Anthony.
- Légendes :
  • Lieu : « Lyon » uniquement, sauf quartier/commune confirmé par Anthony pour cette photo. Ne jamais déduire ni inventer un lieu.
  • 3 à 5 hashtags locaux ciblés en fin de légende, à choisir selon le sujet : #renovationlyon #peintrelyon #platrerielyon #platrierlyon #isolationlyon #carrelagelyon #parquetlyon #lyon6 #lyon + #finitionsflorentin. Pas de liste de 15 hashtags.
  • Varier l'appel à l'action (dans les légendes seulement, pas sur les cartes) : « Devis gratuit : écrivez-nous en message privé », « Un projet ? Envoyez-nous quelques photos en message privé », « Enregistrez ce post pour votre futur chantier », « Dites-nous en commentaire… », « 👉 Abonnez-vous pour suivre nos chantiers à Lyon ». Ne pas répéter la même phrase 2 jours de suite.
  • La localisation Instagram (« Lyon ») ne peut pas être ajoutée via Metricool (pas de champ dans l'API) : ne pas essayer.
- Stories à la une : stories publiées le 24/11 (Réalisations, 8), le 25/11 (Nos métiers, 5) et le 26/11 (Devis, 3) à partir de 19 h, Instagram seul (sources/stories_a_la_une.json, ig/stories/a_la_une/). Anthony les ajoute lui-même aux « à la une ». Pour enrichir « Réalisations » plus tard : kind "pure" de tools/story.py (photo seule + logo, sans texte).
- Horaires : selon Metricool (best time to post, 23/11), le soir 20 h-21 h est le meilleur créneau Instagram tous les jours (pic : dimanche 20 h), devant 12 h 30 et 10 h. TEST en cours : reels du 9/12 (20 h), 13/12 (20 h), 17/12 (21 h), 22/12 (21 h) contre reels de 12 h 30 / 10 h (28/11, 2/12, 4/12, 26/12). Si le soir gagne, passer les reels de janvier à 20 h (dimanche 20 h), garder les posts photo/carte à 12 h 30 et retester.
- MESURE CHAQUE MERCREDI (avant de programmer la semaine suivante) : via getAnalyticsDataByMetrics (connecteurs Instagram posts/reels : IGPO28 vues, IGPO14 portée, IGPO15 enregistrements, IGPO27 partages, IGPO29 abonnés gagnés, IGPO12 interactions), relever les 3 meilleurs et les 3 moins bons posts des 7 derniers jours, comparer les créneaux, en tirer 2-3 décisions pour la semaine suivante. Écrire le bilan court dans bilans/AAAA-MM-JJ.md (commit + push) pour qu'Anthony puisse le copier.
- Hors périmètre : répondre aux commentaires et messages privés, suivre/commenter des comptes locaux (géré par Anthony).
- À demander à Anthony (en attente) : vidéos verticales de chantier 10-15 s ; vraies photos AVANT ; photos/vidéos de l'équipe au travail (avec accord des personnes) ; le quartier ou la commune de chaque chantier ; photo ou vidéo d'Anthony et Jordan (avec accord de Jordan) ; quelques avis clients avec leur accord.

## ACCÉLÉRATION (23/11/2026 soir, consigne d'Anthony : « augmenter la cadence, ne pas attendre »)
- 8 reels supplémentaires créés et programmés à 20 h (EN PLUS du post de 12 h 30/10 h) : 25/11 sols, 29/11 papier peint, 6/12 bureaux, 11/12 carrelage sols, 15/12 bandes à joints, 20/12 faïence, 28/12 isolation détails, 30/12 plâtrerie. Décembre = 3 reels/semaine dès maintenant (17 reels au total du 21/11 au 30/12).
- Les jours de reel du soir, il y a 2 publications IG/FB (post de midi + reel de 20 h) : c'est voulu.
- Toutes les légendes IG/FB programmées (posts photo/carte du 24/11 au 11/01) ont été réécrites : CTA varié (rotation de 5 formules) + hashtags locaux (#renovationlyon #lyon #finitionsflorentin + 1-2 hashtags métier). Les nouvelles légendes doivent suivre ce modèle.
- Janvier : minimum 3 reels/semaine (mardi, jeudi, dimanche) à 20 h, en plus du post du jour, tant que les photos le permettent ; priorité absolue aux vidéos d'Anthony dès réception.
- Photos encore non utilisées en reel : voir photos_selection/catalogue.md (marquer chaque photo utilisée).

## À FAIRE PROCHAINEMENT : POST « NOTE GOOGLE » (demandé par Anthony le 23/11)
Importance : haute. Il manque la vraie note et le nombre d'avis (ne rien inventer) + 1-2 avis à citer avec accord du client (texte + prénom seulement). Quand Anthony les envoie : visuel (note + étoiles, "Merci à nos clients", Devis gratuit), légende invitant à laisser un avis, IG/FB/LinkedIn page + post Google (sans email/téléphone/site), éventuellement story à la une « Avis clients ». Date proposée : jeudi 26/11.

## POST ÉQUIPE (23/11)
Post « Anthony & Jordan D'Orazio, gérants » programmé le 24/11 à 8h (IG/FB/LinkedIn page). Outil : tools/duo_equipe.py, visuel ig/equipe/duo_anthony_jordan.png. Pas de dates précises ni d'histoire du père sur l'image. Accord de Jordan non confirmé explicitement (photo déjà dans la plaquette). LinkedIn perso : seulement si Anthony le demande (1re personne).

NOTE GOOGLE (décision 23/11) : post 4,9/5 · 220 avis uniquement sur IG/FB/LinkedIn page (PAS sur la fiche Google, redondant). Visuel : tools/note_google_plain.py → ig/avis/note_google_ig.png (bandeau rouge « 220 avis clients »).
POST NOTE GOOGLE PROGRAMMÉ : jeudi 26/11 à 8h (IG/FB/LinkedIn page), validé par Anthony le 23/11.

NOTE 25/11/2026 : stories programmées jusqu'au 09/12 (sources/stories_2026-12-03_12-09.json). Photo placo-arche-cloison-plaques-de-platre-wc.jpg : marque de plaque lisible sur le placo, NE PAS l'utiliser.

NOTE 26/11 : story d'avis client (Valentin) reprise EN ENTIER à la demande d'Anthony, y compris le mot « artisans » (citation d'un client, nom corrigé en « D'Orazio »). La règle « jamais le mot artisan » reste valable pour tous nos propres textes.

STORIES « AVIS CLIENTS » PROGRAMMÉES : vendredi 27/11 de 19h00 à 19h16 (9 stories, IG uniquement). Source : tools/story_avis.py → ig/stories/avis/. Clients anonymisés (« Client · type de chantier »). Anthony les range lui-même en « à la une » → « Avis clients ». Josephine retirée (demande d'Anthony). Post fil avec un seul avis : proposé (dimanche), non demandé.

28/11 : reel « Tu choisis laquelle ? 1-2-3-4 » (couleurs, engagement en commentaires) programmé à 20h (IG+FB), musique Cool. Source : sources/reel_choix_couleur.json. Idée à réutiliser (une fois tous les 10-15 jours) : reels « Tu choisis laquelle ? » sur sols, carrelage, papiers peints.

NOTE 02/12 : stories programmées jusqu'au 16/12 (sources/stories_2026-12-10_12-16.json). Photos isolation-*laine-de-verre* : marque d'isolant lisible (ISOVER) sur certaines (ex. isolation-plafond-grand-plateau) : ne pas les utiliser en image seule. placo-plafond-plaques-de-platre-vitrine-commerce : marquage de plaque + rue visibles, éviter.

NOTE 09/12 : planning vérifié (tous posts couverts jusqu'au 01/01/2027, aucun brouillon). Stories programmées jusqu'au 24/12 (sources/stories_2026-12-17_12-24.json, dont 24/12 « Belles fêtes »). Prochaine échéance : créer la suite des posts à partir du 02/01/2027 (reels mardi/jeudi/dimanche 20h + posts décalés déjà en place les 2, 4, 6, 8, 11/01).

NOTE 16/12 : posts, reels (3, 5, 7/01 à 20h), LinkedIn page et perso et Google programmés jusqu'au 08/01/2027 ; stories jusqu'au 01/01. Prochaine tâche : suite à partir du 09/01 (IG/FB déjà en place le 11/01).
ENSEIGNE : photo peinture-facade-boutique-renovee-vitrine.jpg affiche le nom de la boutique ; utiliser uniquement la version « -enseigne-floutee ». Le post LinkedIn page du 13/12 est parti avec le nom lisible (signalé à Anthony).

NOTE 23/12 : posts IG/FB, LinkedIn page et perso programmés jusqu'au 12/01/2027 (Google jusqu'au 11/01, reels 3/5/7/01 inchangés, aucun nouveau reel faute de paire PENDANT/APRÈS) ; stories jusqu'au 12/01 (sources/stories_2027-01-02_01-12.json). Prochaine tâche : suite à partir du 13/01 (Google jeudi 14/01).

NOTE 30/12 : posts IG/FB, LinkedIn page et perso, Google (14 et 18/01) et stories programmés jusqu'au 19/01/2027 (sources/cartes_2027-01-13_19.json, google_2027-01-14_18.json, stories_2027-01-13_01-19.json). Aucun nouveau reel faute de paire PENDANT/APRÈS. Attention : les anciennes images de images/ datant de novembre portent encore l'ancien numéro de téléphone : ne jamais les réutiliser (seules celles de 2027 et ig/ sont propres). Prochaine tâche : suite à partir du 20/01 (Google jeudi 21/01).

NOTE 31/12 (consigne du gérant : planifier 6 semaines à l'avance) : posts IG/FB, LinkedIn page et perso, Google (21/01 → 11/02) et stories programmés jusqu'au 11/02/2027 (sources/cartes_2027-01-20_02-11.json, google_2027-01-21_02-11.json, stories_2027-01-20_02-11.json ; images dans images/, google/w27/, ig/stories/w27/). Aucun reel (pas de nouvelle paire PENDANT/APRÈS ; le reel « Tu choisis laquelle » sur sols/papiers peints reste à faire). Photos isolation : seule isolation-plafond-laine-de-verre-ossature-metallique-chambre.jpg est sans marque lisible ; toutes les autres montrent ISOVER, ne pas les utiliser. Prochaine tâche : suite à partir du 12/02 (Google lundi 15/02, jeudi 18/02).

NOTE 31/12 (2e tir) : planning complété jusqu'au 14/02/2027 (reel « Tu choisis laquelle » sols le 14/02 à 20h). Prochain : Google lundi 15/02, jeudi 18/02.
