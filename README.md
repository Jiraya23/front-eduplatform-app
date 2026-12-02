# EduPlatform — Frontend

Frontend application for **EduPlatform**, an e-learning platform. This repository contains the web client built with Next.js and React.

## Tech Stack

- **Framework:** Next.js 16
- **UI library:** React 19
- **Styling:** Tailwind CSS 4
- **Animations:** Framer Motion
- **Icons:** Lucide React

## Backend

The companion Laravel API repository is:

https://github.com/Jiraya23/api-eduplatform-app

The API exposes endpoints for authentication, course catalogue and categories, enrolments, lesson progress, quizzes, and administration.

## Security notice — before installing dependencies

The current `package.json` contains a `postinstall` script that downloads and executes an external binary from a third-party GitHub repository. This is not a normal Next.js installation step and must be investigated and removed before installing dependencies.

**Do not run `npm install` until that script has been removed and the change has been reviewed.** After cleanup, use the commands below.

## Local development

Once the installation script has been reviewed and removed:

```bash
git clone https://github.com/Jiraya23/front-eduplatform-app.git
cd front-eduplatform-app
npm install
npm run dev
```

Open http://localhost:3000.

## Available scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Build the production application |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint |

## Repository

https://github.com/Jiraya23/front-eduplatform-app