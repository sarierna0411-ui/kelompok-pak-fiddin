# AI Agent Starter

Minimal full-stack AI Agent:
- Backend: Flask (Python)
- Frontend: React (Vite)
- Docker + docker-compose
- Optional: integrasi OpenAI jika `OPENAI_API_KEY` disediakan

## Cara jalan cepat (local)
1. Backend:
   ```bash
   cd backend
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   export FLASK_APP=app.py
   flask run
