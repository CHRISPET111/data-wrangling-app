# Data Wrangling Quest

A small learning game about data wrangling in pandas. You answer 7 short challenges (data inspection, cleaning, filtering, dates, joins, reshaping and an end-to-end pipeline). Each answer is scored against a keyword rubric and you get feedback.

**Stack:** FastAPI backend, PostgreSQL (via SQLAlchemy), a single-page HTML front end.

## Run it locally

```bash
cd backend
pip install -r requirements.txt
export DATABASE_URL="postgresql://user:password@localhost:5432/quest"
export ALLOWED_ORIGINS="http://localhost:5173"   # optional, for a separate UI
uvicorn main:app --reload
```

Then open http://localhost:8000/app, call `POST /seed` once to create the levels, and start playing. Interactive API docs are at `/docs`.

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/health`, `/config`, `/db-check` | Health and database checks |
| GET | `/app` | The game UI |
| POST | `/seed` | Create and fill the `levels` table |
| GET | `/levels`, `/levels/{n}` | List levels or read one |
| POST | `/levels/{n}/submit` | Submit an answer and get a score |

## Notes and limits

- The scoring is a simple keyword and length rubric, not an AI grader. A good answer in unusual words can fail.
- `POST /seed` is open to anyone. Protect or remove it before exposing the API publicly.
- `frontend/index.html` has a default API address (`data-wrangling-api.onrender.com`). You can change it in the page. If that hosted service is switched off, point the page at your own server.
- No keys are stored in the code. The database address comes from `DATABASE_URL`.
