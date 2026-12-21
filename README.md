# Minerva

Minerva is a career exploration and planning web application. It helps users explore career paths through guided assessments, connect existing skills to roles, and plan next steps using resume insights, career matches, roadmaps, and interview practice.

> **Repository scope:** This repository contains the React frontend. The backend API it calls is not included here; assessment, profile, resume, chat, roadmap, and interview features require a compatible API service.

## Features

- Create an account, sign in, and manage a career profile.
- Explore career directions through guided activities and practical assessments.
- Choose a career domain and review assessment results.
- Upload a resume to view skills, career matches, and skill gaps.
- Generate and review a career roadmap.
- Chat with a career assistant using profile context.
- Practice a role-focused mock interview and review the returned results.

## Technology

- React 19 and React Router
- Vite
- Tailwind CSS
- Axios for API requests
- GSAP and SplitType for page animations
- jsPDF for roadmap PDF export
- Lucide React icons

Three.js and React Three Fiber are also declared in the frontend dependencies.

## Project structure

```text
Minerva/
└── frontend/
    ├── public/                 # Static images and icons
    ├── src/
    │   ├── api/                # API client and response helpers
    │   ├── auth/               # Authentication and assessment state
    │   ├── components/
    │   │   ├── assessment/     # Reusable assessment UI
    │   │   ├── common/         # Shared interface components
    │   │   ├── landing/        # Landing-page sections
    │   │   └── layout/         # Navigation and page layout
    │   ├── data/               # Journey and activity content
    │   ├── hooks/              # Shared React hooks
    │   ├── pages/              # Route-level screens
    │   ├── routes/             # Application route definitions
    │   └── utils/              # Profile and skill helpers
    ├── package.json            # Dependencies and npm scripts
    ├── vite.config.js          # Vite and development API proxy
    └── vercel.json             # Vercel build and routing configuration
```

## Run locally

Install Node.js and npm, then run the frontend from its directory:

```bash
cd frontend
npm install
npm run dev
```

Open the local address printed by Vite. The development server proxies API requests through `/backend-api`. The frontend also supports setting `VITE_API_BASE_URL` to use a different API base URL. A compatible backend service is required for API-backed features.

To create and preview a production build:

```bash
npm run build
npm run preview
```

## Deployment

The frontend includes Vercel configuration in `frontend/vercel.json`, with an npm install command, Vite production build, and `dist` output directory. A compatible backend API must also be available for the application’s API-backed features.

## Screenshots

The repository includes interface artwork and icons, but no screenshots of the running application.
