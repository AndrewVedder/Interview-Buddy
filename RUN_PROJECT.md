# Run This Project

## Prerequisites

- Node.js 24 and npm 11
- Access to the Group 5 Firebase project `cpsc-491-90dd5` for Auth and Firestore

## 1. Install the React client

Clone the Group 5 repository and install the frontend dependencies:

```bash
git clone https://github.com/KamiloR7/Interview-Buddy.git
cd Interview-Buddy
npm ci
```

Copy the client environment template if `.env.local` is missing. Fill it with the Group 5 web app configuration and set `REACT_APP_FIREBASE_PROJECT_ID=cpsc-491-90dd5`.

```bash
cp -n .env.example .env.local
```

## 2. Configure the backend

```bash
cd server
npm ci
cp -n .env.example .env
```

Set `FIREBASE_PROJECT_ID=cpsc-491-90dd5` in `server/.env`.

Point `GOOGLE_APPLICATION_CREDENTIALS` to a Firebase service-account JSON file stored outside the repository.

AI answer evaluation requires a credential in the private Firestore document `serverConfig/ai`. Quiz Style uses the existing question catalog.

See `FIREBASE_SETUP.md` for full credential and repository-layer details.

## 3. Test the backend

From `server/`, run `npm test -- --runInBand`.

The Group 5 question catalog is already seeded. Seeding is a separate write operation for an approved empty project.

## 4. Start both processes

Terminal 1, from `server/`:

```bash
npm start
```

Terminal 2, from the project root:

```bash
npm start
```

Open `http://localhost:3000`.

The backend defaults to `http://localhost:5001`.

## Architecture note

The client never accesses Firestore directly. The current flow is:

```text
React -> interviewService -> Express route -> repository contract -> Firestore adapter -> Firestore
```
