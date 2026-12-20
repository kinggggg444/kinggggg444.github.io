# BAN BOT WHATSAPP V3 — guide Telegram

**Bot :** <https://t.me/ban_bot_whatsapp_v3bot> (`@ban_bot_whatsapp_v3bot`)
**Type :** bot Telegram de signalement de numéros WhatsApp, avec le script `curl -sS + JS` livré avec le bot.
**Auteur :** NatsuTech's / Alva Dev 🇨🇬 — All Project.

![Aperçu du bot Telegram BAN BOT WHATSAPP V3](../assets/projects/ban-bot-v3.svg)

## 1. Démarrer le bot

1. Sur Telegram, ouvre <https://t.me/ban_bot_whatsapp_v3bot>.
2. Appuie sur **Démarrer** (commande `/start`).
3. Le menu et ses boutons s'affichent : une action par bouton.

## 2. Signaler un numéro

1. Choisis l'action de signalement dans le menu.
2. Envoie le numéro cible au **format international** (exemple : `+242 06 123 4567`).
3. Le bot confirme la cible et le statut de la demande, directement dans le chat.

## 3. Récupérer le script

Le menu **Script** renvoie le fichier prêt à copier :

- `curl -sS` : l'appel réseau silencieux (sans barre de progression) ;
- `JS` : le script JavaScript à utiliser avec le bot.

Exemple d'utilisation dans Telegram (les commandes exactes sont celles du menu `/start`) :

```text
/start                      # ouvrir le menu du bot
/ban +242 06 123 4567       # exemple : envoyer un numéro à signaler
/script                     # récupérer le script curl -sS + JS
```

![Schéma du parcours d'une demande](../assets/docs/banbot-flow.svg)

## 4. Suivi et support

- Chaque demande a son **statut** dans le chat (envoyée, traitée…).
- Un souci ou une question : <https://t.me/Natsu_or_Dentsu> — réponse rapide, 7 jours sur 7.
- WhatsApp : <https://wa.me/242053323191> (+242 05 332 3191).

## 5. Règles d'usage

> ⚠️ **Outil de modération.** À utiliser pour signaler des numéros indésirables, dans le respect des règles de WhatsApp et de Telegram.
>
> - N'utilise le bot que pour des numéros qui t'ont réellement causé un problème (spam, arnaque, harcèlement).
> - Pas de signalements en masse contre des personnes sans motif : c'est contraire aux règles des plateformes et cela peut avoir des conséquences pour ton propre compte.
> - Le script est fourni à titre éducatif pour comprendre le fonctionnement du bot ; ne le détourne pas pour cibler des tiers.
