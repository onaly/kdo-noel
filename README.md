# Pour toi

Page statique (HTML/CSS/JS, sans framework ni serveur) : on saisit un mot de
passe, l’enveloppe s’ouvre, puis on lit un livre (affiché page par page dans
la page, sans téléchargement) ou on est redirigé vers un lien secret.

Le lien n’est stocké que **chiffré** dans `index.html` (constante `PAYLOAD`) :
AES-GCM 256, clé dérivée du mot de passe par PBKDF2-SHA-256 (600 000
itérations, sel aléatoire de 16 octets). Ni le lien ni le mot de passe ne
figurent en clair dans le dépôt.

## 1. (Re)chiffrer le livre ou le lien

Prérequis : Node.js 18 ou plus récent.

```bash
node encrypt.js
```

Le script demande d’abord le mode :

- **2 — livre (HTML)** : donne le chemin du fichier HTML du livre (version
  responsive du PDF, avec ses polices et sa photo intégrées). Il est chiffré
  dans `livre.bin` (même clé, IV aléatoire propre) et `PAYLOAD` ne contient
  plus que sa description (nom du fichier, taille, empreinte SHA-256). Le
  livre en clair (HTML ou PDF) ne doit **jamais** être commité ; seul
  `livre.bin` (illisible sans le mot de passe) l’est. Le navigateur le
  déchiffre pendant l’animation de l’enveloppe, vérifie l’empreinte, puis
  l’affiche directement dans la page.
- **1 — lien** : l’URL doit commencer par `https://`.

Puis le mot de passe deux fois (saisie masquée). Il remplace la constante `PAYLOAD` dans
`index.html`. À refaire à chaque changement de lien ou de mot de passe : un
nouveau sel et un nouvel IV sont générés à chaque fois.

- Choisis un mot de passe long (16 caractères ou plus, une phrase c’est
  parfait) : le blob chiffré est public et peut être attaqué hors ligne.
- Ne passe jamais l’URL ou le mot de passe en argument, ne les écris dans
  aucun fichier du dépôt.
- `encrypt.js` est ignoré par git (`.gitignore`) : garde-en une copie de
  ton côté.

## 2. Tester en local

Web Crypto exige un contexte sécurisé : `http://localhost` convient, mais pas
l’ouverture directe du fichier dans certains navigateurs.

```bash
python3 -m http.server 8000
# puis ouvrir http://localhost:8000
```

Vérifie qu’un mauvais mot de passe fait trembler l’enveloppe avec un message
d’erreur, et que le bon mot de passe ouvre l’enveloppe puis redirige.
Avant de committer : `git diff index.html` ne doit montrer que le bloc
`PAYLOAD` (base64), et `git status` ne doit pas lister `encrypt.js`.

## 3. Déployer sur GitHub Pages

1. Committe et pousse `index.html`, `README.md` et `.gitignore` sur la branche
   `main`.
2. Sur GitHub : **Settings > Pages**.
3. **Source : Deploy from a branch**, branche **main**, dossier **/ (root)**,
   puis **Save**.
4. Après une minute environ, la page est disponible à
   `https://<utilisateur>.github.io/<dépôt>/`.

La page contient `noindex, nofollow` et ne fait aucune requête externe.
À noter : l’ancien `PAYLOAD` reste dans l’historique git après un
rechiffrement ; il n’est pas lisible sans l’ancien mot de passe, d’où
l’importance d’un mot de passe solide dès le départ.
