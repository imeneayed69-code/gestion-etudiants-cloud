# Compte rendu — TP4 : Application Node.js + MongoDB Atlas déployée sur Render

> 📸 = capture d'écran à insérer dans le rapport.
> ⚠️ Sur toutes les captures, **masquer** le mot de passe et la chaîne de connexion complète.

---

## 0. Correction de l'erreur `bad auth : Authentication failed` (code 8000)

Le serveur démarre, mais MongoDB Atlas refuse l'identifiant/mot de passe de `MONGODB_URI`.
Ce n'est **pas** un problème de code ni d'IP (une IP refusée donne une erreur de timeout, pas `bad auth`).

**Où :** site MongoDB Atlas (navigateur)

1. Menu gauche → **Security → Database & Network Access → Database Access**.
2. Vérifier le **nom exact** de l'utilisateur. Il est **sensible à la casse** :
   `TP4_user` ≠ `Tp4_user` ≠ `tp4_user`. Le `.env` utilise actuellement `TP4_user`.
3. Sur la ligne de l'utilisateur → **Edit → Edit Password** → saisir un nouveau mot de passe
   **uniquement lettres et chiffres** (ex. 16 caractères générés avec *Autogenerate*) → **Update User**.
   Attendre ~1 minute que le changement soit appliqué (bandeau « Deploying changes »).
4. Le rôle doit être **Read and write to any database** (ou Atlas admin).

**Où :** VS Code → fichier `.env`

```env
PORT=3000
MONGODB_URI=mongodb+srv://<NOM_EXACT>:<NOUVEAU_MOT_DE_PASSE>@tp4-cloud.vnqed4s.mongodb.net/gestion-etudiants
```

- Pas de `<` `>` autour du mot de passe, pas d'espace, pas de guillemets.
- Si le mot de passe contient `@ : / ? # %`, il faut l'encoder (ex. `@` → `%40`) — d'où le conseil lettres + chiffres.

**Où :** terminal VS Code (dans `gestion-etudiants-cloud`)

```powershell
npm start
```

Résultat attendu :

```
Serveur démarré sur le port 3000
Connexion MongoDB réussie
```

📸 **Capture 1** : terminal avec « Connexion MongoDB réussie ».

---

## Partie 1 — MongoDB Atlas

📸 **Capture 2** : page **Clusters** montrant le cluster `TP4-cloud` (offre M0 Free) — *demandée dans le travail à remettre*.
📸 **Capture 3** : **Database Access** (liste des utilisateurs, sans mot de passe).
📸 **Capture 4** : **Network Access / IP Access List** avec votre IP (commentaire « TP4 - Accès depuis ordinateur étudiant »).

> Pour Render (Partie 4) : ajouter aussi l'entrée **`0.0.0.0/0`** (*Allow access from anywhere*),
> car les IP de Render changent et ne sont pas connues à l'avance.

---

## Partie 2 — Développement de l'application

### 2.1 Préparation (déjà fait)

**Où :** terminal VS Code

```powershell
mkdir gestion-etudiants-cloud
cd gestion-etudiants-cloud
npm init -y
npm install express mongoose dotenv
```

Structure obtenue :

```
gestion-etudiants-cloud/
├── server.js
├── .env
├── .gitignore
└── package.json
```

### 2.2 `.env` et `.gitignore` (déjà fait)

`.gitignore` :

```
node_modules/
.env
```

### 2.3 et 2.4 `server.js`

Le fichier contient : connexion `mongoose.connect()`, le modèle `Etudiant`, la route `/`
et les 5 routes CRUD (`POST`, `GET`, `GET /:id`, `PUT /:id`, `DELETE /:id`) placées **avant** `app.listen`.

📸 **Capture 5** : `server.js` ouvert dans VS Code (partie routes CRUD).

---

## Partie 3 — Tests locaux

**Où :** terminal VS Code — laisser ce terminal ouvert pendant les tests.

```powershell
npm start
```

**Test 1** — navigateur : `http://localhost:7070` → `Application de gestion des étudiants`
📸 **Capture 6**

