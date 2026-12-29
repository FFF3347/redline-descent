# REDLINE DESCENT

**V0.4.0 — AVION GLB CC0**

Production originale : saut depuis un avion de largage (porte latérale
ouverte, sac rouge largué le premier, pilote qui franchit le seuil,
chute libre cinématique puis poursuite), descente wingsuit, en un seul
`index.html` (Three.js + GLTFLoader en modules ES via importmap, même
instance de Three ; repli Three.js classique avec serveurs de secours
et message d'erreur clair si tout échoue).

## Avion GLB (CC0)

L'avion de largage est un modèle GLB **CC0** chargé depuis un CDN
(aucun asset copié dans ce dépôt) :

- Source : <https://3dassets.dev/assets/aircraft-fleet-and-airfield-skydiving-jump-plane-e6f728ea>
- Licence : <https://3dassets.dev/license> (CC0)
- Fichier chargé : <https://cdn.3dassets.dev/assets/32580/v1/model.glb>
  (1,0 Mo, 29 966 triangles, 13,56 × 3,21 × 11,43 m, nez +Z, porte
  cargo latérale gauche, clips `prop-spin` / `open` / `close`)

Intégration V0.4.0 : échelle 1,55 (envergure ~21 m, cohérente avec le
pilote debout), hélices sur le clip `prop-spin`, porte pilotée en
scrub déterministe sur les clips `open` / `close` (ouverture avant la
sortie du sac, fermeture pendant l'éloignement, gelée en pause comme
le reste du monde). Séquence de départ adaptée à la porte latérale,
travelling extérieur côté porte, mêmes timings et même gameplay
(sac à 1,45 s, saut à 2,75 s, poursuite à 4,6 s, skip inchangé).
**Repli** : si le CDN GLB échoue, ou si le boot retombe sur Three.js
classique (sans GLTFLoader), l'avion cargo procédural d'origine et sa
séquence rampe arrière sont conservés tels quels. Le GLB ne bascule
jamais en pleine intro procédurale (pas de téléportation) : il prend
le relais à la bascule en poursuite ou au prochain départ.

## Six défis sélectionnables

| Défi | Repères | Instructeur | Plateforme mobile bonus |
|---|---|---|---|
| Fjord aux cascades | cascade, arche, village, prairie | Mara Voss | barge du village |
| Canyon du train | train, tunnel, signaux | Hugo Perrin | wagon-plateforme |
| Tempête en mer | phare, porte-avions, éclairs, pluie | Inès Kade | ponton de secours |
| Ville sous la pluie | nuit, pont, toits de verre | Noah Serrat | terrasse mobile |
| Glace et avalanche | crevasses, séracs, avalanche, neige | Lina Brandt | traîneau de secours |
| Gouffre de la forêt | forêt, lac turquoise, oiseaux | Tomás Rey | radeau du lac |

Principes génériques de leçons de vol, réinterprétés sans copier aucun
nom, visuel, musique ni niveau existant : un instructeur original par
lieu présente la leçon, chaque lieu a sa **certification Bronze / Argent /
Or**, cinq **anneaux optionnels** (+15 pts chacun, positions propres à chaque
lieu, franchissables en vol libre **et sous voile**), une **cible
d'atterrissage de précision** (jusqu'à 50 pts, 0 au-delà de 60 m, aucun
plancher), une **plateforme mobile** 18×12 m à toucher au posé (**+60 pts**,
sans précision cible : elle bouge, elle paie plus que la cible) et un **score décomposé lisible** ligne par
ligne. **Records en localStorage, un par lieu** (score, certification,
anneaux), affichés sur les cartes du menu. Sélection au menu, touches
1-6, ou LB/RB à la manette.

## Le principe

1. Le sac sort par la porte latérale et tombe le premier ; tu sautes
   après lui (séquence skippable, retry ensuite immédiat en poursuite).
   En repli procédural : sac par la rampe arrière, lampe verte, course
   sur la rampe.
   Rattrape le **sac rouge unique** et son ruban de lumière clignotante.
   La prise déclenche un ralenti de 0,5 s.
2. Frôle les parois : la proximité accélère le vol et rapporte des points
   (plafond 30). Traverse les anneaux dorés si ta ligne le permet.
3. Après la prise seulement, ouvre le parachute (**E**) le plus haut
   possible : la **hauteur d'ouverture** forme la base du score.
4. Atterris en douceur au centre de la cible (+50 max), ou sur la
   plateforme mobile (+60, sans précision cible — pas de double comptage).
   Échec = écran blanc, retry immédiat (bouton, **R** ou Entrée, < 1 s).

