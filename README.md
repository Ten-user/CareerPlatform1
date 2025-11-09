# Career Guidance & Employment Integration Platform (Starter)

This repository is a **complete starter project** for your assignment: frontend (React) + backend (Node/Express) using **Firebase (Firestore & Auth)**.

## What you get
- `frontend/` — React app (pages: Home, Login, Register, Dashboard). Uses Firebase client SDK for Auth and Firestore reads/writes.
- `backend/` — Express server using Firebase Admin SDK (server-side endpoints for jobs, institutions, students).
- `README.md` with setup steps and placeholders.
- `.env.example` files showing required env variables.

> **Note:** Node modules are excluded from this archive. You need to run `npm install` before running.

## Quick start (recommended)
1. Unzip the package.
2. Create a Firebase project in the Firebase Console.
3. Enable **Authentication (Email/Password)** and **Firestore**.
4. In `frontend/src/firebaseConfig.js` replace the `firebaseConfig` object with your Firebase Web config.
5. In `backend/serviceAccount.json` place your Firebase **Service Account** JSON (downloaded from Firebase Console -> Project Settings -> Service accounts -> Generate new private key).
6. At repository root run:
```bash
# install root helper deps (optional) or run per-folder
npm install
# start backend and frontend concurrently
npm start
```
Alternatively run per folder:
```bash
cd backend
npm install
npm start
# in another terminal
cd frontend
npm install
npm start
```

## Notes
- `backend/.env.example` shows environment variables expected.
- The starter implements best-practice structure and example endpoints for Jobs, Institutions, and basic admin checks.
- Replace placeholders (API keys, service account) with your Firebase project values.
"# CareerPlatform" 
"# CareerPlatform1" 
