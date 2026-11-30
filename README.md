# Brainrot Baston

Le jeu de baston des **Brainrots de San Carbonara**, dans le navigateur. Seize combattants inventés (une spatule furieuse, un croissant kamikaze, une pantoufle terrible, Mattarello le justicier, Peperoncino le caïd qui crache du feu…), des objets qui tombent du ciel et une arène qui rétrécit.

Les personnages de la chaîne (Spatulino, Croissantino, Mamma Pantoufla, Melonzo, Gelatino, Lampadino, Formaggio, Tortellino, Mattarello et Peperoncino) ont leur nouveau look dessiné, le même que dans les vidéos : une planche d'images par personnage dans `img/` (corps, yeux et bouches qui changent quand ils frappent ou prennent un coup). Les autres gardent leur dessin d'origine.

**Jouer :** https://troplife56-source.github.io/Brainrot-Baston/

## En un coup d'œil

- **Accueil** : choisis ton brainrot avec les flèches (ou en glissant le doigt), puis **JOUER** lance tout de suite une partie contre 3 bots.
- **Défi du jour** : un nouveau défi chaque jour (gagner ou faire 3 K.O. avec un perso imposé). Réussis-les à la suite pour faire monter ta série 🔥.
- **Progression** : victoires, K.O., record et série sont gardés sur l'appareil. Trois persos se débloquent : **Mattarello** (1 victoire ou 3 parties), **Olivetta** (10 K.O. au total) et **Grattugia** (1 défi du jour réussi).
- **Sur téléphone** : l'arène prend tout l'écran, la caméra suit l'action et zoome quand l'arène rétrécit. Le jeu s'installe sur l'écran d'accueil (« Ajouter à l'écran d'accueil »).

## Modes

- **Quiz de l'école** : 10 questions de culture générale posées par le prof Mattarello (les mêmes que dans les vidéos, et bien d'autres). Trois élèves proposent chacun une réponse : touche la bonne avant la fin du temps. Le record est gardé sur l'appareil.
- **Les différences** : deux images (parc, plage ou classe), des différences à toucher avant la fin du chrono. Chaque niveau est plus dur que le précédent : plus d'objets, plus de différences, des changements plus discrets (yeux, chaussures, nombre de pétales, heure de l'horloge…) et moins de temps. Une erreur coûte 3 secondes, un indice par niveau. Le jeu reprend au dernier niveau atteint.

- **Rapide** (bouton JOUER) : toi contre 3 bots.
- **Entre amis** : jusqu'à 4 joueurs sur un clavier (ou J1 au joystick tactile sur téléphone), les places vides peuvent être des bots.
- **En ligne** : un joueur crée une partie et envoie le code de 4 lettres, les autres le tapent dans l'onglet « En ligne ». Pas besoin de compte. Le téléphone ou l'ordinateur de l'hôte fait tourner la partie.
- **Entraînement** : toi contre un mannequin, pour tester les persos.

Réglages (partie perso) : chacun pour soi, 2 contre 2 ou Pizza Bomba ; arène nappe, pizza géante ou patinoire ; vitesse, vies, manches, objets et force des bots.

## Commandes

| | Bouger | Attaque | Dash | Chambrer |
|---|---|---|---|---|
| J1 (AZERTY) | Z Q S D | A | E | X |
| J2 | Flèches | Entrée | Maj droite | Ctrl droit |
| J3 | T F G H | R | Y | V |
| J4 | I J K L | U | O | N |
| Souris (J1) | le perso suit le curseur | A ou clic gauche | clic droit ou Espace | X |

En partie rapide, J1 peut aussi jouer avec les flèches et Entrée.

**Super attaque** : attaque + dash en même temps quand la jauge dorée est pleine (touche E à la souris, bouton Super sur téléphone).

## Statistiques (Google Analytics)

Le jeu envoie quelques événements pour savoir ce qui plaît : `play` (type de partie, perso), `match_end` (résultat, place, K.O., durée), `rematch`, `daily_done`, `unlock`, `share`, `channel_click`, `online_create`, `online_join`, `open_party`, `open_online`, `quiz_start`, `quiz_end` (score), `diff_start`, `diff_win`, `diff_lose` (niveau).

## Technique

Tout le jeu tient dans `index.html` (HTML, CSS et JavaScript sans dépendance à installer), plus les planches d'images des personnages dans `img/` (si une image ne charge pas, le perso garde son ancien dessin). `manifest.webmanifest` et les icônes permettent de l'ajouter à l'écran d'accueil, et `preview.png` est l'image affichée quand on partage le lien. Le mode en ligne utilise [PeerJS](https://peerjs.com/) : les appareils se connectent directement entre eux en WebRTC, sans serveur à gérer. Sur certains réseaux très verrouillés (wifi d'école ou d'entreprise), la connexion peut échouer.

Chaîne YouTube : https://www.youtube.com/channel/UCUxAoAoIPwp0w2XtL8-iJ9w (constante `CHANNEL_URL` en haut du script). Le bouton de l'accueil ouvre directement la demande d'abonnement, celui de l'écran de fin ouvre les Shorts.
