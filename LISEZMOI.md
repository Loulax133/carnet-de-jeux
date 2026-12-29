# Carnet de jeux — version hors ligne

Compteur de points pour Yahtzee, 421, Skyjo, Shut the Box, Farkle, la Playlist et le Tarot, plus un Tarot solo contre des bots et un Blackjack. Fonctionne sans réseau une fois installé.

## Fichiers
- `index.html` — l'application
- `sw.js` — garde l'app en mémoire pour le hors-ligne
- `manifest.webmanifest` + `icon-*.png` — nom et icône sur l'écran d'accueil
- `figtree.woff2`, `instrument-serif.woff2`, `instrument-serif-italic.woff2` — les polices (licence OFL), servies par le site depuis la version 36 pour que l'app s'ouvre aussi vite hors ligne

## Mettre à jour
Remplacer les fichiers sur GitHub (Add file → Upload files, puis Commit changes).
Les données de jeu sont stockées dans chaque téléphone, à part : une mise à jour ne les efface jamais.

## Règles pour les prochaines versions (à ne pas casser)
- Garder la même adresse GitHub Pages : les données sont liées à l'adresse.
- Ne jamais changer la clé de stockage `yz-carnet`.
- Changer `VERSION` dans `sw.js` à chaque publication pour que les téléphones proposent la mise à jour.

## Compte et sauvegarde Drive (version 10)
- `firebase-13.1.0.js` — le SDK Firebase (connexion + base), embarqué ici pour marcher hors ligne. Chargé seulement si on a un compte.
- `firestore.rules` — les règles de sécurité de la base. À coller dans Firebase → Firestore Database → Règles → Publier, à chaque fois que ce fichier change.
- Le compte est facultatif et se pose par-dessus le stockage local : il ne remplace ni n'efface rien.
- Clés locales ajoutées (à ne pas renommer) : `yz-acct` (profil en cache), `yz-drive` (réglage Drive), `yz-drive-tok` (jeton Google, 1 h).
- Drive : accès `drive.file` uniquement, 10 dernières sauvegardes dans « Carnet de jeux », les plus anciennes vont à la corbeille Drive.

## Amis (version 12)
- Ajout par code ami (6 caractères), puis acceptation par l'autre. Retrait possible des deux côtés.
- « Toi dans le carnet » (Mon compte) relie ton joueur local à ton compte. Ses résultats sont publiés pour tes amis : jeu, date, gagné ou non, points (place au 421). Aucun nom d'adversaire. Interrupteur pour arrêter le partage.
- Un ami peut être relié à un joueur local (champ `uid` du joueur) pour retrouver vos parties ensemble.
- Nouvelles clés locales : `yz-friends` (cache des amis), `yz-pub` (état du partage).
- `firebase-13.1.0.js` a été reconstruit (ajout des requêtes) : à remplacer aussi.

## Parties partagées (version 13)
- Une partie enregistrée avec des amis reliés part automatiquement dans leur boîte aux lettres (`inbox/{uid}/items`). Sur la fiche d'un ami, « Envoyer » rattrape les anciennes parties.
- Chez l'ami, la partie arrive dans son historique local (id `r:<expéditeur>:<id>`, jamais de doublon), puis la boîte est vidée.
- Correspondance : « Toi dans le carnet » pour lui-même, joueurs reliés pour les autres comptes, un joueur non relié du même nom est relié automatiquement, sinon un joueur est créé. Les invités deviennent « Prénom (invité de X) ».
- Supprimer une partie envoyée la retire aussi chez les amis. Supprimer une partie reçue ne la fait pas revenir.
- Clés locales : `yz-outbox` (envois en attente, hors ligne), `yz-recv-del` (parties reçues supprimées).