Score décomposé : hauteur d'ouverture + anneaux + proximité + précision
+ plateforme mobile. La hauteur domine toujours. En échec, le tableau
montre la même addition exacte, en « total provisoire non enregistré ».
Certifications recalibrées sur la physique réelle (glide, hauteur
atteignable) : Bronze 100-110, Argent 150-160, Or 205-215 selon le lieu.

## Contrôles

| Entrée | Action |
|---|---|
| Flèches / WASD | Inclinaison (bank) et ressource / piqué |
| Espace | Roll (tonneau) |
| B (maintenir) | Tendre le bras, atteindre le sac de plus loin (freine et fait chuter : à doser) |
| E | Parachute (après la prise du sac) |
| P / Échap | Pause |
| R | Recommencer tout de suite |
| Manette | Stick gauche piloter, A roll, X atteindre, Y parachute, Start pause/reprise, LB/RB onglets en pause, A/B reprendre |
| En mobilité / Tactile | Deux pouces : gauche piloter, droit ROLL / ATTEINDRE / PARA — le pilotage tactile ne met **jamais** en pause ; seul le bouton ❚❚ (haut droite) le fait |

Menu pause complet : onglets **Carte / Contrôles / Réglages / Sortie**
(carte légendée : toi, sac, anneaux, plateforme, cible), bouton
**Reprendre** et **Soutenir (PayPal)** toujours visibles. La pause gèle
tout le temps de jeu : plateforme, train, avalanche, météo, bannières.
HUD de vol masqué en pause et en fin de partie. Réglages : sensibilité,
axe vertical inversé, qualité, son, vibrations.

## Soutenir

Bouton **Soutenir (PayPal)** visible sans défilement au menu, en pause
et en fin de partie.
Facultatif. Le jeu reste gratuit.

## V0.4.0 (avion GLB CC0, départ par la porte)

- Boot module ES + importmap : Three.js et GLTFLoader partagent la
  même instance ; repli classique (CDN de secours) sans loader, avion
  procédural ; chien de garde 12 s, instance Three verrouillée au
  premier démarrage (aucun double boot).
- GLB CC0 en enfant du groupe avion existant : menu (porte ouverte,
  pilote présenté au seuil), intro porte latérale (sac puis pilote),
  éloignement en poursuite/sous voile porte refermée, hélices
  `prop-spin` en continu, pause gelée (mixer à dt=0).
- Badge « V0.4.0 AVION GLB CC0 » partout (titre, badge permanent,
  écran d'erreur CDN, `VERSION`). Pause tactile V0.3.1 conservée,
  bouton ❚❚ en bascule sur le `click` seul (voir ci-dessous).
- Ouverture sombre derrière la porte : dalle raccourcie (2,90 m,
  recentrée sur le seuil sac/pilote) pour ne plus dépasser la
  silhouette du fuselage, cadre jaune pour lire la porte d'un coup
  d'œil.

## Corrections V0.3.1 (bug tactile : pause dès qu'on touche l'écran)

- Cause : l'auto-pause écoutait `window blur` et `pagehide` en plus de
  l'onglet masqué. Sur iOS / en iframe, un toucher de pilotage peut
  faire perdre le focus à la fenêtre (ou émettre un événement
  parasite) : le jeu se mettait en pause dès qu'on touchait l'écran.
  Le stick gauche, lui, ne consommait pas ses événements
  (`preventDefault` absent), laissant passer clic synthétique et
  changement de focus.
- Correction : écouteurs `blur`/`pagehide` supprimés. L'auto-pause ne
  subsiste que si l'onglet est réellement masqué
  (`visibilityState === 'hidden'`). La pause ne vient plus que du
  bouton ❚❚, de Start (manette), de P/Échap — ou de l'onglet masqué.
- Tous les événements de pilotage tactile (stick, ROLL, ATTEINDRE,
  PARA) sont consommés sur place : `preventDefault` +
  `stopPropagation` + capture du pointeur, `touch-action:none`,
  clic synthétique et appui long bloqués en capture dans la zone
  tactile, aucun vol de focus. Bouton pause explicite : bascule sur
  le `click` **seul**, jamais sur le `pointerdown` (qui ne fait que
  stopper la propagation, sans `preventDefault`, pour que le click
  natif soit toujours émis) : un appui court ou long (> 700 ms) ne
  produit donc qu'un seul click et une seule bascule, et le click
  clavier (Entrée sur le bouton focalisé) bascule de la même façon.

## Corrections V0.3.0 (revue bloquants)

- Score : plateforme +60 (18×12 m, sans précision cible) rentable face à
  la cible +50 max ; précision sans plancher, paliers alignés sur les
  cercles peints (6/13/30/60 m) ; tableau d'échec à addition exacte
  (total provisoire non enregistré) ; certifications 100-110 / 150-160 /
  205-215 (calibrées sur un vol réel autopiloté, pas sur le maximum théorique). Capture de score issue d'un atterrissage réel, pas d'un debug.
- Pause : horloge du monde gelée (plateforme, train, avalanche, météo,
  oiseaux, poussière, bannières, caméra) ; HUD masqué en pause et en fin.
- Teintes : la carte roche brune ne multiplie plus les couleurs des
  lieux thématisés (glace bleu-blanc, fjord vert, gouffre forêt) ; pins
  et buissons retirés de la glace, de la mer et de la ville ; rochers
  teintés par lieu.
- Props : collisions sur arche, portail et voûte du tunnel, pont et
  pylônes, porte-avions et ses avions, phare, train (dynamique),
  signaux, séracs, blocs de crevasse, arbres, bottes de foin, rochers,
  pins et buissons génériques ; village du fjord et versant d'avalanche
  déplacés hors couloir.
- Anneaux : positions par lieu sur les repères de la leçon, franchissables
  sous voile ; objectif explicite après la prise (cible +50 / plateforme +60).
- Sac : vitesse d'intro conservée à la bascule en poursuite (aucun reset
  arbitraire), traînée progressive vers sa dérive lente ; cap respecté
  au retry et au skip.
