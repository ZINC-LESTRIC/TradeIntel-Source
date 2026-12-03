# TradeIntel

Trade & logistics intelligence platform for customs clearance, trade records, search, and AI-assisted analysis.

**Stack**
- **Backend**: FastAPI + MongoDB (Motor) + JWT auth + bcrypt
- **Frontend**: React 19 + Tailwind CSS + shadcn/ui + React Router + Recharts
- **Features**: Auth (register/login/admin), trade records CRUD, bulk upload, search, dashboard, AI integration hooks

## Project Structure

```
├── backend/
│   ├── server.py          # FastAPI application
│   └── requirements.txt
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/    # UI (shadcn)
│   │   ├── pages/         # Dashboard, Records, Search, Upload, Auth...
│   │   ├── context/       # AuthContext
│   │   ├── layouts/
│   │   └── lib/
│   ├── package.json
│   └── ...
└── README.md
```

## Backend Setup

```bash
cd backend
python -m venv venv
source venv/bin/activate   # or venv\Scripts\activate on Windows
pip install -r requirements.txt

# Required environment variables
export MONGO_URL="mongodb://localhost:27017"
export DB_NAME="tradeintel"
export JWT_SECRET="your-strong-secret"
export ADMIN_EMAIL="admin@example.com"
export ADMIN_PASSWORD="change-me"
# Optional: EMERGENT_LLM_KEY for AI features

uvicorn server:app --reload --host 0.0.0.0 --port 8000
```

API base: `http://localhost:8000/api`

## Frontend Setup

```bash
cd frontend
yarn install          # or npm install
yarn start            # runs on http://localhost:3000
```

Configure API base URL in `src/lib/api.js` if needed (defaults usually point to backend).

## Notes

- Default admin is created from `ADMIN_EMAIL` / `ADMIN_PASSWORD` env vars on first run (see server logic).
- This repository was initialized from a source archive. Review secrets and environment configuration before deploying.
- Existing related repository: [TradeIntel](https://github.com/ZINC-LESTRIC/TradeIntel)

## License

Private / All rights reserved (update as needed).
