# Career Copilot — AI Resume Automation

An academic team project (Minor Project I, JUET Guna) exploring evidence-grounded résumé tailoring and job matching. The prototype separates job ingestion, matching, drafting and review so that candidates can inspect recommendations before using them.

**Developer portfolio:** [Utkarsh Shah](https://utkarsh-portfolio-lovat.vercel.app/)

## What the project explores

- FastAPI REST gateway for résumés, jobs, agent workflows, telemetry and a browser-extension interface.
- Job-posting screening for hidden text, suspicious patterns and prompt injection.
- FAISS-based similarity matching and a heuristic job-legitimacy check.
- A drafter/reviewer workflow with task-based model routing; optional live Groq inference and deterministic fallback.
- Event-driven communication via Redis or asynchronous local dispatch, with SQLAlchemy persistence.
- Fact checking of numerical claims against candidate evidence; output still requires human review.

This is an academic prototype, not a production hiring system or a guarantee of ATS results. Live provider availability depends on configuration; the fact verifier is a heuristic, not proof of factual correctness.

## Repository map

| Path | Purpose |
| --- | --- |
| `backend/app/` | API, services, persistence and event bus |
| `browser-extension/` | Browser extension client |
| `stitch_ai_career_copilot/` | Dashboard interface |
| `reference_repos/` | Reference projects and design inspiration |
| `report/`, `presentation/` | Academic project materials |

## Run locally

From the repository root, with Python and pip installed:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn backend.app.main:app --host 127.0.0.1 --port 8000
```

Open the [local web app](http://127.0.0.1:8000/app) or [API docs](http://127.0.0.1:8000/docs). The default local database is SQLite. Redis is optional; the local async dispatcher is used if Redis is unavailable. Set `GROQ_API_KEY` in a local `.env` only if live Groq inference is required. Use synthetic candidate data for evaluation, and never commit credentials or real résumés.

## Further reading

- [System workflow and architecture](INTEGRATED_SYSTEM_WORKFLOW.md)
- [Codebase walkthrough](WALKTHROUGH_WEEK_1_TO_7.md)
- [Presentation guide](CODEBASE_PRESENTATION_GUIDE.md)

The linked architecture documents describe project design goals; inspect the implementation to distinguish planned functionality from tested behavior.
