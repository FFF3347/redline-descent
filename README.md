# REDLINE DESCENT

**V0.1.0 — PROTOTYPE CANYON**

Production originale : descente wingsuit dans un canyon, en un seul
`index.html` autonome (Three.js chargé depuis un CDN avec serveurs de
secours et message d'erreur clair si tout échoue, aucun asset externe).

## Le principe

1. Rattrape le **sac rouge unique** et son ruban de lumière clignotante.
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

Prototype en preview seulement : aucun déploiement production (pas de
GitHub Pages) avant validation en conditions réelles. Badge
« V0.1.0 PROTOTYPE CANYON » visible en permanence dans le jeu pour
identifier la version testée.

Inspiration : fiche Vivier n° 113 — aucun texte, lieu ni asset copié,
mécaniques réinterprétées dans une production originale.
