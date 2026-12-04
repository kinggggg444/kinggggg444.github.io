# Project notes

Site statique de NatsuTech's / Alva Dev (GitHub Pages + Cloudflare Pages, `iodentsu.pages.dev`).
Aucun build : HTML + CSS + JS natifs, ouverts directement. Ne pas introduire de bundler.

## Règles du site
- Chaque page reprend le même `<header class="nav" id="nav">` (8 liens) et le même pied de page.
  Le menu sert la classe `active` sur la page courante.
- Le contenu est bilingue via `data-fr` / `data-en` (script.js remplace l'innerHTML). Toute nouvelle
  chaîne visible doit avoir les deux attributs, sinon elle reste en français quand on passe en EN.
- Le menu passe en burger sous 900 px (8 liens ne tiennent pas entre 761 et 900 px).
- Images des projets : `assets/projects/*.jpg`, vraies captures Playwright des sites en ligne.
- `index.html` : section `home-live` en 4 colonnes (repli 2 colonnes sous 1180 px, 1 sous 760 px).
  Toute nouvelle carte doit garder les attributs `data-fr` / `data-en`.

## Pages
- `realisations.html` : projets réels en ligne (DENTSU DARK AI, DENTSU MINI BOT, DENTSU-SONORA, DENTSU FREE PANEL) + support du dev.
- `collaborations.html` : VARNOX TECH, TRASHCORE, CID ERROR 404. Liens officiels à ajouter
  quand les partenaires les fournissent (un encart le dit explicitement).
- `projets.html` : concepts visuels de démonstration, conservés tels quels.

## Identité
- Chaîne WhatsApp : https://whatsapp.com/channel/0029VbC1s7fFnSz1YhZYc01h
- Bot Telegram : https://t.me/dentsu_mini_bot — support : https://t.me/Natsu_or_Dentsu
- WhatsApp : +242 05 332 3191

## Git
- Dépôt distant : https://github.com/kinggggg444/kinggggg444.github.io (branche `main`).
- L'utilisateur écrit en français : répondre en français, même si le site reste bilingue.
- Authentification : `git` utilise le helper `../.gh/git-credential-helper.sh` (jeton hors dépôt,
  jamais commité). `git push` sur `main` fonctionne sans redemander de code.
