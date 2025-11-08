# 🏪 Gestion de Stock

**Gestion de Stock** est une application web complète permettant de gérer les produits, les catégories, les fournisseurs, les entrepôts et les commandes.
Le projet est construit avec un **backend Node.js / Express** et un **frontend React (Vite)**, avec **MySQL** comme base de données et **JWT** pour la gestion d’authentification.

---

## 🚀 1. Structure du projet

```
Gestion-de-Stock/
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   └── routes/
│   └── server.js
│
└── frontend/
    ├── public/
    ├── src/
    │   ├── components/
    │   ├── contexts/
    │   ├── layout/
    │   ├── pages/
    │   ├── services/
    │   └── style/
    └── vite.config.js
```

---

## ⚙️ 2. Technologies utilisées

### Backend

* Node.js + Express
* Sequelize (ORM)
* MySQL
* JWT (authentification)
* bcrypt (hachage des mots de passe)

### Frontend

* React + Vite
* Axios (requêtes API)
* Context API (gestion de l’état global)
* Tailwind CSS (ou CSS simple selon ton projet)

---

## 🗄️ 3. Configuration du backend

### 📁 Fichier `.env` à créer dans `backend/` :

```env
PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=gestionstock
JWT_SECRET=ton_secret_jwt
```

---

### 📦 Installation et lancement du backend

```bash
cd backend
npm install
npm run dev
```

> Le serveur démarre par défaut sur :
> 👉 [http://localhost:5000](http://localhost:5000)

---

## 💻 4. Configuration du frontend

### Installation et lancement

```bash
cd frontend
npm install
npm run dev
```

> L’application frontend s’exécute par défaut sur :
> 👉 [http://localhost:5173](http://localhost:5173)

---

## 🔗 5. Connexion backend ↔ frontend

Le fichier `frontend/src/services/api.js` contient l’URL de base de l’API :

```js
export const API_URL = "http://localhost:5000/api";
```

Assure-toi que l’URL correspond à celle de ton backend.

---

## 👤 6. Authentification

L’authentification est basée sur **JWT** :

* L’utilisateur se connecte via `/api/auth/login`
* Un token JWT est généré et stocké côté client (localStorage)
* Les routes protégées vérifient ce token via le middleware `auth.js`

---

## 🧩 7. Clonage et exécution du projet

### Étapes simples pour tout faire fonctionner :

```bash
# 1️⃣ Cloner le projet
git clone https://github.com/ToslinRazafy/Gestion-de-Stock.git
cd Gestion-de-Stock

# 2️⃣ Lancer le backend
cd backend
npm install
npm run dev

# 3️⃣ Lancer le frontend
cd ../frontend
npm install
npm run dev
```

---

## 🗃️ 8. Base de données MySQL

Le backend utilise **Sequelize** pour gérer automatiquement les tables selon les modèles.

### Exemple de configuration dans `db.js` :

```js
const { Sequelize } = require("sequelize");

const sequelize = new Sequelize(
  process.env.DB_NAME,
  process.env.DB_USER,
  process.env.DB_PASSWORD,
  {
    host: process.env.DB_HOST,
    dialect: "mysql",
    logging: false,
  }
);

module.exports = sequelize;
```

> À la première exécution, Sequelize crée les tables automatiquement si elles n’existent pas.

---

## 🧠 9. Fonctionnement global

* Le backend gère toutes les opérations CRUD pour les entités principales : **Produits**, **Catégories**, **Fournisseurs**, **Commandes**, **Magasins** (entrepôts), **Utilisateurs**, etc.
* Le frontend offre une interface fluide et intuitive pour interagir avec ces données : tableau de bord, formulaires modaux, etc.

---

## 🧾 10. Auteur

**Toslin Razafitsotra**
💻 Développeur Full Stack