- Carte de pause légendée (anneaux, plateforme, cible) ; PayPal visible
  sans défilement au menu, en pause et en fin.

## État

Base V0.2 conservée : pilote humain articulé (casque à visière miroir, doigts,
membranes wingsuit, harnais, poses bank/dive/flare/reach/catch/parachute,
tête qui précède l'inclinaison), avion cargo procédural détaillé en repli
(soute, sièges, caisses, lampes, rampe, hélices), canyon en textures procédurales
(strates, bump), soleil et ombres, brume, nuages en sprites, rivière
réfléchissante, végétation, éboulis, oiseaux, poussière, tone mapping
ACES, qualité adaptative. Gameplay inchangé : prise, ralenti 0,5 s,
parachute après la prise, score = hauteur d'ouverture, pause complète,
Soutenir (PayPal), En mobilité / Tactile.

Preview seulement : aucun déploiement production (pas de GitHub Pages)
avant validation en conditions réelles. Badge « V0.4.0 AVION GLB CC0 » visible en permanence dans le jeu pour identifier la version
testée.

Inspiration : fiche Vivier n° 113 — aucun texte ni lieu copié,
mécaniques réinterprétées dans une production originale. Seul asset
externe : l'avion GLB CC0 ci-dessus, chargé depuis son CDN d'origine.

## Corrections V0.2 (revue bloquants, conservées)

- Intro : travelling continu sans coupe ni flash — soute (pilote, sac,
  rampe et panneau de lampes rouge/verte dans le cadre), sortie par la
  rampe, côté avion, puis derrière le pilote ; bascule en poursuite sur
  place, sans téléportation. Bouton tactile « PASSER L'INTRO » affiché
  pendant toute la séquence (Espace aussi).
- Échelle réelle debout (~1,80 m) : pieds sur le plancher puis sur la
  pente de la rampe ; sac posé sur la surface, taille réelle.
- HUD tactile sans chevauchement en 844×390 et 390×844 : objectif qui
  passe à la ligne, ATTEINDRE lisible en entier, stick et boutons
  dégagés des jauges.
- Poursuite plus proche, zoom à la prise (ralenti 0,5 s conservé).
- Parachute : ailes repliées le long du corps, mains aux élévateurs,
  sac sanglé visible devant le torse, bannière effacée à l'ouverture
  pour laisser le score et la voile lisibles.
- Collision paroi alignée sur le visuel (même fonction de relief pour
  la géométrie et la collision), bouts d'aile et extrémités de voile
  testés.
- Perf mobilité : DPR plafonné à 1,5 en automatique (1 en économe),
  ombres 1024 (512 puis coupées si le mobile peine), auto-pause
  uniquement si l'onglet est réellement masqué (V0.3.1 : plus
  d'auto-pause sur perte de focus de la fenêtre).
- Matériaux : tôle avion à panneaux et rivets, trame textile
  (combinaison, membranes, voile, sac), bois des caisses, plancher
  métal antidérapant, roche en relief renforcé, rivière en eau.
