# Eye Blink Detector — Deployment Guide

## Local Development

### Quick Start
```bash
cd c:/Users/ramwa/Downloads/Eye-Blink-Detector/Eye-Blink-Detector
npm install
npm run dev
```

**What happens:**
- Automatically finds free port (5000, 5001, etc.)
- Prints URL to terminal: `http://127.0.0.1:5001`
- Auto-opens browser
- Uses in-memory storage (no DB needed)

### Optional: Use Postgres Database

If you want to persist data across restarts, provide a Postgres URL:

**Git Bash:**
```bash
export DATABASE_URL="postgres://user:password@localhost:5432/eyeblink"
npm run dev
```

**PowerShell:**
```powershell
$env:DATABASE_URL="postgres://user:password@localhost:5432/eyeblink"
npm run dev
```

---

## Production Build

### Build Locally
```bash
npm run build
```

Output:
- **Client bundle:** `dist/public/` (static HTML/CSS/JS)
- **Server bundle:** `dist/index.cjs` (Node.js server)

---

## Netlify Deployment

### Option A: Static Hosting (Recommended for Frontend Only)

**What it is:** Deploys only the UI. No backend API. Sessions don't persist across deploys.

**Steps:**

1. **Push your code to GitHub:**
   ```bash
   git add .
   git commit -m "add: netlify config and deployment setup"
   git push
   ```

2. **Connect to Netlify:**
   - Go to [netlify.com](https://netlify.com)
   - Click **"Add new site"** → **"Import an existing project"**
   - Choose **GitHub** and select your repo
   - Choose branch (e.g., `main`)

3. **Netlify will auto-detect:**
   - Build command: `npm run build`
   - Publish directory: `dist/public`
   - (These come from `netlify.toml`)

4. **Deploy:**
   - Click **"Deploy site"**
   - Your app is live at `https://<your-site>.netlify.app`

**Limitations:**
- No backend = no session storage
- Camera access works locally but API calls return 404

---

### Option B: Backend + Frontend (Recommended if You Need Sessions)

**What it is:** Full-stack deployment. Requires a Node.js host (not Netlify).

**Recommended hosts:**
- **Render.com** (free tier available)
- **Railway.app** (pay-as-you-go)
- **Fly.io** (free tier, generous limits)
- **Vercel** (with serverless functions)

**Example: Deploy to Render.com**

1. **Create a Git repo (if not already):**
   ```bash
   git init
   git add .
   git commit -m "initial: eye blink detector app"
   git push origin main
   ```

2. **Connect to Render:**
   - Go to [render.com](https://render.com)
   - Click **"New +"** → **"Web Service"**
   - Select your GitHub repo
   - Fill in:
     - **Build command:** `npm run build`
     - **Start command:** `npm start` (or `node dist/index.cjs`)
     - **Environment variables:**
       - `NODE_ENV`: `production`
       - `DATABASE_URL`: `postgres://...` (optional; if omitted, uses in-memory storage)

3. **Deploy:**
   - Click **"Deploy"**
   - Your app is live at `https://<your-service>.onrender.com`
   - API endpoints work at `/api/sessions`

**With Postgres (optional):**
- Render: Add Postgres database in dashboard → copy URL → set `DATABASE_URL` env var
- Then run: `npm run db:push` (after SSH or local dev)

---

## Environment Variables

| Variable | Where | Purpose |
|----------|-------|---------|
| `NODE_ENV` | Netlify / Render | Set to `production` on production |
| `DATABASE_URL` | Render (optional) | Postgres connection string for persistent storage |
| `PORT` | Auto (5000+) | Port to listen on; auto-retries if in use |
| `NO_OPEN` | Local dev | Set to `1` to skip auto-opening browser |

---

## Troubleshooting

### Port already in use locally
The server auto-retries on the next port. Check terminal output for the actual URL.

### Replit logo appears
Already fixed in this repo. Replit plugins only load inside Replit (`REPL_ID` env).

### No camera access in browser
- Ensure your site is `https://` in production (Netlify/Render auto-provide)
- On localhost, camera access may require HTTPS in some browsers (Chrome >= 47 on non-localhost)
- For local dev on HTTP, use Chrome or allow via flags

### Sessions not persisting
- **Local dev:** Using in-memory storage. Restarts lose data.
- **Production (Netlify):** No backend = no persistence by design.
- **Production (Render):** Add `DATABASE_URL` to enable Postgres.

---

## File Structure

```
Eye-Blink-Detector/
  ├── netlify.toml          ← Netlify build config
  ├── server/
  │   ├── index.ts          ← Express server (auto port-retry, auto-open browser)
  │   ├── db.ts             ← DB fallback (in-memory if no DATABASE_URL)
  │   ├── storage.ts        ← InMemoryStorage + DatabaseStorage
  │   └── routes.ts         ← API endpoints (/api/sessions)
  ├── client/
  │   ├── index.html        ← Entry point (neutral favicon)
  │   ├── src/
  │   │   ├── App.tsx       ← Main React app
  │   │   └── components/
  │   │       ├── CameraView.tsx   ← Webcam + eye tracking
  │   │       ├── BlinkGraph.tsx   ← Blink visualization
  │   │       └── StatsPanel.tsx   ← Session stats
  │   └── public/
  │       └── favicon.svg   ← Eye-themed icon
  └── package.json
```

---

## Quick Deploy Checklist

- [ ] Local `npm run dev` works and shows clear URL
- [ ] Camera prompts and UI renders
- [ ] `npm run build` completes without errors
- [ ] `dist/public` folder exists with HTML/CSS/JS
- [ ] Committed to GitHub (if using Netlify/Render)
- [ ] (Optional) Added `netlify.toml` or Render config
- [ ] Deployed to Netlify (frontend only) OR Render (full-stack)
- [ ] Live URL in terminal / dashboard works in browser

---

## Support

For issues:
1. Check terminal output for build errors
2. Verify `NODE_ENV`, `DATABASE_URL`, `PORT` env vars are correct
3. Check Netlify/Render logs in the dashboard
4. Run `npm run check` locally to catch TypeScript errors early

Enjoy! 🚀
