# Run Instructions (quick)

## 1) Backend (FastAPI + MySQL)

### Prereqs
- Python 3.11+ (or 3.12)
- MySQL 8.x

### MySQL setup
1. Create DB and tables by running `backend/database_schema.sql` in MySQL Workbench **OR** CLI:
   - Create database `blood_donation_db`
   - Run the schema file

### Configure env
Copy:
- `backend/.env.example` -> `backend/.env`
and set:
- DB_HOST, DB_PORT, DB_USER, DB_PASSWORD, DB_NAME

### Run backend
```bash
cd backend
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

Backend API base: `http://127.0.0.1:8000/api`

## 2) Frontend (Vite + React)

Copy:
- `.env.example` -> `.env` (optional)
and set:
- `VITE_API_BASE_URL=http://127.0.0.1:8000/api`

Run:
```bash
npm install
npm run dev
```

Frontend: `http://localhost:5173`
