# Project notes

Site statique de NatsuTech's / Alva Dev (GitHub Pages + Cloudflare Pages, `iodentsu.pages.dev`).
Aucun build : HTML + CSS + JS natifs, ouverts directement. Ne pas introduire de bundler.

## Règles du site
- Chaque page reprend le même `<header class="nav" id="nav">` (8 liens) et le même pied de page.
  Le menu sert la classe `active` sur la page courante.
- Le contenu est bilingue via `data-fr` / `data-en` (script.js remplace l'innerHTML). Toute nouvelle
  chaîne visible doit avoir les deux attributs, sinon elle reste en français quand on passe en EN.
- Le menu passe en burger sous 900 px (8 liens ne tiennent pas entre 761 et 900 px).
- Images des projets : `assets/projects/*.jpg`, vraies captures des sites en ligne (DENTSU).
  Les visuels MOB-X-ULTRA, BAN BOT et Termux sont des illustrations SVG maison (`assets/projects/*.svg`,
  `assets/docs/*.svg`) : le dire sur le site (elles ne sont pas présentées comme des captures réelles).
- `index.html` : section `home-live` = 6 cartes, 3 colonnes sur desktop (repli 2 sous 1180 px, 1 sous 760 px).
  Toute nouvelle carte doit garder les attributs `data-fr` / `data-en`.
- Le pied de page contient un lien `Docs` vers `documentation.html` (même pied de page partout).
- Le menu reste à 8 liens : la documentation n'est pas dans le menu, elle est liée depuis l'accueil,
  `realisations.html` et le pied de page.

## Pages
- `realisations.html` : projets réels en ligne (DENTSU DARK AI, DENTSU MINI BOT, DENTSU-SONORA, DENTSU FREE PANEL,
  MOB-X-ULTRA `#mob-x-ultra`, BAN BOT WHATSAPP V3 `#ban-bot`), galerie docs/Termux `#docs`, bloc
  `#securite` (cybersécurité / hacking éthique, sans outils de phishing) + support du dev.
- `documentation.html` : guides illustrés (MOB-X-ULTRA, Ban Bot V3, méthode Termux, charte sécurité, fichiers Markdown).
  Contenu source en Markdown dans `docs/` (README, mob-x-ultra, ban-bot-v3, termux, securite-ethique).
- `index.html` : hero, bande défilante `.marquee` (logos animés), services, réalisations (6 cartes), teaser docs, technologies.
- `collaborations.html` : VARNOX TECH, TRASHCORE, CID ERROR 404. Liens officiels à ajouter
  quand les partenaires les fournissent (un encart le dit explicitement).
- `projets.html` : concepts visuels de démonstration, conservés tels quels.

## Effets & JS (ajoutés à la fin de style.css / script.js)
- CSS : keyframes `alva*` (logo de marque animé, marquee, ping des pastilles, flottement), reflet souris
  `.real-card:before`, `.shot-frame`, `.doc-*`, `.ethic-*`, `.stat-row`. `prefers-reduced-motion` respecté.
- JS (2e IIFE dans script.js) : barre de progression `.scroll-progress`, reflet `--mx/--my`,
  boutons `[data-copy]` des `.codeblock` (classe `codeblock-top`), compteurs `[data-count]`.
- SVG animé : `assets/logo-alva.svg` (SMIL, utilisé sur `documentation.html`).

## Identité
- Chaîne WhatsApp : https://whatsapp.com/channel/0029VbC1s7fFnSz1YhZYc01h
- Bot Telegram : https://t.me/dentsu_mini_bot — support : https://t.me/Natsu_or_Dentsu
- WhatsApp : +242 05 332 3191
- MOB-X-ULTRA : https://mob-x-ultra.vercel.app/ (bot WhatsApp, jumelage par code à 8 caractères, web + Telegram)
- BAN BOT WHATSAPP V3 : https://t.me/ban_bot_whatsapp_v3bot (bot Telegram, script curl -sS + JS)

## Git
- Dépôt distant : https://github.com/kinggggg444/kinggggg444.github.io (branche `main`).
- L'utilisateur écrit en français : répondre en français, même si le site reste bilingue.
- Authentification : `git` utilise le helper `../.gh/git-credential-helper.sh` (jeton hors dépôt,
  jamais commité). `git push` sur `main` fonctionne sans redemander de code.

## Déploiement (mise à jour 23/12/2026)
- Le domaine `iodentsu.thedev.id` n'a plus de DNS : le fichier `CNAME` a été supprimé et le domaine
  personnalisé retiré des réglages GitHub Pages (HTTPS forcé). Le site est servi sur
  https://kinggggg444.github.io/ (Pages construit depuis `main`).
- Pour remettre le domaine un jour : recréer le DNS `CNAME iodentsu` → `kinggggg444.github.io`,
  puis remettre `CNAME` (contenu `iodentsu.thedev.id`) et déclarer le domaine dans Pages.
