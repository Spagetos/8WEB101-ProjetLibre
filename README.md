# ZGames — 8WEB101 · Projet libre

## Équipe

| Prénom Nom | Rôle principal |
|---|---|
| _Olivier Bouhours (membre A)_ | Architecture, intégration de Phaser, jeux d'arcade, déploiement |
| _Matteo Giuffrè (membre B)_ | Interface et catalogue, jeux de réflexion et de stratégie, responsive et tests |


## L'idée du projet

**ZGames** est une plateforme Web interactive qui regroupe plusieurs mini-jeux accessibles directement depuis un navigateur. Le site permet aux utilisateurs de découvrir différents types de jeux (**arcade**, **réflexion** et **stratégie**) à travers une interface intuitive et organisée. Chaque jeu est présenté dans un catalogue, avec recherche et filtres par catégorie, qui permet de choisir facilement celui auquel on veut jouer. L'objectif est de proposer une plateforme conviviale, offrant une expérience de jeu simple et accessible (sans installation ni compte), avec une variété de divertissements au sein d'un même environnement numérique.

### Jeux disponibles

Tous les jeux sont adaptés des **exemples officiels de Phaser** (<https://labs.phaser.io/>, dépôt <https://github.com/phaserjs/examples>, dossier `public/src/games`). Le code d'origine est conservé autant que possible ; les modifications sont décrites en tête de chaque fichier de `js/games/`.

| Jeu | Catégorie | Exemple Phaser d'origine | Adaptations ZGames |
|---|---|---|---|
| Snake | Arcade | `games/snake` (parties 7 et 8) | Score et record, écran de départ et de fin, ZQSD et glisser au doigt, rendu amélioré (damier, dégradé, yeux, fruit animé) |
| Casse-briques | Arcade | `games/breakout` | Score (10 points par brique), 3 vies, contrôle au clavier |
| Stacker | Arcade | `games/stacker` | Textes en français, police chargée localement, événements clavier mis à jour pour Phaser 3.80 |
| Memory | Réflexion | `games/card memory` (Francisco Pereira) | Textes en français, record = vies restantes, correction d'une variable non définie |
| Emoji Match | Réflexion | `games/emoji match` (d'après Tom Miller) | Textes en français, record de la plateforme, correction du double comptage d'une paire |
| Flood Fill | Stratégie | `games/flood fill` | Coups restants dans le HUD et record, clic pour rejouer, mode triche retiré |

Les meilleurs scores sont enregistrés dans le navigateur (`localStorage`).

## Technologies choisies

- **HTML, CSS, JavaScript** (sans framework, sans étape de compilation)
- **Phaser 3** (moteur de jeux 2D en JavaScript) : <https://phaser.io/>
- **Git / GitHub** pour le versionnement et l'hébergement (GitHub Pages)

## Dépôt Git

Lien : https://github.com/Spagetos/8WEB101-ProjetLibre

## Accéder au projet

Lien : https://spagetos.github.io/8WEB101-ProjetLibre/ZGames_V2/index.html

![QR Code](ZGames_V2/sitewebqrcode.png)

## Structure

```
index.html            Accueil + catalogue
jeu.html              Page de jeu générique (jeu.html?id=snake)
css/style.css         Styles
js/catalogue.js       Liste des jeux (titre, catégorie, description, commandes)
js/zg.js              Utilitaires communs : scores, HUD, contrôles, écran de fin
js/main.js            Rendu du catalogue, recherche, filtres
js/game-page.js       Chargement du jeu et lancement de Phaser
js/games/*.js         Un fichier par jeu (scènes Phaser adaptées des exemples officiels)
assets/<jeu>/         Images, sons et polices des exemples Phaser (copie locale)
lib/phaser.min.js     Phaser 3.80.1
```


## Plan de travail

### Tâches, responsables et échéances

| # | Tâche | Responsable | Échéance |
|---|---|---|---|
| 1 | Rédaction de l'énoncé et du plan de travail | Membres A et B | 12 oct. 2026 |
| 2 | Création du dépôt GitHub, structure des dossiers, conventions | Membre A | 14 oct. 2026 |
| 3 | Maquette de l'interface et charte graphique | Membre B | 19 oct. 2026 |
| 4 | Page d'accueil et catalogue (recherche, filtres) | Membre B | 26 oct. 2026 |
| 5 | Page de jeu générique, intégration de Phaser, sauvegarde des scores | Membre A | 26 oct. 2026 |
| 6 | Jeux d'arcade : Snake, Casse-briques et Stacker (adaptation des exemples Phaser) | Membre A | 6 nov. 2026 |
| 7 | Jeux de réflexion : Memory et Emoji Match (adaptation des exemples Phaser) | Membre B | 6 nov. 2026 |
| 8 | Jeu de stratégie : Flood Fill (adaptation de l'exemple Phaser) | Membre B | 16 nov. 2026 |
| 9 | Adaptation mobile (responsive, contrôles tactiles) et accessibilité | Membre B | 23 nov. 2026 |
| 10 | Tests sur plusieurs navigateurs et corrections | Membres A et B | 30 nov. 2026 |
| 11 | Déploiement sur GitHub Pages et documentation (README) | Membre A | 4 déc. 2026 |
| 12 | Préparation de la présentation finale | Membres A et B | 7 déc. 2026 |

### Risques identifiés et solutions de repli

| Risque | Impact | Solution de repli |
|---|---|---|
| Courbe d'apprentissage de Phaser plus longue que prévu | Retard sur les jeux | Partir des exemples officiels de Phaser et commencer par les plus simples (Snake, Casse-briques) ; en dernier recours, coder un jeu en Canvas 2D natif. |
| Retard sur le développement d'un ou plusieurs jeux | Catalogue incomplet | Définir un minimum viable : catalogue + 1 jeu par catégorie (3 jeux). Les autres jeux sont des bonus livrés s'il reste du temps. |
| CDN ou connexion Internet indisponible | Les jeux ne se chargent pas | Phaser est copié en local dans `lib/` et les ressources des exemples dans `assets/` : le site fonctionne sans Internet. |
| Conflits Git entre membres | Perte de temps, code écrasé | Une branche par fonctionnalité, pull requests relues, un fichier par jeu pour limiter les conflits, commits fréquents. |
| Mauvais rendu sur mobile | Expérience dégradée | Mise à l'échelle automatique de Phaser (`Scale.FIT`), contrôles tactiles ; à défaut, indiquer que le jeu se joue de préférence sur ordinateur. |
| Absence ou indisponibilité d'un membre | Tâches bloquées | Tâches documentées dans le dépôt, relecture en binôme pour que chacun connaisse le code des autres, redistribution en réunion hebdomadaire. |
| Stockage local indisponible (navigation privée) | Scores non sauvegardés | Accès au `localStorage` protégé par `try/catch` : les jeux restent jouables, seuls les records ne sont pas conservés. |

## Crédits et licences

- **Phaser 3** : © Phaser Studio Inc., licence MIT — <https://phaser.io/>
- **Code des jeux** : adapté des exemples officiels de Phaser, licence MIT — <https://github.com/phaserjs/examples>
- **Images, sons et polices** (`assets/`) : copiés depuis les exemples Phaser. D'après le dépôt des exemples, ces ressources **ne sont pas** sous licence MIT : elles sont utilisées ici uniquement dans un cadre pédagogique, sans usage commercial ni publicité.
- **Memory** : jeu « Card Memory » de Francisco Pereira (Gammafp). Musique « Fat Caps » par Audionautix, licence Creative Commons Attribution 4.0 — <http://audionautix.com/>
- **Emoji Match** : d'après le jeu de Tom Miller — <https://codepen.io/creativeocean/full/OeKjmp>