**Test 2** — navigateur : `http://localhost:7070/etudiants` → `[]`
📸 **Capture 7**

### Tests CRUD

Avec **Postman** (Body → raw → JSON), ou bien dans un **deuxième terminal PowerShell** avec les commandes ci-dessous.

| # | Opération | Méthode | URL | Code attendu |
|---|-----------|---------|-----|--------------|
| 1 | Ajouter | POST | `/etudiants` | **201 Created** |
| 2 | Lister | GET | `/etudiants` | **200 OK** |
| 3 | Consulter un | GET | `/etudiants/ID` | **200 OK** |
| 4 | Modifier | PUT | `/etudiants/ID` | **200 OK** |
| 5 | Supprimer | DELETE | `/etudiants/ID` | **200 OK** |

**1. POST — ajouter**

```powershell
$e = Invoke-RestMethod -Method Post -Uri http://localhost:7070/etudiants -ContentType "application/json" -Body '{"nom":"Ben Ali","prenom":"Ahmed","email":"ahmed@example.com","specialite":"Informatique"}'; $e; $id = $e._id
```

📸 **Capture 8** (noter le `_id` retourné)

**2. GET — lister**

```powershell
Invoke-RestMethod -Uri http://localhost:7070/etudiants
```

📸 **Capture 9**

**3. GET — un étudiant**

```powershell
Invoke-RestMethod -Uri "http://localhost:7070/etudiants/$id"
```

📸 **Capture 10**

**4. PUT — modifier**

```powershell
Invoke-RestMethod -Method Put -Uri "http://localhost:7070/etudiants/$id" -ContentType "application/json" -Body '{"specialite":"Cybersecurity"}'
```

📸 **Capture 11** (`specialite` = `Cybersecurity`)

**5. DELETE — supprimer**

```powershell
Invoke-RestMethod -Method Delete -Uri "http://localhost:7070/etudiants/$id"
```

→ `Etudiant supprimé avec succès`. Relancer la commande 2 : l'étudiant n'apparaît plus.
📸 **Capture 12**

> Pour voir le **code HTTP** dans PowerShell, utiliser `Invoke-WebRequest` à la place et lire `.StatusCode`, ex. :
> `(Invoke-WebRequest -Method Post -Uri http://localhost:7070/etudiants -ContentType "application/json" -Body '{"nom":"Test"}' -UseBasicParsing).StatusCode` → `201`.
> Dans Postman, le code s'affiche directement en haut à droite de la réponse.

