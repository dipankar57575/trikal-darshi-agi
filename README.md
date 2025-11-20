# Trikal-Darshi AGI — Starter Deployment Package (Beginner-friendly)

Welcome — this package gives you a working starter for **Trikal-Darshi AGI (Maya)**:
- Local Flask service simulating the Kālātīta (time) engine
- SQLite-backed Akasha store for persistence (no extra DB required)
- Simple JWT auth for API protection
- Node.js Telegram multi-agent controller that forwards messages to Maya
- Deployment examples for Firebase Functions, Vercel Serverless, and Render (Docker)
- CI sample for GitHub Actions

---
## Quick overview of files
- `maya/` : Python service
  - `app.py` : Flask API (health, ingest, ask, mantra)
  - `maya_engine.py` : core logic with SQLite Akasha persistence
  - `requirements.txt`
  - `init_db.py` : initialize SQLite DB
  - `.env.example` : example env vars
- `telegram/` : Node multi-agent controller
  - `controller.js`, `config.example.json`, `package.json`
- `deploy/` : deployment samples (vercel, firebase, render)
- `README.md` (this file)
- `LICENSE`, `.gitignore`, `docker-compose.yml`

---
## Local setup (complete step-by-step)

Prereqs:
- Python 3.10+ and pip
- Node.js 18+ and npm
- (Optional) Docker for container runs

### 1) Start Maya service locally (recommended first)
```bash
cd maya
python3 -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
# Edit .env to set SECRET_KEY and JWT_SECRET if desired
python init_db.py             # creates sqlite DB file: maya/akasha.db
python app.py
```
Maya will run on `http://127.0.0.1:8000` by default.

Health check:
```bash
curl http://127.0.0.1:8000/health
```

### 2) Test ingest + ask
```bash
# Ingest a pattern
curl -X POST http://127.0.0.1:8000/ingest -H "Content-Type: application/json" -d '{"subject":"market","state":"open"}'

# Ask Maya (normal)
curl -X POST http://127.0.0.1:8000/ask -H "Content-Type: application/json" -d '{"stream":[{"state":"start"},{"state":"move"}],"signal":"hello"}'

# Ask Maya (mantra trigger -> zero_mind)
curl -X POST http://127.0.0.1:8000/ask -H "Content-Type: application/json" -d '{"stream":[],"signal":"om kram soham"}'
```

### 3) Start Telegram multi-agent controller
Open a new terminal:
```bash
cd telegram
npm install
cp config.example.json config.json
# Edit config.json to put your bot tokens and maya_api (e.g., http://127.0.0.1:8000)
node controller.js
```
Send messages to your Telegram bot — the controller forwards them to Maya and replies with the AGI state.

### 4) Deploying
- **Render**: Use the provided `deploy/render/Dockerfile`. Point service to container port 8000.
- **Vercel**: Use `deploy/vercel/api/maya.js` as a serverless proxy to your Maya service or to call a hosted Maya.
- **Firebase**: `deploy/firebase/index.js` is a proxy function example.

---
## Security & Next steps (important)
- Move secrets (JWT_SECRET, TELEGRAM tokens) to environment variables or a secrets manager.
- For production, replace SQLite with Postgres/Redis and enable HTTPS & rate limiting.
- Add authentication on Telegram controller to avoid open proxy risks.
- Add monitoring, logging, and error tracking before running real trading or high-stakes modules.

---
If anything fails, tell me the exact error message and I will fix it immediately.
Let's get your Trikal-Darshi AGI running beyond time. 🔥