## Jeux en modules et jeu virtuel (versions 31 et 32)
- Chaque jeu est un module dans `index.html` (`defGame(clé, {...})`) : règles, saisie, fin, fiche, stats, historique, direct. Ajouter un jeu = écrire un module.
- Nouveaux jeux : Shut the Box (`shutbox`) et Farkle (`farkle`), seul ou à plusieurs.
- « Jeu virtuel » au lancement (Yahtzee, Shut the Box, Farkle) : dés en 3D sur le téléphone, score inscrit tout seul. L'état du tour est gardé dans la partie (pause, rechargement, Drive).
- Option « Jeu virtuel » décochée par défaut à chaque nouvelle partie (version 33). Marche hors ligne.
- Version 33 : partie en direct aussi pour Shut the Box et Farkle → `firestore.rules` change (règle `watch`). La couronne ne compte que les parties à plusieurs.


## Hors ligne et dés (version 36)
- Plus aucun appel à Google Fonts au démarrage : les trois polices sont dans le dépôt et dans le cache du service worker. Avant, sans réseau ou avec un réseau qui traîne, l'affichage attendait la feuille de style de Google.
- Dés virtuels : deux dés ne se recouvrent plus jamais (tapis et bande « Gardés »). Glisser sur le tapis fait défiler la page ; on lance avec le bouton, en touchant le tapis loin des dés, ou en attrapant un dé et en le lançant vers le haut.

