# Blood Donation System Backend (FastAPI + MySQL)

This backend matches the React/Vite frontend in this repo (`src/app/services/*Service.ts`).

## ✅ What’s implemented

- MySQL database (schema provided)
- JWT authentication (30 min expiry)
- Roles: `customer`, `admin`
- CRUD APIs:
  - `/api/auth/*`
  - `/api/users/*` (admin-only for list/delete)
  - `/api/donors/*`
  - `/api/requests/*`
  - `/api/donations/*` (admin-only)
  - `/api/inventory/*` (read for all authenticated; update admin-only)

## 1) Create the database

1. Create a MySQL database user (optional) and database.
2. Run the schema:

```sql
SOURCE database_schema.sql;
```

The schema creates:
- `users`
- `donors`
- `blood_requests`
- `donations`
- `blood_inventory` (seeded with all 8 blood types)

## 2) Configure environment variables

Copy the example file:

```bash
cp .env.example .env
```

Update `.env` with your MySQL credentials and a strong `jwt_secret_key`.

## 3) Install & run

From `backend/`:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

Frontend will call: `http://localhost:8000/api`

## 4) Seed an admin user

Registration (`/auth/register`) always creates a **customer** user.

To create an admin, insert a row with a **bcrypt-hashed** password.

### Quick way (Python snippet)
Run this inside the backend venv:

```python
from passlib.context import CryptContext
pwd = CryptContext(schemes=["bcrypt"], deprecated="auto")
print(pwd.hash("admin123"))
```

Then insert:

```sql
INSERT INTO users (email, password, name, role)
VALUES ('admin@bloodbank.com', '<PASTE_HASH_HERE>', 'Admin User', 'admin');
```

## 5) API docs

Once running:
- Swagger UI: `http://localhost:8000/docs`
- OpenAPI JSON: `http://localhost:8000/openapi.json`
