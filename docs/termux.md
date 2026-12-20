# Méthode Termux — lancer un bot WhatsApp depuis ton téléphone

Termux est un terminal Linux pour Android. Pas besoin d'ordinateur : en quelques commandes, **Node.js** et **Git** sont installés, et le bot MOB-X-ULTRA tourne dans ta poche.

![Installation complète dans Termux](../assets/docs/termux-install.svg)

## Prérequis

- Un téléphone Android (8.0 ou plus récent).
- **Termux installé depuis F-Droid** : <https://f-droid.org/packages/com.termux/> — la version du Play Store n'est plus mise à jour.
- Le fichier du bot : bouton **BUY FILE** sur <https://mob-x-ultra.vercel.app/> ou auprès du support (Telegram / WhatsApp).
- Un numéro WhatsApp à relier.

## Étape 1 — Mettre à jour Termux

```bash
pkg update -y && pkg upgrade -y
```

Si une question apparaît pendant la mise à jour, valide avec `Entrée` (choix par défaut).

## Étape 2 — Installer Node.js et Git

```bash
pkg install nodejs git -y
node -v
```

`node -v` doit afficher une version (exemple : `v22.x`).

## Étape 3 — Récupérer le bot

```bash
termux-setup-storage
unzip ~/storage/downloads/mob-x-ultra.zip -d bot
```

- `termux-setup-storage` demande l'autorisation d'accéder aux fichiers : accepte.
- Le fichier `mob-x-ultra.zip` est à placer dans le dossier **Téléchargements** du téléphone.
- Si `unzip` manque : `pkg install unzip -y`.

## Étape 4 — Installer les dépendances

```bash
cd bot
npm install
```

Les paquets arrivent dans `node_modules/` (148 paquets environ, quelques minutes selon la connexion).

## Étape 5 — Lancer le bot

```bash
node index.js
```

Le terminal affiche « Mob-X-Ultra en ligne » et le code de jumelage.

## Étape 6 — Jumeler WhatsApp

Depuis le site <https://mob-x-ultra.vercel.app/> : **Jumeler l'appareil** → numéro avec l'indicatif pays, sans « + » → **Recevoir le code** → dans WhatsApp : **Appareils liés › Lier un appareil › Lier avec un numéro de téléphone** → saisis le code.

Ensuite, tape `.menu` dans une discussion WhatsApp : le bot répond.

![Termux et WhatsApp côte à côte](../assets/docs/termux-live.svg)

## Garder le bot en vie

- Dans la notification Termux : **Acquire wakelock** (empêche Android de mettre Termux en veille).
- Paramètres Android → Applications → Termux → Batterie : désactive l'optimisation (autorise l'activité en arrière-plan).
- Évite de supprimer Termux de la liste des applications récentes.

## Relancer après un redémarrage

```bash
cd ~/bot
node index.js
```

La session WhatsApp reste liée : rien n'est à refaire.

## Mettre à jour le bot

```bash
cd ~/bot
# remplace les fichiers par la nouvelle version, puis :
npm install
node index.js
```

## Dépannage

| Problème | Solution |
| --- | --- |
| `node: command not found` | Relance `pkg install nodejs -y` puis rouvre Termux. |
| `unzip: command not found` | `pkg install unzip -y`. |
| `Cannot find module` | Tu n'es pas dans le bon dossier : `cd ~/bot` puis `npm install`. |
| Le bot s'arrête tout seul | Active le wakelock et désactive l'optimisation de batterie. |
| Le bot ne répond pas dans WhatsApp | Vérifie le jumelage (guide [`mob-x-ultra.md`](mob-x-ultra.md)) et que Termux affiche « en ligne ». |

## Sécurité

> Ne partage **jamais** le dossier `bot/` ni les fichiers de session : quiconque les obtient peut contrôler ton WhatsApp. En cas de doute, délie l'appareil depuis **WhatsApp › Appareils liés** et recommence le jumelage.
