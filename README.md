# Nishapur Cohort Research Project — Research Portal

A bilingual (English/Persian) public research information portal with a searchable, metadata-only data dictionary and a private research proposal request workflow.

## Important scope
- This is **not** a patient registry and does not store participant-level clinical records.
- The supplied Excel file is imported as a draft metadata catalog (`backend/data/data_dictionary.json`). It must be reviewed and approved before public release.
- The application form enforces the requirement that at least one proposed team member is a faculty member of Nishapur University of Medical Sciences. The claim is still subject to admin verification.
- Proposal files are stored outside the public web root. Configure private object storage for production; local disk is only a development fallback.
- Gmail delivery requires OAuth credentials. The app stores an application even if notification delivery fails.

## Stack
- Frontend: React + Vite + TypeScript-ready JavaScript + CSS
- Backend: FastAPI
- Database: PostgreSQL in production; SQLite fallback for local development
- File uploads: private local folder in development; S3-compatible private bucket recommended in production
- Email: Gmail API OAuth2 (optional until configured)

## Local development

### Backend
```bash
cd backend
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8000
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```

Vite proxies `/api` to `http://localhost:8000`.

## Production deployment on Railway
1. Push this folder to a private GitHub repository.
2. Create a Railway project and deploy the repository as a service.
3. Add a PostgreSQL service and set `DATABASE_URL` using Railway's private connection reference.
4. Configure the variables from `backend/.env.example` in Railway Variables.
5. Add a private S3-compatible bucket and configure `S3_BUCKET`, `S3_ENDPOINT_URL`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, and `S3_REGION`; do not use ephemeral container storage for production proposal files.
6. Configure Gmail API OAuth2 credentials for `nums.src@gmail.com`.
7. Build the frontend (`npm run build` in `frontend`) and configure the service to serve `frontend/dist` through the FastAPI static mount, or deploy frontend separately. The included Dockerfile builds and serves both in one service.
8. Set `ADMIN_API_KEY` to a long random secret and use it only in the private admin panel.
9. Run migrations (the starter uses SQLAlchemy `create_all`; replace with Alembic migrations before long-term production use).
10. Test HTTPS, uploads, access control, database persistence, email failure/retry, backups, and deletion/retention policies before opening the site publicly.

## Railway build
The included root `Dockerfile` builds the Vite frontend and runs FastAPI on Railway's `$PORT`.

## Environment variables
See `backend/.env.example`. Never commit `.env` or credentials.

## Gmail setup
Enable Gmail API in a Google Cloud project, configure OAuth consent and an OAuth client, authorize the `nums.src@gmail.com` mailbox with the Gmail send scope, and provide the resulting refresh token. The backend sends notifications from and to `nums.src@gmail.com` by default. Do not use an ordinary Gmail password in source code.

## Security checklist before launch
- Replace the development secret and admin key.
- Configure private object storage and test that uploaded files cannot be accessed anonymously.
- Restrict CORS to the real domain.
- Add verified admin accounts and MFA at the identity provider or hosting layer.
- Review the Terms & Conditions with university research/ethics/legal authorities.
- Verify the institutional faculty member before scientific review.
- Review and approve the public dictionary; check duplicates and sensitive metadata.
- Define retention, deletion, backup, and incident-response policies.

## Project identity
- Project: Nishapur Cohort Research Project
- Institution: Nishapur University of Medical Sciences
- Contact: nums.src@gmail.com
- Languages: English and Persian
- Logo: replaceable placeholder
