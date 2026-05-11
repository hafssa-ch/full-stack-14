# Projet de Fin de Cours 
Cours : Développement web full-stack avec JavaScript


## 📋 Task Manager Collaboratif – Full-Stack JavaScript


Application web de gestion de tâches collaborative en temps réel développée avec la stack JavaScript complète (**MERN + Socket.IO**).

Cette plateforme permet à plusieurs utilisateurs de créer, organiser et suivre des tâches avec synchronisation en temps réel,
authentification sécurisée et fonctionnement hors ligne.

---

## ✨ Description du projet

Ce projet a été réalisé dans le cadre du cours **Développement web full-stack avec JavaScript**.

L’objectif est de concevoir une application moderne de gestion de tâches collaborative permettant :

- La création et la gestion complète des tâches
- La collaboration multi-utilisateurs
- La synchronisation en temps réel
- Le fonctionnement hors connexion
- La gestion sécurisée des utilisateurs
- Le suivi des modifications effectuées sur chaque tâche

L’application repose sur une architecture full-stack séparée :

- **Frontend React**
- **Backend Node.js / Express**
- **Base de données MongoDB**
- **Communication temps réel avec Socket.IO**

---

## 🛠️ Technologies utilisées

### 🔹 Backend

- **Node.js**
- **Express.js**
- **MongoDB**
- **Mongoose**
- **Socket.IO**
- **JWT (JSON Web Token)**
- **bcryptjs**
- **dotenv**
- **cors**

---

### 🔹 Frontend

- **React.js**
- **React Hooks**
- **Context API**
- **Axios**
- **Socket.IO Client**
- **localStorage**
- **CSS Responsive**

---

## 📦 Fonctionnalités principales

### 🔐 Authentification sécurisée

- Inscription utilisateur
- Connexion utilisateur
- Gestion des tokens JWT
- Protection des routes privées
- Hachage sécurisé des mots de passe avec bcryptjs

---

### 📝 Gestion des tâches

- Ajouter une tâche
- Modifier une tâche
- Supprimer une tâche
- Marquer une tâche comme terminée
- Réouvrir une tâche

---

### 👥 Collaboration

- Attribution des tâches à des collaborateurs
- Synchronisation en temps réel avec Socket.IO
- Mise à jour instantanée de l’interface

---

### 🗂️ Catégories

Chaque tâche peut être classée dans une catégorie :

- Travail
- Personnel
- Urgent
- Général
- Idées

---

### 📅 Gestion des échéances

- Définition d’une date limite
- Affichage des tâches en retard
- Tri des tâches par échéance

---

### 📡 Mode hors ligne

L’application continue de fonctionner sans connexion Internet :

- Sauvegarde locale via `localStorage`
- Synchronisation automatique au retour de la connexion

---

### 📜 Historique des modifications

Chaque tâche conserve un historique :

- Création
- Modification
- Achèvement
- Réouverture
- Suppression

---

### 📱 Responsive Design

Interface compatible :

- Mobile
- Tablette
- Desktop

---

## 🏗️ Architecture du projet

```
task-manager/
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── authController.js
│   │   │   └── taskController.js
│   │   ├── models/
│   │   │   ├── User.js
│   │   │   └── Task.js
│   │   ├── routes/
│   │   │   ├── authRoutes.js
│   │   │   └── taskRoutes.js
│   │   ├── middleware/
│   │   │   └── auth.js
│   │   ├── socket/
│   │   │   └── socket.js
│   │   └── index.js
│   ├── .env
│   └── package.json
│
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── Login.js
    │   │   ├── Register.js
    │   │   ├── TaskForm.js
    │   │   ├── TaskItem.js
    │   │   ├── TaskList.js
    │   │   └── TaskFilter.js
    │   ├── context/
    │   │   └── AuthContext.js
    │   ├── hooks/
    │   │   └── useTasks.js
    │   ├── services/
    │   │   └── api.js
    │   ├── App.js
    │   └── index.js
    └── package.json
```

---

## ⚙️ Installation et lancement

### 📌 Prérequis

Avant de commencer, assurez-vous d’avoir installé :

- Node.js (v14 ou supérieur)
- MongoDB
- Git

---

### 🔽 1. Cloner le projet

```bash
git clone https://github.com/hafssa-ch/full-stack-14.git
```

```bash
cd task-manager
```

---

### 🔧 2. Installation du Backend

```bash
cd backend
```

```bash
npm install
```

Créer le fichier `.env` :

```env
PORT=4000
MONGODB_URI=mongodb://localhost:27017/task-manager
JWT_SECRET=une_cle_tres_secrete
```

Lancer le serveur :

```bash
npm run dev
```

Le backend démarre sur :

```text
http://localhost:4000
```

---

### 💻 3. Installation du Frontend

Ouvrir un nouveau terminal :

```bash
cd frontend
```

```bash
npm install
```

Lancer React :

```bash
npm start
```

Le frontend démarre sur :

```text
http://localhost:3000
```

---

## 🔌 API REST principale

### 🔐 Authentification

| Méthode | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Inscription |
| POST | `/api/auth/login` | Connexion |

---

### 📋 Tâches

| Méthode | Endpoint | Description |
|---|---|---|
| GET | `/api/tasks` | Récupérer toutes les tâches |
| POST | `/api/tasks` | Ajouter une tâche |
| PUT | `/api/tasks/:id` | Modifier une tâche |
| DELETE | `/api/tasks/:id` | Supprimer une tâche |

---



## 🎯 Compétences mises en pratique

Ce projet permet de pratiquer :

- Développement full-stack JavaScript
- Architecture client/serveur
- Création d’API REST
- Gestion d’état React
- Authentification JWT
- Temps réel avec Socket.IO
- Base de données MongoDB
- Synchronisation offline
- Responsive Design

---
## Resultat


https://github.com/user-attachments/assets/b72ce8f8-3ba4-4104-885a-fb736fd554f4



---

### 👨‍💻 Auteur

Projet réalisé par :

Hafssa chkouked

Encadré par :

Pr.Lachgar

Dans le cadre du cours :

**Développement web full-stack avec JavaScript**

