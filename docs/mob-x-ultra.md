# MOB-X-ULTRA — guide de jumelage

**Site :** <https://mob-x-ultra.vercel.app/>
**Type :** bot WhatsApp gratuit (assistant) — jumelage par code à 8 caractères, sur le web après connexion, ou via Telegram.
**Chiffres :** 204 commandes prêtes à l'emploi, 9 catégories (média, IA, groupes, outils…), bot en ligne 24/7.

![Aperçu de la page de jumelage MOB-X-ULTRA](../assets/projects/mob-x-ultra.svg)

## 1. Créer ton compte

1. Ouvre <https://mob-x-ultra.vercel.app/> et appuie sur **Créer un compte**.
2. Choisis un nom de compte, une adresse e-mail et un mot de passe (**6 caractères minimum**).
3. Un e-mail de bienvenue avec un lien de vérification est envoyé. Le mot de passe est enregistré **haché**, jamais en clair.
4. Si tu n'as pas reçu l'e-mail : bouton **Renvoyer l'e-mail**.

## 2. Se connecter

- Entre ton **nom de compte** (ou ton adresse e-mail) et ton mot de passe, puis **Entrer**.
- **Mot de passe oublié ?** → saisis l'e-mail du compte, tu reçois un lien valable **1 heure** pour choisir un nouveau mot de passe (tes autres appareils seront déconnectés).

## 3. Jumeler WhatsApp (code à 8 caractères)

1. Dans la section **Jumeler l'appareil**, saisis ton numéro WhatsApp avec l'indicatif pays, **sans « + »**.
   Exemple pour le Congo : `242 06 123 4567`.
2. Appuie sur **Recevoir le code** et garde la page ouverte : le code s'affiche dès qu'il est prêt (format `XXXX-XXXX`, 8 caractères).
3. Sur le téléphone à relier :
   **WhatsApp › Appareils liés › Lier un appareil › Lier avec un numéro de téléphone**, puis saisis le code.
4. Quand la page indique **Mob-X-Ultra est en ligne**, c'est lié.
5. Tape `.menu` dans une discussion WhatsApp : le bot répond et affiche ses catégories.

![Schéma du jumelage en 3 étapes](../assets/docs/mobx-pairing.svg)

> Le jumelage est aussi possible via **Telegram** : <https://t.me/Natsu_or_Dentsu>.

## 4. Commandes utiles pour commencer

| Commande | Effet |
| --- | --- |
| `.menu` | Affiche le menu complet et les catégories |
| `.alive` | Vérifie que le bot est en ligne |
| `.runtime` | Durée depuis le démarrage du bot |

> Les 204 commandes sont listées dans `.menu` ; les catégories couvrent les médias, l'IA, les groupes et les outils.

## 5. Lancer le bot depuis ton téléphone (Termux)

Voir le guide dédié : [`termux.md`](termux.md). En résumé :

```bash
pkg update -y && pkg upgrade -y
pkg install nodejs git -y
unzip ~/storage/downloads/mob-x-ultra.zip -d bot
cd bot && npm install
node index.js
```

## 6. Dépannage

| Problème | Solution |
| --- | --- |
| Le code ne s'affiche pas | Reste sur la page, attends quelques secondes, ou appuie sur **Demander un nouveau code**. |
| Code refusé dans WhatsApp | Vérifie qu'il n'est pas expiré et que tu utilises bien **Lier avec un numéro de téléphone** (pas « Scanner un QR code »). |
| Le bot ne répond pas | Tape `.menu` dans une discussion privée avec le numéro lié ; vérifie que la page indique **En ligne**. |
| Numéro refusé | Saisis l'indicatif pays sans « + » ni espaces superflus. |
| E-mail de vérification absent | Appuie sur **Renvoyer l'e-mail** et regarde dans les spams. |

## Liens

- **Jumelage web :** <https://mob-x-ultra.vercel.app/>
- **Support Telegram :** <https://t.me/Natsu_or_Dentsu>
- **Support WhatsApp :** <https://wa.me/242053323191> (+242 05 332 3191)
- **Chaîne WhatsApp :** <https://whatsapp.com/channel/0029VbC1s7fFnSz1YhZYc01h>
