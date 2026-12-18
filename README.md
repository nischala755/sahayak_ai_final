# SAHAYAK AI

A classroom-support prototype that helps teachers turn a teaching difficulty into a practical activity, suggested dialogue, classroom-management tips, and a quick understanding check.

Built for the Shikshalokam Hackathon 2026 Finals. The repository demonstrates a React interface, a FastAPI backend, Groq-powered playbook generation, and cached teaching resources.

## What you can explore

- **Teacher workspace:** submit classroom questions, browse quick fixes, view teaching playbooks and mind maps, and review SOS history.
- **CRP and DIET dashboards:** explore cluster- and district-level views using demonstration data.
- **Language support:** Hindi, Kannada, and English interface resources; browser speech features depend on device and language availability.
- **Offline support:** service-worker and IndexedDB caching for previously available content. New AI responses require connectivity.
- **Resource retrieval:** keyword-ranked teaching quick fixes and NCERT references, with optional YouTube search.
- **SDK examples:** JavaScript and Python clients in [sdk/](sdk/).

## Architecture and engineering decisions

| Component | Implementation | Purpose |
| --- | --- | --- |
| Web interface | React 18, Vite, Tailwind CSS, Recharts | Role-based workflows and visual teaching aids |
| API | FastAPI and Pydantic | Request validation and application endpoints |
| Authentication | JWT with demonstration accounts | Session handling for the prototype |
| Generation | Groq chat completions through asynchronous HTTPX | Context extraction and structured playbooks |
| Retrieval | Local JSON resources with keyword scoring | Reuse relevant teaching material before generation |
| Server cache | Optional Redis with time-to-live entries | Reuse generated responses |
| Browser storage | IndexedDB and service worker | Access previously cached content |
| Application data | In-memory mock database | Reproducible demonstration scenarios |

For an SOS request, the backend extracts teaching context, checks the response cache, and searches local quick fixes. A sufficiently relevant quick fix is reused; otherwise, Groq generates a playbook. The response is enriched with references and video resources. If generation is unavailable, the service returns a template fallback.

The active SOS route uses [groq_service.py](backend/app/services/groq_service.py). The former Mistral module is a compatibility wrapper; the older Gemini implementation remains separate.

## Local setup

Use Python 3.11 and Node.js 22 as a starting environment for the project's existing dependencies. A full clean-install compatibility matrix has not yet been established.

### 1. Clone and configure

```bash
git clone https://github.com/nischala755/sahayak_ai_final.git
cd sahayak_ai_final
```

Copy the root `.env.example` to `.env` and fill in your local values. The backend loads **the repository-root `.env`**, not `backend/.env`.

| Variable | Purpose |
| --- | --- |
| `GROQ_API_KEY` | Enables live Groq generation; leave empty to use fallback responses |
| `GROQ_MODEL` | Model identifier; defaults to `llama-3.3-70b-versatile` |
| `JWT_SECRET` | Set to a randomly generated secret for your environment |
| `REDIS_URL` | Optional Redis connection; defaults to `redis://localhost:6379` |
| `YOUTUBE_API_KEY` | Optional live video search |
| `DEBUG` | Application setting; set to `false` for a hosted demo |

Generate a JWT secret locally with:

```bash
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

Keep API keys in the root `.env` locally or in the hosting provider's environment variables. Frontend variables and Git commits must not contain live credentials.

### 2. Start the backend

Create a virtual environment in the repository root:

```bash
python -m venv .venv
```

Activate it with `.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS/Linux, then run:

```bash
python -m pip install -r backend/requirements.txt
cd backend
python -m uvicorn app.main:app --reload --port 8000
```

API documentation: [localhost:8000/docs](http://localhost:8000/docs). Health endpoint: [localhost:8000/health](http://localhost:8000/health).

### 3. Start the frontend

In a second terminal, from the repository root:

```bash
cd frontend
npm ci
npm run dev
```

Open [localhost:5173](http://localhost:5173). Vite forwards `/api` requests to the local backend.

## Try the demo

These accounts are intentionally public demonstration accounts. Use synthetic classroom scenarios only.

| Role | Username | Password |
| --- | --- | --- |
| Teacher | `priya` | `demo123` |
| CRP | `amit` | `demo123` |
| DIET | `rekha` | `demo123` |

1. Sign in as the teacher and browse a quick fix.
2. Submit a classroom question with a grade, subject, and preferred language.
3. Explore the playbook and mind map.
4. Switch roles to explore the cluster and district dashboards.

See [PRESENTATION.md](PRESENTATION.md) for a concise walkthrough.

## Repository guide

| Path | Contents |
| --- | --- |
| [backend/app/routes/](backend/app/routes/) | Authentication, SOS, dashboard, video, and collective-solution endpoints |
| [backend/app/services/](backend/app/services/) | Generation, retrieval, cache, and resource integrations |
| [backend/app/models/](backend/app/models/) | Pydantic request and response models |
| [backend/app/data/](backend/app/data/) | Demonstration records and teaching resources |
| [frontend/src/pages/](frontend/src/pages/) | Login and role-based dashboards |
| [frontend/src/components/](frontend/src/components/) | Shared UI and teacher tools |
| [frontend/src/services/](frontend/src/services/) | API client and browser storage |
| [sdk/](sdk/) | Example client integrations |
| [scripts/](scripts/) | Content-maintenance utilities |

## Current scope and limitations

This is a portfolio and hackathon prototype, not a production school-information system.

- Dashboard statistics and impact projections are demonstration data, not outcomes from a field study.
- Retrieval uses keyword matching; an embedding-based vector retrieval pipeline is not implemented.
- Application records use an in-memory store and are not durable across backend restarts.
- Demo authentication accepts a shared password. Production use requires replacing demo authentication and reviewing authorization, rate limits, and CORS.
- Cached content can support limited offline use; fresh generation and external search require network access.
- AI responses need teacher review. Language quality and learning outcomes have not been systematically evaluated.
- There is no verified public deployment link yet.

The Groq migration was checked for Python syntax, missing-key fallbacks, keyword context extraction, and mocked generation with a Kannada prompt. Live Groq requests, a complete application test suite, and hosted end-to-end verification remain pending.

## Deployment notes

The frontend currently uses same-origin `/api` URLs. A hosted deployment must proxy those paths to FastAPI or deliberately configure a backend URL in the frontend. Setting a frontend environment variable alone does not currently change the API client.

For a Render backend service, use `backend` as the root directory, `pip install -r requirements.txt` as the build command, and `uvicorn app.main:app --host 0.0.0.0 --port $PORT` as the start command. Configure secrets on Render and use `/health` as the health-check path. Frontend hosting and API routing still need to be configured and verified together.

## Next steps

- Complete and verify the hosted demo.
- Add durable storage and production authentication.
- Add integration tests for login, SOS generation, and fallback behavior.
- Evaluate retrieval quality and multilingual outputs with documented test cases.
