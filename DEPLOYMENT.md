# VYAVASTHA — Deployment Guide

This project is **deployment-ready**. The required config files already exist:

| Component   | Platform        | Config file              |
|-------------|-----------------|--------------------------|
| Frontend    | Vercel          | `frontend/vercel.json`   |
| Backend     | Render          | `render.yaml`            |
| Database    | MongoDB Atlas   | (connection string only) |
| AI Service  | Render (Docker) | `analyze_service/Dockerfile` (optional) |
| Full stack  | Any VPS         | `docker-compose.yml` (alternative) |

Recommended (free) architecture: **Vercel (frontend) + Render (backend) + MongoDB Atlas (database)**.

---

## Step 0 — Push the code to GitHub (required)

> ⚠️ The `vyavastha` folder currently lives inside a git repo rooted at `C:\Users\HP` — it is **not** its own repository. Render/Vercel deploy from a GitHub repo, so create one first:

```bash
cd Documents\vyavastha\vyavastha
git init
git add .
git commit -m "VYAVASTHA - production ready"
```

Then create a new **private** repo on https://github.com/new (e.g. `vyavastha`) and push:

```bash
git remote add origin https://github.com/<your-username>/vyavastha.git
git branch -M main
git push -u origin main
```

> Make sure `backend/.env` and `frontend/.env` are **not** committed — they are already in `.gitignore`. Verify with `git status` before pushing.

---

## Step 1 — Database: MongoDB Atlas (free)

1. Go to https://cloud.mongodb.com → sign up → **Create a cluster** (free **M0** tier).
2. **Database Access** → Add Database User → username + password (save these).
3. **Network Access** → Add IP Address → **Allow access from anywhere** (`0.0.0.0/0`) — required because Render uses dynamic IPs.
4. **Connect → Drivers → Node.js** → copy the connection string:

```
mongodb+srv://<user>:<password>@cluster0.xxxxx.mongodb.net/vyavastha?retryWrites=true&w=majority
```

---

## Step 2 — Backend: Render

### Option A — Blueprint (uses existing `render.yaml`, easiest)

1. Go to https://dashboard.render.com → **New → Blueprint**.
2. Connect your GitHub repo (`vyavastha`). Render auto-detects `render.yaml`.
3. It will prompt for the secrets marked `sync: false`:
   - `MONGODB_URI` → your Atlas connection string from Step 1
   - `JWT_SECRET` → a long random string (e.g. run `node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"`)
   - `FAST2SMS_API_KEY` → your SMS key (or leave blank to skip SMS)
4. Deploy. Your API will live at `https://vyavastha-backend.onrender.com`.

### Option B — Manual

**New → Web Service** → connect repo, then:

| Setting        | Value                    |
|----------------|--------------------------|
| Root Directory | `backend`                |
| Runtime        | Node                     |
| Build Command  | `npm install`            |
| Start Command  | `npm start`              |

**Environment variables** (Settings → Environment):

```
NODE_ENV=production
PORT=5001
MONGODB_URI=<atlas-uri-from-step-1>
JWT_SECRET=<long-random-string>
JWT_EXPIRE=30d
FRONTEND_URL=<your-vercel-url-from-step-3>   (add after Step 3)
FAST2SMS_API_KEY=<optional>
MSG91_AUTH_KEY=<optional>
MSG91_TEMPLATE_ID=<optional>
```

### Verify backend

```bash
curl https://vyavastha-backend.onrender.com/api/health
```

> Free Render instances sleep after 15 min of inactivity — the first request after idle takes ~30–60s (cold start). This is normal on the free tier.

---

## Step 3 — Frontend: Vercel

1. Go to https://vercel.com → **Add New → Project** → import the same GitHub repo.
2. Set **Root Directory** to `frontend` (Vercel auto-detects Vite; `vercel.json` handles SPA routing).
3. **Environment Variables**:

```
VITE_API_URL=https://vyavastha-backend.onrender.com/api
VITE_LOCAL_MODE=false
VITE_GEMINI_API_KEY=<optional>
```

4. Deploy → your app lives at `https://<project>.vercel.app`.

5. **Connect backend ↔ frontend**: go back to Render → your backend service → Environment → add/update:

```
FRONTEND_URL=https://<project>.vercel.app
```

(CORS in `server.js` already allows all `*.vercel.app` origins, but setting `FRONTEND_URL` is recommended.)

### Verify frontend

Open the Vercel URL → register a user → submit a test complaint → check it appears in the dashboard.

---

## Step 4 — AI analyze_service (OPTIONAL)

Only needed if you want CLIP image analysis of complaint photos. It needs ~2GB RAM (PyTorch), so it won't fit Render's free web tier — use a paid instance ($7/mo) or skip it. The app works fine without it.

**Render → New → Web Service → "Deploy an existing image / Dockerfile":**

| Setting        | Value              |
|----------------|--------------------|
| Root Directory | `analyze_service`  |
| Runtime        | Docker             |
| Instance Type  | Starter (512MB+)   |

Then add to **Vercel** env vars:

```
VITE_ANALYZE_URL=https://vyavastha-analyze.onrender.com
```

---

## Alternative — Deploy everything with Docker on a VPS

If you have a VPS (AWS EC2, DigitalOcean, Azure VM, etc.):

```bash
git clone https://github.com/<your-username>/vyavastha.git
cd vyavastha

# Create backend/.env (see backend/.env.example)
cp backend/.env.example backend/.env   # then edit values

docker compose up --build -d
```

Services: frontend `:5173`, backend `:5000`, AI service `:8000`, MongoDB `:27017` (containerized — Atlas not needed).
Put Nginx + Let's Encrypt in front for a custom domain/HTTPS.

> Note: `docker-compose.yml` maps backend to port **5000**, while `render.yaml` uses **5001** — both work because the app reads `process.env.PORT`.

---

## Post-deployment checklist

- [ ] `GET /api/health` returns OK on the Render URL
- [ ] Frontend loads and can register/login (proves API + DB connectivity)
- [ ] Submit a complaint with an image (proves Multer uploads work)
- [ ] Official/admin login works and shows the complaint
- [ ] Socket.io real-time updates work (status changes reflect live)
- [ ] (Optional) Seed demo services for QR ratings: `node backend/seedServices.js` — run it as a one-off against your Atlas URI locally

## Troubleshooting

| Problem | Fix |
|---|---|
| `MongoNetworkError` on Render | Atlas Network Access must allow `0.0.0.0/0`; check user/password in URI |
| CORS error in browser | Ensure `FRONTEND_URL` is set on Render to the exact Vercel URL |
| 404 on page refresh (Vercel) | Already handled by `vercel.json` rewrites — redeploy if edited |
| Render cold starts slow | Normal on free tier; upgrade to Starter ($7/mo) for always-on |
| Image uploads lost after redeploy | Render's filesystem is ephemeral — migrate `uploads/` to Cloudinary/S3 for permanence |
