# Lock-Nut — Guide de déploiement et d'installation (Android + Google Drive)

## Contenu du dossier
- `index.html` : Application PWA complète (chiffrement Web Crypto AES-256-GCM, verrouillage appareil unique, empreinte digitale WebAuthn, Notes Markdown, importateur Joplin, synchro Google Drive)
- `config.js` : Emplacement pour ton `GOOGLE_CLIENT_ID`
- `manifest.json` & `sw.js` : Configuration PWA installable et mode hors ligne
- `icon.svg`, `icon-192.png`, `icon-512.png` : Icône dorée « écrou qui barre »
- `vercel.json` : En-têtes de sécurité HTTP

---

## Étape 1 : Déployer en HTTPS (Vercel ou GitHub Pages)
Le HTTPS est **obligatoire** pour que Chrome Android autorise l'empreinte digitale (WebAuthn) et la connexion Google Drive.

1. Crée un dépôt privé (ou public) sur **GitHub** (ex. `lock-nut`) et téléverse tous les fichiers de ce dossier.
2. Connecte le dépôt à **Vercel** (aucune commande de build requise, c'est du statique pur).
3. Note l'URL HTTPS finale obtenue (ex. `https://lock-nut.vercel.app`).

---

## Étape 2 : Créer le Google Client ID (gratuit, 3 minutes)
1. Va sur [Google Cloud Console](https://console.cloud.google.com/) et crée un nouveau projet nommé **Lock-Nut**.
2. Dans **API et services > Bibliothèque**, cherche **Google Drive API** et clique sur **Activer**.
3. Dans **API et services > Écran de consentement OAuth** :
   - Choisis **Externe**, nomme l'application **Lock-Nut**, ajoute ton courriel.
   - Dans **Utilisateurs tests**, ajoute **uniquement ton propre courriel Gmail** (personne d'autre ne pourra s'y connecter).
4. Dans **API et services > Identifiants > Créer des identifiants > ID client OAuth** :
   - Type : **Application Web**
   - **Origines JavaScript autorisées** : colle ton URL Vercel exacte (ex. `https://lock-nut.vercel.app`, sans barre oblique `/` à la fin).
5. Copie l'**ID client** généré (`xxxx.apps.googleusercontent.com`).
6. Colle-le dans `config.js` (et redéploie) **OU** directement dans l'onglet **Sécurité** de Lock-Nut.

---

## Étape 3 : Installer sur ton téléphone Android
1. Ouvre ton URL `https://lock-nut.vercel.app` dans **Chrome sur Android**.
2. Ouvre le menu `⋮` en haut à droite > **Ajouter à l'écran d'accueil** > **Installer**.
3. Ouvre **Lock-Nut** depuis ton écran d'accueil :
   - Crée ton mot de passe maître (10+ caractères).
   - **Imprime immédiatement ta clé de secours papier (`LNUT-...`)** et range-la en lieu sûr.
   - Dans l'onglet **Sécurité**, clique sur **Activer** à côté de **Empreinte digitale (WebAuthn)**.
   - Clique sur **Synchroniser maintenant** pour créer `lock-nut-vault.enc.json` dans ton Google Drive.

---

## Étape 4 : Migrer depuis Joplin
1. Dans Joplin (sur PC), clique sur **Fichier > Exporter tout > MD - Markdown**.
2. Transfère le dossier de fichiers `.md` sur ton téléphone (ou importe-les en local).
3. Dans Lock-Nut > **Sécurité > Importateur Joplin (.md) local**, choisis **Notes sécurisées** ou **Mots de passe**, sélectionne tes fichiers `.md` et ils seront chiffrés et synchronisés sur Google Drive.
