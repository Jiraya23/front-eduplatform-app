# EduPlatform — Frontend

Frontend web d’**EduPlatform**, une plateforme d’apprentissage en ligne conçue pour rendre les formations et l’accompagnement accessibles aux étudiants.

## Aperçus de l’interface

Les captures ci-dessous sont stockées dans le dossier `screeshot/` du dépôt.

<p align="center">
  <img src="screeshot/screen.png" alt="EduPlatform — aperçu de l’interface 1" width="900" />
</p>

<p align="center">
  <img src="screeshot/screen1.png" alt="EduPlatform — aperçu de l’interface 2" width="900" />
</p>

<p align="center">
  <img src="screeshot/screen2.png" alt="EduPlatform — aperçu de l’interface 3" width="900" />
</p>

<p align="center">
  <img src="screeshot/screen3.png" alt="EduPlatform — aperçu de l’interface 4" width="900" />
</p>

## Stack technique

- **Framework :** Next.js 16
- **UI :** React 19
- **Styling :** Tailwind CSS 4
- **Animations :** Framer Motion
- **Icônes :** Lucide React

## Architecture du projet

Ce dépôt contient le client web. Il communique avec l’API Laravel du projet, maintenue dans un dépôt séparé :

- **Backend API :** [api-eduplatform-app](https://github.com/Jiraya23/api-eduplatform-app)

L’API fournit notamment les endpoints liés à l’authentification, au catalogue des cours et catégories, aux inscriptions, au suivi de progression, aux quiz et à l’administration.

## Installation et lancement

Prérequis : Node.js et npm.

```bash
git clone https://github.com/Jiraya23/front-eduplatform-app.git
cd front-eduplatform-app
npm install
npm run dev
```

L’application est ensuite accessible à l’adresse [http://localhost:3000](http://localhost:3000).

## Scripts disponibles

| Commande | Description |
|---|---|
| `npm run dev` | Lance le serveur de développement |
| `npm run build` | Génère le build de production |
| `npm run start` | Démarre l’application en mode production |
| `npm run lint` | Exécute ESLint |

## Dépôt

[github.com/Jiraya23/front-eduplatform-app](https://github.com/Jiraya23/front-eduplatform-app)
