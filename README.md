# SchemeSahay — Scheme Discovery and Application-Readiness Prototype

SchemeSahay is a web application prototype intended to help users explore scheme records, compare profile information with structured eligibility rules, organize required documents, and track application-readiness tasks.

> **Important:** The repository's bundled scheme records are explicitly demo data. Eligibility and readiness outputs are rule-based estimates over those records, not official eligibility decisions. Verify every scheme, benefit, threshold, document requirement, application channel, and deadline against the relevant government authority before relying on it.

## Current capabilities

### User and profile workflows
- Registration and login using token-based authentication.
- Citizen profile fields used by the eligibility and readiness workflows.
- Application records and application-status routes.

### Scheme discovery and matching
- Structured scheme records stored in MongoDB.
- Deterministic keyword-overlap matching against scheme names, descriptions, benefits, categories, and business keywords.
- Optional OpenAI-compatible chat-completions integration for semantic matching when configured.
- The LLM matching prompt instructs the model not to invent eligibility rules, benefits, amounts, or official facts. The returned text should still be checked against the source scheme records.

### Eligibility and application readiness
- A rule engine evaluates supported operators such as numeric comparisons, equality, inequality, and membership.
- Missing or unsupported values can be returned as requiring verification.
- Eligibility evidence includes the field, configured requirement, user value, result, and explanation.
- A readiness calculation combines eligibility, required-document presence, financial checks, and profile completeness into a weighted score.
- The score is a workflow aid, not an official government assessment or approval prediction.

### Documents and assistance
- Document upload routes and optional Tesseract OCR support.
- Required-document checklist based on scheme records.
- Partner/channel information and application workflow routes.
- A chatbot endpoint that receives profile, application, scheme, and document context from the client.

### Financial scenario support
- A financial what-if simulator route is included in the backend.
- Results depend on the assumptions and inputs supplied to the prototype; they are not loan offers or lender decisions.

## Technology

| Layer | Technologies |
|---|---|
| Frontend | React 18, Vite, React Router 7, Axios, Recharts |
| Backend | Python, FastAPI, Pydantic |
| Database | MongoDB, PyMongo |
| Authentication | JWT, passlib/bcrypt |
| OCR | pytesseract, Pillow; Tesseract executable installed separately |
| Optional AI matching | OpenAI-compatible API via HTTP requests |
| API server | Uvicorn |

## Repository structure

```text
.
├── backend/
│   ├── app/
│   │   ├── config/
│   │   ├── database/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   │   ├── eligibility_engine.py
│   │   │   ├── matching.py
│   │   │   └── readiness_engine.py
│   │   └── utils/
│   ├── chatbot.py
│   ├── seed.py
│   └── requirements.txt
├── docs/
│   ├── architecture.md
│   └── demo-flow.md
└── frontend/
    ├── src/
    ├── package.json
    └── package-lock.json
```

## Run locally

Prerequisites:
- Python version specified in `backend/.python-version`
- Node.js and npm
- MongoDB instance
- Tesseract OCR installed separately if OCR is required

### 1. Configure the backend

From the repository root:

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

On macOS/Linux, activate with:

```bash
source .venv/bin/activate
```

Create a private `.env` file in `backend/` using placeholder keys and your own values:

```env
MONGODB_URI=<your-mongodb-connection-string>
JWT_SECRET=<your-long-random-secret>
AI_ENABLED=false
OPENAI_API_KEY=
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_MODEL=
UPLOAD_DIR=uploads
```

The exact supported settings are defined in `backend/app/config/settings.py`. Never commit actual database credentials, JWT secrets, or API keys.

Start FastAPI:

```bash
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

The API root is `http://127.0.0.1:8000/`; the health route is `http://127.0.0.1:8000/health`; interactive API docs are available at `http://127.0.0.1:8000/docs`.

### 2. Seed demo data (optional)

The repository includes `backend/seed.py`, which clears and inserts demonstration scheme, eligibility-rule, document, and channel records. Review the script before running it: it deletes existing records in those collections.

Run it only against a development database whose contents you are willing to replace. Do not run it against a production database containing real user or application data.

### 3. Start the frontend

Open a second terminal from the repository root:

```bash
cd frontend
npm install
npm run dev
```

Vite prints the local URL (normally `http://localhost:5173`). Configure the frontend API base URL using the mechanism implemented in the frontend source and ensure it points to the backend origin.

## Important data and security notes

- Demo scheme records contain placeholder source URLs and illustrative requirements. They must not be presented as official government facts.
- The seeded data is deliberately marked as demo data; the seed script deletes existing records in several collections before inserting its fixtures.
- Document uploads and profile information may contain sensitive personal data. Use synthetic test data during development and restrict access to uploaded files.
- The backend mounts the upload directory under `/uploads`; review access control and retention before production use.
- Use unique, strong JWT secrets and restricted database credentials. Rotate any secret that has been committed or exposed.
- The CORS configuration currently includes broad Vercel preview-origin matching; restrict allowed origins to trusted deployments before production use.
- Optional LLM matching sends the user's text and supplied scheme records to the configured external API. Do not send personal data unless authorized and the provider's data handling is understood.

## Known limitations

- No automated test suite was present in the repository tree when this README was prepared.
- The bundled scheme records are demo fixtures, not a verified government scheme catalogue.
- Rule-based eligibility checks only the fields and operators encoded in the stored rules. Missing values and unsupported rules require manual verification.
- Readiness scores are internally weighted workflow estimates, not official eligibility decisions.
- Keyword matching is lexical and can miss relevant schemes or rank irrelevant ones. LLM output may be incomplete or incorrect.
- OCR availability depends on a separately installed Tesseract executable and the quality of uploaded documents.
- The project does not itself submit applications to government portals or guarantee approval, benefits, or partner assistance.

## Documentation

- [Architecture](docs/architecture.md)
- [Demo flow](docs/demo-flow.md)

## Contributing

Contributions are welcome. Please include reproduction steps, tests where available, and authoritative sources for any scheme-data changes. Never commit real identity documents, personal profiles, credentials, or API keys.

## License

No license file was present in the repository when this README was updated. Unless a license is added, standard copyright applies and reuse permissions are not explicitly granted.
