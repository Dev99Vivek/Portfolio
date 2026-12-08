# Developer Portfolio

A full-stack portfolio project with a React frontend and a FastAPI backend.

## Stack

**Frontend**
- React
- React Router
- CRACO build tooling

**Backend**
- Python and FastAPI
- MongoDB through Motor
- Pydantic request validation

## Repository layout

- `frontend/` — React application.
- `backend/server.py` — FastAPI application.
- `backend/requirements.txt` — Python dependencies.

## Run locally

### Backend

1. Create a Python virtual environment.
2. Install dependencies:

```bash
cd backend
python -m venv .venv
# Activate the virtual environment for your shell, then:
pip install -r requirements.txt
```

3. Create `backend/.env` with the required server-side values:

```env
MONGO_URL=your_mongodb_connection_string
DB_NAME=your_database_name
```

4. Start the API:

```bash
uvicorn server:app --reload
```

### Frontend

In a second terminal:

```bash
cd frontend
yarn install
yarn start
```

Create a production build with `yarn build`.

## Configuration and security

- Keep database credentials and all other secrets in environment variables.
- Never commit `.env` files, API keys, access tokens or private credentials.
- Configure CORS for the actual deployed frontend origin before production deployment.
- Review authentication, input validation and rate limiting before exposing write endpoints publicly.

## Verification status

The repository contains frontend and backend source code. Run the frontend build, backend tests and an end-to-end deployment check before treating a release as production-ready.