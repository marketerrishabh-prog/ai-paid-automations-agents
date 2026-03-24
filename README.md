# AI Agency Framework
**8-Agent Paid Media Automation Platform**
FastAPI · LangGraph · React · Redis · Render

---

## Stack
| Layer | Tech |
|---|---|
| Frontend | React 18 + Vite + Recharts + Zustand |
| Backend | FastAPI + LangGraph + Anthropic SDK |
| State | Redis (agent state, pub/sub, gate storage) |
| Queue | Celery (scheduled A4/A7 tasks) |
| Deploy | Render (backend + frontend + Redis — one `render.yaml`) |

---

## Local Development

### 1. Clone & setup
```bash
git clone https://github.com/YOUR_USERNAME/ai-agency-framework
cd ai-agency-framework
```

### 2. Backend
```bash
cd backend
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp ../.env.example .env
# Edit .env → add your ANTHROPIC_API_KEY
uvicorn backend_main:app --reload --port 8000
```

### 3. Redis (local)
```bash
# macOS
brew install redis && brew services start redis

# Ubuntu/WSL
sudo apt install redis-server && redis-server --daemonize yes

# Docker
docker run -d -p 6379:6379 redis:alpine
```

### 4. Frontend
```bash
cd frontend
npm install
npm run dev
# → http://localhost:5173
```

Frontend dev server proxies `/api/*` → `localhost:8000` and `/ws/*` → `ws://localhost:8000`
so no CORS issues locally.

---

## Deploy to Render (one-click via Blueprint)

### Step 1 — Push to GitHub
```bash
cd ai-agency-framework
git init
git add .
git commit -m "initial commit"
git remote add origin https://github.com/YOUR_USERNAME/ai-agency-framework.git
git push -u origin main
```

### Step 2 — Create Render Blueprint
1. Go to **https://dashboard.render.com**
2. Click **"New"** → **"Blueprint"**
3. Connect your GitHub account → select `ai-agency-framework` repo
4. Render reads `render.yaml` → auto-creates 3 services:
   - `ai-agency-backend`  (Python web service)
   - `ai-agency-frontend` (Static site)
   - `ai-agency-redis`    (Redis instance)

### Step 3 — Add your Anthropic API key
1. In Render dashboard → `ai-agency-backend` → **Environment**
2. Add: `ANTHROPIC_API_KEY` = `sk-ant-your-key-here`
3. Click **Save** → service auto-redeploys

### Step 4 — Done! 
- Frontend: `https://ai-agency-frontend.onrender.com`
- Backend:  `https://ai-agency-backend.onrender.com`
- API docs: `https://ai-agency-backend.onrender.com/docs` (dev only)

---

## Auto-deploy on push
Every `git push origin main` triggers:
- Render detects the push via GitHub webhook
- Rebuilds backend → zero-downtime deploy
- Rebuilds frontend → new static assets

No manual steps needed after initial setup.

---

## API Reference

### Run an agent task
```bash
POST /campaigns/{campaign_id}/task
{
  "agent_id": "A0",
  "task_type": "analyse",
  "payload": { "campaign": "SaaS Q2", "spend": 3812, "budget": 4200, "roas": 4.2 }
}
```

### Approve a human gate
```bash
POST /gates/{gate_id}/decision
{ "gate_id": "...", "decision": "approved", "reviewer": "john" }
```

### WebSocket log stream
```js
const ws = new WebSocket('wss://ai-agency-backend.onrender.com/ws/logs')
ws.onmessage = (e) => console.log(JSON.parse(e.data))
// { agent: "A1", level: "INFO", ts: "...", msg: "..." }
```

---

## Project Structure
```
ai-agency-framework/
├── render.yaml              ← Render Blueprint (defines all 3 services)
├── .env.example
├── .gitignore
├── backend/
│   ├── backend_main.py      ← FastAPI + LangGraph (all 8 agents)
│   └── requirements.txt
└── frontend/
    ├── index.html
    ├── package.json
    ├── vite.config.js       ← dev proxy config
    └── src/
        ├── main.jsx
        ├── App.jsx           ← full dashboard UI
        ├── api.js            ← API + WebSocket client
        └── store.js          ← Zustand global state
```

---

## Agents
| ID | Name | Trigger | Human Gate |
|---|---|---|---|
| A0 | Orchestrator | All tasks entry point | No |
| A1 | Meta Agent | Creative fatigue, monitoring | No |
| A2 | Google Agent | KW strategy, RSA | No |
| A3 | Research & Intel | Nightly competitor scan | No |
| A4 | Technical Health | Hourly (Celery beat) | No |
| A5 | Copy & Concept | Fatigue refresh trigger | **Yes** |
| A6 | Design & Production | Copy approval | **Yes** |
| A7 | Reporting & Narrative | Weekly (Celery beat) | No |
