# PromptToInvoice — Local Development Setup

This repository contains a Next.js frontend and an Express/MongoDB backend.

## Requirements

- Node.js 20.9 or newer (Node.js 22 LTS recommended)
- npm (included with Node.js)
- MongoDB running locally, or a MongoDB Atlas connection string
- A Google Gemini API key for AI invoice generation

## 1. Open the project

Extract the ZIP file, then open the **PromptToInvoice-Local-Ready** folder in VS Code. Open the VS Code terminal at the project root (the folder containing the root `package.json`).

## 2. Configure the backend

1. Copy `backend/.env.example` and name the copy `.env` inside the `backend` folder.
2. Open `backend/.env` and set the values:

```env
JWT_SECRET=replace_with_a_long_random_secret
MONGODB_URI=mongodb://127.0.0.1:27017/PromptToInvoice
GEMINI_API_KEY=your_new_gemini_api_key
```

You can use a MongoDB Atlas URI instead of the local MongoDB URI. Make sure your Atlas network access and database user are configured.

`JWT_SECRET` must be a new private random value. Do not share or commit the `.env` file. The Gemini key is needed for AI invoice generation.

## 3. Install dependencies

Run this once from the project root:

```bash
npm run install:all
```

## 4. Start the app

Run from the project root:

```bash
npm run dev
```

The app uses these local addresses:

- Frontend: http://localhost:5173
- Backend API: http://localhost:4000
- Backend health check: http://localhost:4000/ (should respond with `API WORKING`)

Keep the terminal open while testing. Stop the processes with `Ctrl + C`.

## Run frontend and backend separately (optional)

Open two terminals in VS Code.

Terminal 1 — backend:

```bash
cd backend
npm install
npm start
```

Terminal 2 — frontend:

```bash
cd frontend
npm install
npm run dev
```

## Troubleshooting

- **MongoDB connection failed:** Check that MongoDB is running, or verify `MONGODB_URI` and your Atlas network/database-user settings.
- **AI generation fails:** Verify `GEMINI_API_KEY` in `backend/.env` and restart the backend.
- **Authentication/token errors:** Verify `JWT_SECRET` is set in `backend/.env` and restart the backend.
- **Port already in use:** Close the process already using port `5173` or `4000`, then restart.
- **Dependency install errors:** Confirm Node.js is version 20.9+ (`node -v`) and npm is available (`npm -v`).

## Important security note

This prepared copy excludes the original backend `.env` file and frontend `.npmrc` authentication file. Use fresh credentials; do not restore or share the credentials from the original archive. Keep `.env` files and access tokens private.


## Windows setup troubleshooting

- Run `npm run install:all` from this root folder after extracting the ZIP.
- The frontend no longer depends on the unavailable `materialui-cards` package. The Tailwind config uses its built-in utilities and project theme settings.
- Copy `backend/.env.example` to `backend/.env`. The example uses a local MongoDB URI. Install/start MongoDB locally, or replace `MONGODB_URI` with your MongoDB Atlas connection string.
- Replace `GEMINI_API_KEY` with a valid Gemini API key before testing AI invoice generation.
- Do not run `npm audit fix --force` as a first step; it may introduce breaking dependency upgrades.
# PromptToInvoice
