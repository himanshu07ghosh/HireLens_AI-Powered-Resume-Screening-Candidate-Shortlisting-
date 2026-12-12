# HireLens — AI-Powered Resume Screening and Candidate Shortlisting System

5th-semester minor project (MERN + Gemini API). Guide: Mr. Abhishek Sharma.

## Folder structure

```
hirelens/
├── frontend/
│   └── index.html        ← UI prototype (blue-white theme, login/upload/dashboard)
├── backend/
│   ├── server.js          ← Express entry point
│   ├── config/db.js       ← MongoDB connection
│   ├── models/            ← Recruiter, Candidate schemas
│   ├── middleware/        ← JWT auth, Multer file upload
│   ├── controllers/       ← auth + candidate screening logic
│   ├── routes/            ← /api/auth, /api/candidates
│   ├── utils/geminiService.js  ← Gemini API call (resume scoring)
│   ├── package.json
│   └── .env.example
└── README.md
```

## 1. Run it locally

**Backend**
```
cd backend
npm install
cp .env.example .env     # fill in your real values (see below)
npm run dev               # starts on http://localhost:5000
```

**Frontend**
Just open `frontend/index.html` in a browser (it's a static prototype —
not yet wired to the backend API calls). To wire it up, replace the mock
data in `index.html`'s `<script>` with real `fetch()` calls to your
backend routes below.

## 2. Fill in `.env`

| Variable | Where to get it |
|---|---|
| `MONGO_URI` | MongoDB Atlas → Database → Connect → Drivers (free M0 cluster) |
| `JWT_SECRET` | Any random long string (e.g. generate with `openssl rand -hex 32`) |
| `GEMINI_API_KEY` | https://aistudio.google.com/apikey (free tier) |
| `CLIENT_URL` | Your deployed frontend URL (for CORS) |

## 3. API routes

| Method | Route | Body | Auth |
|---|---|---|---|
| POST | `/api/auth/signup` | `{ name, email, password }` | No |
| POST | `/api/auth/login` | `{ email, password }` | No |
| POST | `/api/candidates/screen` | multipart: `resume` (PDF file), `jobDescription`, `candidateName` | Yes (Bearer token) |
| GET | `/api/candidates` | — | Yes |
| PATCH | `/api/candidates/:id/shortlist` | — | Yes |

Send the JWT from login/signup as `Authorization: Bearer <token>` on the
protected routes.

## 4. Deploy (free tier, ~20 min)

**Database — MongoDB Atlas**
1. Create a free account → Build a free M0 cluster.
2. Database Access → add a user + password.
3. Network Access → allow access from anywhere (0.0.0.0/0) for simplicity.
4. Copy the connection string into `MONGO_URI`.

**Backend — Render**
1. Push this repo to GitHub.
2. render.com → New → Web Service → connect your repo, root directory `backend`.
3. Build command: `npm install` · Start command: `npm start`.
4. Add the same environment variables from `.env` in Render's dashboard.
5. Deploy — note the live URL (e.g. `https://hirelens-api.onrender.com`).

**Frontend — Vercel**
1. vercel.com → New Project → import the same repo, root directory `frontend`.
2. Since it's a static HTML file, no build step is needed — deploy as-is.
3. Update any `fetch()` calls in `index.html` to point at your Render backend URL.
4. Deploy — note the live URL (e.g. `https://hirelens.vercel.app`).

**Final step:** set `CLIENT_URL` in Render to your Vercel URL, and redeploy
the backend so CORS allows requests from it.

## 5. Get a Gemini API key
1. Go to https://aistudio.google.com/apikey
2. Sign in with Google → Create API key (free tier).
3. Paste it into `GEMINI_API_KEY` in `.env` / Render's environment variables.

---
Made by Himanshu Ghosh — All rights reserved.
