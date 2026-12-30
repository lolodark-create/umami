# Serveur privé EWC

Quiz autonome en un seul fichier HTML : programme de 4 jours à l'Esports World Cup
de Paris (13–16 août, Paris Expo Porte de Versailles).

## Fichiers

| Fichier | Rôle |
|---|---|
| `serveur-prive-ewc.html` | La source. S'ouvre par double-clic, fonctionne hors ligne. Les polices sont chargées depuis Google Fonts. |
| `site/index.html` | La copie publiée. Identique, mais les polices sont incorporées en base64 : aucun appel réseau. |
| `.nojekyll` | Désactive Jekyll sur GitHub Pages. |

Pas de framework, pas de build, pas de dépendance. HTML + CSS + JS seulement.
Aucune donnée n'est stockée : l'état vit en mémoire le temps de la page.

## Modifier le quiz

Tout ce qui est données (jours, créneaux, intitulés, options) est dans l'objet
`CONFIG` en haut du `<script>`. On peut corriger un horaire sans toucher au code.

Après modification de `serveur-prive-ewc.html`, reporter le changement dans
`site/index.html` (même contenu, bloc `@font-face` en base64 conservé).

## Site en ligne

<https://lolodark-create.github.io/umami/>

Servi par la branche `gh-pages`, qui ne contient que `index.html` (la copie de
`site/index.html`) et `.nojekyll`. Pour mettre le site à jour, pousser sur
`gh-pages` — pas sur la branche de travail.

## Note

Ce dépôt était un fork d'Umami. L'application Umami en a été retirée ; il ne reste
que le quiz. L'historique git conserve tout si besoin.
