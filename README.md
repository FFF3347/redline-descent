# REDLINE DESCENT

**V0.2.0 — REALISTE DEPART AVION**

Production originale : saut depuis un avion cargo (rampe arrière ouverte,
sac rouge largué le premier, lampe verte, course sur la rampe, chute libre
cinématique puis poursuite), descente wingsuit dans un canyon, en un seul
`index.html` autonome (Three.js chargé depuis un CDN avec serveurs de
secours et message d'erreur clair si tout échoue, aucun asset externe).

## Le principe

1. Le sac glisse par la rampe et tombe le premier ; tu sautes après lui
   (séquence skippable, retry ensuite immédiat en poursuite).
   Rattrape le **sac rouge unique** et son ruban de lumière clignotante.
   La prise déclenche un ralenti de 0,5 s.
2. Frôle les parois : la proximité accélère le vol et rapporte des points.
3. Après la prise seulement, ouvre le parachute (**E**) le plus haut
   possible : la **hauteur d'ouverture** s'affiche en très grand nombre
   et forme le score de base. Les bonus sont plafonnés (proximité
   30 pts max, atterrissage 20 pts max) : la hauteur domine toujours.
4. Atterris en douceur, idéalement dans la zone jaune.
   Échec = écran blanc, retry immédiat (bouton, **R** ou Entrée, < 1 s).

Vol modélisé simplement : portance, traînée quadratique, piqué (dive),
ressource (flare), inclinaison (bank), tonneau (roll), décrochage à
basse vitesse.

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
| En mobilité / Tactile | Deux pouces : gauche piloter, droit ROLL / ATTEINDRE / PARA |

Menu pause complet : onglets **Carte / Contrôles / Réglages / Sortie**,
bouton **Reprendre** toujours visible. Réglages : sensibilité, axe
vertical inversé, qualité, son, vibrations.

## Soutenir

Bouton **Soutenir (PayPal)** dans le jeu.
Facultatif. Le jeu reste gratuit.

## État

Refonte V0.2 : pilote humain articulé (casque à visière miroir, doigts,
membranes wingsuit, harnais, poses bank/dive/flare/reach/catch/parachute,
tête qui précède l'inclinaison), avion cargo détaillé (soute, sièges,
caisses, lampes, rampe, hélices), canyon en textures procédurales
(strates, bump), soleil et ombres, brume, nuages en sprites, rivière
réfléchissante, végétation, éboulis, oiseaux, poussière, tone mapping
ACES, qualité adaptative. Gameplay inchangé : prise, ralenti 0,5 s,
parachute après la prise, score = hauteur d'ouverture, pause complète,
Soutenir (PayPal), En mobilité / Tactile.

Preview seulement : aucun déploiement production (pas de GitHub Pages)
avant validation en conditions réelles. Badge « V0.2.0 REALISTE DEPART
AVION » visible en permanence dans le jeu pour identifier la version
testée.

Inspiration : fiche Vivier n° 113 — aucun texte, lieu ni asset copié,
mécaniques réinterprétées dans une production originale.

## Corrections V0.2 (revue bloquants)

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
  ombres 1024 (512 puis coupées si le mobile peine), auto-pause si
  l'onglet est masqué ou la fenêtre perdue.
- Matériaux : tôle avion à panneaux et rivets, trame textile
  (combinaison, membranes, voile, sac), bois des caisses, plancher
  métal antidérapant, roche en relief renforcé, rivière en eau.