## Jeu de la playlist (version 37)
- Nouveau module `playlist` : chacun ajoute 2 à 4 morceaux YouTube (lien collé) en secret, la playlist est mélangée, chacun vote pour qui a mis le morceau. 1 point par bonne réponse ; morceau que personne n'a trouvé = bonus pour son auteur (Auto : (joueurs − 1) / 2 arrondi au supérieur, ou 1 à 3 au lancement). Au moins 3 joueurs.
- Lecture : bouton « Ouvrir la playlist » (lien YouTube `watch_videos`, dans l'ordre de l'app) ou morceau par morceau dans YouTube Music.
- Plusieurs téléphones : les amis reliés reçoivent l'invitation sur l'accueil. Base : `pl/{uid}_{début}` (état public, écrit par l'hôte) et `pl/{sid}/p/{uid}` (morceaux et votes d'un invité, lus seulement par lui et l'hôte). Sans compte : l'hôte saisit pour le joueur sur son téléphone.
- Verrou de test : document `cfg/app` `{playlistOpen}`. Tant qu'il est faux, seul l'administrateur peut lancer une partie (carte grisée « Bientôt » pour les autres) ; un invité peut quand même rejoindre une partie où on l'a invité. L'interrupteur « Réservé à moi / Ouvert à tous » est sur l'écran de lancement du jeu, visible par l'administrateur seul.
- `firestore.rules` change (blocs `cfg` et `pl`) : à recoller dans Firebase. **Remettre ton code ami à la place de `TON_CODE_AMI`** dans `isAdmin()` avant de publier.
- Nouvelle clé locale (à ne pas renommer) : `yz-pl`.
- Recherche par titre : `YT_KEY` dans `index.html` (clé API YouTube Data API v3, restreinte au référent `https://loulax133.github.io/*` et à cette API). Vide = mode lien collé. Quota gratuit ≈ 100 recherches par jour au total.
- Playlist YouTube Music : l'hôte autorise son compte Google (même identifiant OAuth que Drive, autorisation `youtube` en plus). L'app crée une playlist non répertoriée dans l'ordre mélangé, l'ouvre dans YouTube Music, et la supprime à la fin sauf « La garder ». Clé locale : `yz-yt-tok` (jeton 1 h).
- Confort : lancement bloqué sans internet, bandeau quand la connexion avec les autres téléphones est perdue, morceau choisi par deux joueurs signalé (la playlist attend qu'un des deux change), écran gardé allumé pendant la partie quand le téléphone le permet.

## Accueil trié (version 38)
- Les jeux de l'accueil sont triés pour chaque téléphone selon ses parties. Partie en cours d'abord, puis un score d'habitude : chaque partie des 90 derniers jours compte, d'autant plus qu'elle est récente (poids divisé par 2 tous les 30 jours). À égalité : le plus joué en tout, sinon l'ordre d'origine. Un jeu verrouillé (« Bientôt ») reste à la fin.
- Jeu nouveau (première partie il y a moins de 14 jours) : remonté au moins au milieu de la liste. Ensuite il garde la place que lui donnent ses parties.
- Rien de stocké : l'ordre est recalculé à chaque affichage (fonction `homeOrder()`, réglages `HOME_DAYS`, `HOME_HALF`, `HOME_NEW`). Les parties reçues d'amis comptent aussi.

## Sauvegarde sur le compte (version 41)
- Dès qu'on est connecté, le carnet est copié sur le compte, sans rien toucher : parties, joueurs (jamais les photos), parties en pause, réglages du 421. Les parties en cours restent sur le téléphone où on les joue.
- Nouveau téléphone : se connecter suffit, tout revient (la fenêtre « C'est qui, toi ? » attend la fin de la récupération).
- Deux téléphones : les ajouts, modifications et suppressions passent de l'un à l'autre (à l'ouverture, au retour au premier plan et au bouton Synchroniser). Si un élément a changé des deux côtés, la version du téléphone gagne. Garde-fou : un téléphone qui perd d'un coup plus de la moitié de ses parties (au-delà de 5) n'efface rien sur le compte.
- Base : `bk/{uid}/items/{clé}` `{d, at}` (clés `g_`, `p_`, `z_`, `s_`), lisible et modifiable par le titulaire seul. `firestore.rules` change (bloc `bk`) : à recoller dans Firebase. **Remettre ton code ami à la place de `TON_CODE_AMI`** avant de publier.
- Interrupteur « Sauvegarder mes parties sur mon compte » dans Mon compte → Confidentialité (Oui par défaut). Non = la copie est effacée du serveur. La suppression du compte l'efface aussi.
- Google Drive devient une option : plus de carte ni de point de rappel, plus de fenêtre Google au bouton Synchroniser. La copie Drive se fait toute seule si Google est encore connecté, ou avec « Sauvegarder maintenant ».
- Nouvelle clé locale (à ne pas renommer) : `yz-cloud`.

## Tarot (version 42)
- Nouveau module `tarot`, de 3 à 5 joueurs (règles FFT). Par donne : preneur, partenaire (roi appelé, à 5, « Seul » possible), contrat (Petite ×1, Garde ×2, Garde sans ×4, Garde contre ×6), bouts et points de l'attaque, primes (petit au bout, poignée, chelem).
- Attaque : ±(25 + écart) × contrat ± petit au bout (10 × contrat) ± poignée + chelem. Le preneur marque ce que paient les défenseurs (à 5, le partenaire prend une part) : la somme fait toujours 0.
- Fin de partie à la main, le plus gros total gagne. Une donne se corrige en la touchant dans le tableau.
- `firestore.rules` change (règle `watch` : ajout de `tarot` pour la partie en direct) : à recoller dans Firebase avant d'uploader. **Remettre ton code ami à la place de `TON_CODE_AMI`.**


## Stats (version 43)
- Flèche à côté de la moyenne (fiche joueur et colonne « Moy. » des Stats) : elle suit le score (▲ monte, ▼ baisse), sa couleur dit si c'est bien (vert) ou pas (rouge) selon le jeu. Calcul : moyenne des 3 dernières parties contre celle d'avant, dès 5 parties, rien sous un petit écart (5 % de la moyenne). Pas au 421 ni au Farkle (pas de score comparable).
- Courbe « Forme » des 10 dernières parties sous chaque jeu de la fiche joueur (remplace les barres « Derniers scores » du Yahtzee).
- Série en cours : à partir de 3 victoires d'affilée dans un jeu, à plusieurs seulement (au 421 : « parties sans perdre »). Pastille sur la fiche joueur, carte « En série » dans les Stats.
- Écran de fin : badge doré « Record du carnet » ou « Record perso » (jamais à la première partie d'un joueur).
- `firestore.rules` ne change pas. Aucune donnée nouvelle : tout est calculé à partir des parties déjà enregistrées.

## Améliorations (version 44)
- Stats propres à chaque jeu, dans la fiche joueur et dans Stats quand un seul joueur est choisi : Yahtzee (prime en %, section haute moyenne, case la plus souvent barrée), Skyjo (manches gagnées, fermetures sans être doublé), Tarot (réussite par contrat, contrat préféré), Shut the Box (boîte fermée en %, chiffre qui reste le plus), Farkle (Farkles par partie), 421 (sorti en premier en %). Les stats qui lisent le détail des manches ne comptent que les parties qui l'ont (depuis fin octobre 2026).
- Accueil : les 3 jeux les plus joués (et toute partie en cours) en grande carte, les autres en lignes compactes.
- Yahtzee virtuel : bandeau des dés collé en haut quand on fait défiler la fiche (lecture seule).
- Yahtzee en paysage : en saisie manuelle, feuille complète avec tous les joueurs en colonnes ; en jeu virtuel, fiche du joueur à gauche, dés à droite.
- `firestore.rules` ne change pas.

## Pratique (version 45)
- L'écran reste allumé pendant toute partie en cours (si le téléphone le permet).
- Option « Tirer au sort qui commence » au lancement (décochée à chaque nouvelle partie, pas en solo ni à la Playlist) : l'ordre des joueurs est mélangé et une carte annonce qui commence.
- Historique : filtre par joueurs (parties où tous les joueurs choisis étaient là).
- Fiche joueur : face-à-face avec les 5 joueurs les plus croisés (qui a fini devant l'autre, tous jeux confondus).
- Flèches de tendance plus contrastées en mode clair.
- `firestore.rules` ne change pas.

## Trophées, année au carnet, thème de saison, App Check (version 46)
- **Trophées** : 20 trophées (les plus durs en or), calculés sur tout l'historique, donc parties d'avant comprises. Ligne des derniers trophées sur la fiche joueur, vitrine complète (verrouillés en pointillés, avec la progression), nombre de trophées dans la liste Joueurs, carte « Trophée débloqué » en fin de partie (3 au maximum), carte « Nouveau : les trophées » sur l'accueil une seule fois.
- **Ton année au carnet** : du 1er décembre au 31 janvier, carte en haut de l'accueil. Écrans à faire défiler (parties, jeu, plus beau score, série, rival, trophées de l'année), et « Enregistrer les images » (7 images 1080×1920 via la feuille de partage).
- **Thème de saison** : Noël du 1er décembre au 6 janvier (neige en fin de partie au lieu des confettis, flocons sur l'accueil, titre doré), hiver jusqu'à fin février (neige seulement), rien à partir du 1er mars. Interrupteur « Thème de saison » dans Réglages → Apparence.
- **Yahtzee virtuel** : le Yahtzee bonus est signalé (+100 doré sur la ligne, explication de la règle du joker sous les dés) et la ligne reste corrigeable à la main.
- **App Check** (Fraud Defense, anciennement reCAPTCHA Enterprise, invisible) : nouveau SDK `firebase-13.1.0-ac.js` (l'ancien `firebase-13.1.0.js` ne sert plus). Ne pas activer « Enforce » dans la console Firebase avant que tout le monde ait cette version.
- `confidentialite.html` mentionne reCAPTCHA. `firestore.rules` ne change pas.
- Nouvelles clés locales (à ne pas renommer) : `yz-tro` (carte trophées vue), `yz-season` (thème de saison coupé).

## Neige sur l'accueil (version 47)
- Thème de saison : flocons animés qui tombent derrière les cartes de l'accueil, à Noël (plus nombreux, avec de vrais flocons à 6 branches) et en hiver (plus discrets). Coupés par « Réduire les animations » et par l'interrupteur « Thème de saison ».
- Liste Joueurs : le nombre de trophées n'est plus affiché (il reste sur la fiche de chaque joueur).
- Yahtzee bonus, règle de la bande (Louis) : pour prendre les +100 d'un nouveau Yahtzee (case Yahtzee déjà à 50), on barre une case libre au choix (0). Sinon les dés comptent normalement, sans bonus. Plus de joker. En jeu virtuel : toucher +100, puis la case à barrer (retoucher +100 pour annuler). Règles en bref mises à jour. Interrupteur dans le code : `YZ_HOUSE`.
- `firestore.rules` ne change pas.

## Animations de l'année (version 48)
- Chaque thème dure de quelques jours à un mois, rien entre deux :
  - **Noël** : 1er décembre → 6 janvier (neige sur l'accueil et en fin de partie, titre doré). La phase « hiver » jusqu'à fin février est supprimée.
  - **Printemps** : 20 mars → 19 avril (pétales sur l'accueil et en fin de partie).
  - **Pâques** : des Rameaux au lundi de Pâques, date calculée chaque année, prioritaire sur le printemps (œufs qui descendent, œufs qui rebondissent en fin de partie). Un œuf doré est caché une fois par an en bas de l'accueil, de Stats ou de Joueurs (selon le jour) : le toucher donne le trophée « Chasse aux œufs » (sur sa propre fiche).
  - **Été** : 21 juin → 14 juillet (soleil en haut et vagues en bas de l'accueil, glaces et lunettes de soleil en fin de partie).
  - **Halloween** : 24 octobre → 1er novembre (chauves-souris sur l'accueil, confettis orange et noirs).
- « à quoi » prend la couleur du thème. Tout se coupe avec « Réduire les animations » et l'interrupteur « Thème de saison » (Réglages → Apparence).
- Nouvelle clé locale (à ne pas renommer) : `yz-egg` (œufs trouvés, par année).
- `firestore.rules` ne change pas.

## Tarot solo (version 61)
- Nouveau jeu `tarsolo` : un joueur contre 3 bots, sur le téléphone et sans réseau. Enchères, chien, écart, 18 plis, petit au bout, chelem non annoncé. Pas de poignée.
- Bots volontairement simples : ils n'annoncent jamais plus qu'une Garde, ne voient pas les autres mains et ne comptent pas les cartes.
- La partie est enregistrée au fil des plis : on peut quitter et reprendre. On arrête quand on veut depuis « Scores » ou en fin de donne.
- Stats à part du Tarot entre amis. Ne compte ni pour la couronne ni pour les séries.
- Correction : la suppression de compte n'essaie plus d'effacer le direct des jeux qui n'en ont pas (Playlist, Tarot solo).
- `firestore.rules` ne change pas.

## Tarot solo sans aide (version 62)
- Plus de conseil sur la main aux enchères, plus de cartes grisées. Toucher une carte interdite affiche la règle (« Il faut fournir à pique »).
- `firestore.rules` ne change pas.

## Blackjack et « Quoi de neuf » (version 63)
- Nouveau jeu `blackjack`, jetons fictifs, sans réseau. Seul : 10 mains par table pour avoir une fois et demie ses jetons, mise minimum de plus en plus haute, score = tables passées. À 2 ou 3 : duel sur le même téléphone, paysage obligatoire, le dernier qui a des jetons gagne.
- Règles : 6 paquets remélangés à chaque main, croupier à 17, blackjack 3 pour 2, doubler, partager une fois, side bets Paire et 21+3. Pas d'assurance.
- La partie est enregistrée au fil des mains : on peut quitter et reprendre. Pas de partie en direct.
- Pop-up « Quoi de neuf » à la première ouverture après une mise à jour, seulement s'il y a une ligne pour cette version dans `NEWS` (`index.html`). À remplir pour les gros changements (nouveau jeu…), à laisser vide sinon.
- Nouvelle clé locale (à ne pas renommer) : `yz-news` (dernière version annoncée).
- `firestore.rules` ne change pas.

## Trophées du Tarot solo et du Blackjack (version 64)
- 10 trophées de plus. Tarot solo : Seul contre tous, Trois bouts, Sur ma lancée, Sans filet (or), Grand chelem (or). Blackjack : Vingt et un, Quitte ou double, Dernier debout, Grand joueur (or), Jackpot (or).
- Vingt et un, Quitte ou double et Jackpot ne comptent que les parties terminées depuis la version 64 (`nat`, `tap`, `side` dans les résultats). Les autres comptent aussi les anciennes.
- Règle : chaque jeu ajouté doit avoir ses trophées (`TRO` et `trophiesOf`).
- Pas de ligne dans `NEWS` : mise à jour silencieuse. `firestore.rules` ne change pas.

## Au moins 3 trophées par jeu (version 65)
- 17 trophées de plus : Yahtzee (Sans rature), 421 (Quatre-deux-un, Intouchable, Remontada), Skyjo (Sous zéro, Grand écart, Zéro absolu en or), Shut the Box (Presque, Main sûre, Rageant en or), Farkle (Increvable, Rebond, Coiffé au poteau, Tour de folie en or), Playlist (Fin limier, Jardin secret en or), Tarot (Pile poil).
- Tous calculés sur l'historique. Ceux qui lisent le détail des manches ne comptent que les parties qui l'ont (depuis fin octobre 2026).
- Règle : au moins 3 trophées par jeu.

## Listes de joueurs et historique (version 66)
- « Qui joue ce soir ? » : les 8 habitués en grille, « Comme la dernière fois », les autres repliés, bouton Lancer toujours visible.
- Joueurs : la bande, les autres, les joueurs rangés. Un seul champ pour chercher ou ajouter.
- Ranger un joueur (`hid` sur le joueur) : il sort des listes et des filtres, ses parties et ses stats restent. Il revient tout seul s'il rejoue.
- Historique par mois, 20 parties à la fois. La suppression est dans la fiche de la partie.
- `firestore.rules` ne change pas.

## Soirée et rivalités (version 67)
- La soirée : dès 2 parties à plusieurs le même soir (jusqu'à 6 h du matin), avec classement par adversaires battus et titres (En feu, Lanterne rouge, À un cheveu). Depuis la fin d'une partie ou l'Historique. Marche aussi pour les anciennes parties.
- Rivalités : une ligne au lancement et à la fin d'une partie, sur le duel le plus serré, à partir de 5 parties ensemble.
- Tout est calculé, rien de nouveau n'est enregistré. Annoncé dans « Quoi de neuf ». `firestore.rules` ne change pas.

## Sons (version 68)
- 8 sons fabriqués par le code (dés, dé gardé, carte, pli, jetons, score validé, victoire, trophée), sans fichier, donc hors ligne.
- Coupés au départ, bouton dans les Réglages. Muets quand l'iPhone est en silencieux, et la musique en cours continue.
- Nouvelle clé locale (à ne pas renommer) : `yz-snd`. `firestore.rules` ne change pas.

## Android (version 69)
- Même site, mêmes fichiers. Installation : Chrome, menu ⋮, « Ajouter à l'écran d'accueil » ou « Installer l'application » (bouton aussi dans les Réglages quand Chrome le permet).
- Le bouton ou geste Retour revient à l'écran d'avant au lieu de fermer l'app. À l'accueil, il la quitte.
- Tirer l'écran vers le bas ne recharge plus l'app. Textes adaptés pour les sons et la rotation.
- Rien ne change sur iPhone. `firestore.rules` ne change pas.