**Vérification Atlas :** Clusters → **Browse Collections** → base `gestion-etudiants` → collection `etudiants`.
📸 **Capture 13** (faire la capture après l'ajout, avant la suppression).

---

## Partie 4 — Déploiement sur Render

### 4.1 GitHub

**Où :** github.com → **New repository** → nom `gestion-etudiants-cloud` → Public → **sans** README → Create.

**Où :** terminal VS Code (arrêter le serveur avec `Ctrl+C`)

```powershell
git init
```

```powershell
git add .
```

```powershell
git status
```

→ Vérifier que **`.env` et `node_modules` n'apparaissent PAS** dans la liste.

```powershell
git commit -m "TP4 application Node MongoDB"
```

```powershell
git branch -M main
```

```powershell
git remote add origin https://github.com/USERNAME/gestion-etudiants-cloud.git
```

```powershell
git push -u origin main
```

📸 **Capture 14** : page du dépôt GitHub (on voit `server.js`, `package.json`, `.gitignore` mais **pas** `.env`).

### 4.2 Service Web Render

**Où :** render.com → Dashboard → **New → Web Service** → connecter GitHub → choisir `gestion-etudiants-cloud`.

| Paramètre | Valeur |
|-----------|--------|
| Name | gestion-etudiants |
| Branch | main |
| Runtime | Node |
| Build Command | `npm install` |
| Start Command | `npm start` |
| Instance Type | Free |

📸 **Capture 15** : formulaire de configuration.

### 4.3 Variables d'environnement

Service → **Environment** → **Add Environment Variable** :

| Key | Value |
|-----|-------|
| MONGODB_URI | (même valeur que dans `.env`) |
| NODE_ENV | production |

Ne **pas** ajouter `PORT` : Render le fournit automatiquement.
**Save Changes** → le service redéploie. Dans **Logs**, attendre `Connexion MongoDB réussie` et `Your service is live`.

📸 **Capture 16** : page Environment (valeur masquée).
📸 **Capture 17** : Logs avec « Connexion MongoDB réussie ».

---

## Partie 5 — Tests de l'application déployée

**Où :** terminal PowerShell (remplacer l'URL par la vôtre)

```powershell
$url = "https://gestion-etudiants.onrender.com"
```

Accueil :

```powershell
Invoke-RestMethod -Uri "$url/"
```

Ajouter **deux** étudiants :

```powershell
$e1 = Invoke-RestMethod -Method Post -Uri "$url/etudiants" -ContentType "application/json" -Body '{"nom":"Ben Ali","prenom":"Ahmed","email":"ahmed@example.com","specialite":"Informatique"}'; $e1
```

```powershell
$e2 = Invoke-RestMethod -Method Post -Uri "$url/etudiants" -ContentType "application/json" -Body '{"nom":"Trabelsi","prenom":"Sara","email":"sara@example.com","specialite":"Réseaux"}'; $e2
```

Lister :

```powershell
Invoke-RestMethod -Uri "$url/etudiants"
```

Consulter un étudiant :

```powershell
Invoke-RestMethod -Uri "$url/etudiants/$($e1._id)"
```

Modifier :

```powershell
Invoke-RestMethod -Method Put -Uri "$url/etudiants/$($e1._id)" -ContentType "application/json" -Body '{"specialite":"Cybersecurity"}'
```

Supprimer :

```powershell
Invoke-RestMethod -Method Delete -Uri "$url/etudiants/$($e2._id)"
```

📸 **Captures 18 à 23** : une par opération (ou Postman avec l'URL Render).
📸 **Capture 24** : Atlas → Browse Collections montrant les données.
Puis Render → **Manual Deploy → Restart service** (ou attendre la mise en veille), relancer la liste :
📸 **Capture 25** : les données sont toujours là.

> Le plan Free met le service en veille après ~15 min d'inactivité : la première requête peut prendre 30–60 s.

---

## Réponses aux questions

**1. Rôle de MongoDB Atlas ?** Service cloud (DBaaS) qui héberge, gère, sauvegarde et sécurise des bases MongoDB sans avoir à installer ni administrer de serveur.

**2. Base locale vs base cloud ?** Une base locale tourne sur la machine du développeur : accessible seulement depuis cette machine, dépend de son allumage. Une base cloud est hébergée chez un fournisseur, accessible par Internet depuis n'importe où (dont un serveur Render), avec haute disponibilité, réplication et sauvegardes gérées.

**3. Intérêt d'une base distante pour une application Web ?** L'application déployée (Render) peut y accéder ; les données sont persistantes et indépendantes du serveur applicatif ; plusieurs instances peuvent partager les mêmes données ; maintenance et sauvegardes sont assurées par le fournisseur.

**4. Rôle de l'utilisateur de base de données ?** Identifier l'application auprès de MongoDB (authentification) et limiter ce qu'elle peut faire (autorisation : ici lecture/écriture).

**5. Pourquoi configurer l'accès réseau ?** Atlas bloque par défaut toutes les connexions ; la liste d'IP autorisées (IP Access List) indique quelles machines peuvent joindre le cluster. C'est une deuxième barrière de sécurité en plus du mot de passe.

**6. Pourquoi la chaîne de connexion doit rester confidentielle ?** Elle contient l'identifiant et le mot de passe : quiconque la possède peut lire, modifier ou supprimer les données.

**Question 2.2 — Pourquoi `.env` ne doit pas aller sur GitHub ?** Il contient des secrets (mot de passe MongoDB). Un dépôt public est lisible par tous, et des robots scannent GitHub en permanence pour récupérer ce type d'identifiants. Il est exclu via `.gitignore`.

**7. Rôle de `mongoose.connect()` ?** Établir (de façon asynchrone) la connexion entre l'application Node.js et le cluster MongoDB à partir de l'URI ; renvoie une promesse (`.then` en cas de succès, `.catch` en cas d'erreur).

**8. Rôle de `process.env.MONGODB_URI` ?** Lire la chaîne de connexion depuis une variable d'environnement (fichier `.env` en local via dotenv, Environment sur Render) au lieu de l'écrire dans le code.

**9. Rôle de `express.json()` ?** Middleware qui analyse le corps JSON des requêtes et le place dans `req.body`.

**10. Port 3000 local vs port Render ?** En local, on choisit le port 3000 (dans `.env`). Sur Render, la plateforme impose un port via la variable `PORT` et redirige le trafic HTTPS (443) vers ce port ; d'où `process.env.PORT || 3000` et l'écoute sur `0.0.0.0`.

**11. CRUD ?** Create, Read, Update, Delete : les quatre opérations de base sur des données.

**12. GET / POST / PUT / DELETE ?** GET lit une ressource (sans corps) ; POST crée une nouvelle ressource ; PUT modifie une ressource existante ; DELETE la supprime.

**13. Rôle de `:id` ?** Paramètre dynamique de route : la valeur placée dans l'URL est récupérée dans `req.params.id` pour cibler un étudiant précis.

**14. Pourquoi `async` / `await` ?** Les accès à MongoDB sont asynchrones (réseau). `await` attend le résultat sans bloquer le serveur et rend le code lisible ; combiné à `try/catch` il permet de gérer les erreurs.

**15. Code 201 ?** *Created* : la requête a réussi et une nouvelle ressource a été créée.

**16. 400 / 404 / 500 ?** 400 *Bad Request* : requête invalide (ex. identifiant mal formé). 404 *Not Found* : ressource inexistante. 500 *Internal Server Error* : erreur côté serveur (ex. base injoignable).

**17. Pourquoi configurer `MONGODB_URI` dans Render ?** Le `.env` n'est pas envoyé sur GitHub, donc Render ne l'a pas ; il faut fournir la variable au serveur via son interface pour que l'application puisse se connecter.

**18. Pourquoi ne pas envoyer `.env` sur GitHub ?** Pour ne pas exposer le mot de passe de la base (voir question 2.2).

**19. Rôle de GitHub ?** Héberger et versionner le code source ; chaque `git push` sur `main` déclenche automatiquement un nouveau déploiement sur Render.

**20. Rôle de Render ?** Plateforme d'hébergement (PaaS) qui récupère le code, exécute `npm install` puis `npm start`, et expose l'application sur Internet en HTTPS.

**21. Rôle de MongoDB Atlas ?** Stocker de façon persistante les données des étudiants dans le cloud.

**Partie 5 — Pourquoi les données restent après redémarrage ?** Elles ne sont pas stockées dans la mémoire ni sur le disque du serveur Render (éphémère), mais dans MongoDB Atlas, un service séparé et persistant. Au redémarrage, l'application se reconnecte simplement à la même base.

---

## Description de l'architecture déployée

```
Client (Postman / navigateur / PowerShell)
        │  HTTPS
        ▼
Render — Web Service Node.js (Express + Mongoose)   ◄── déploiement auto ── GitHub (code source)
        │  mongodb+srv (TLS, utilisateur + IP autorisée)
        ▼
MongoDB Atlas — cluster M0 « TP4-cloud », base gestion-etudiants, collection etudiants
```

Le client envoie des requêtes REST au service Render. Express route la requête, Mongoose la traduit en opération MongoDB sur Atlas, et la réponse JSON revient au client. Les secrets sont fournis par variables d'environnement, jamais par le code.

## Travail à remettre — à compléter

1. Dépôt GitHub : `https://github.com/USERNAME/gestion-etudiants-cloud`
2. URL Render : `https://_____.onrender.com`
3. Capture du cluster Atlas : capture 2
4. Captures CRUD : captures 8 à 12 (local) et 18 à 23 (Render)
5. Architecture : section ci-dessus
6. Réponses : section ci-dessus
