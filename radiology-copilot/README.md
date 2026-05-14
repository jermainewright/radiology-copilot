# Radiology Copilot

A modern AI radiology report generation platform scaffold built with Next.js 14, TypeScript, Tailwind CSS, shadcn/ui-style components, FastAPI, PostgreSQL, OpenAI streaming, MONAI, PyTorch, Cornerstone.js, and Docker.

<a href="https://faithokonkwor.github.io/radiology-copilot/">
  <img src="/images/app-image.png" width="100%"/>
</a>

---

🔗 **[Live Demo](https://faithokonkwor.github.io/radiology-copilot/)**

</div>

> Clinical safety note: this application is a development scaffold for radiologist-in-the-loop workflows. AI output must be validated by qualified clinicians and locally validated before clinical deployment.

## Features

- Upload CT/MRI/X-ray DICOM studies.
- Parse DICOM metadata and persist study, series, findings, report, and assistant message records in PostgreSQL.
- Initialize a Cornerstone.js viewer with overlay support for suspicious region bounding boxes.
- Run a MONAI/PyTorch abnormality detection service boundary with a deterministic local baseline.
- Stream OpenAI-generated report drafts and chat assistant responses, with offline fallback when no API key is configured.
- Save/export report drafts from the UI.
- JWT-ready registration and login endpoints.
- SaaS dashboard analytics and responsive dark-mode UI.
- Docker Compose for frontend, backend, and PostgreSQL.

## Repository layout

```text
radiology-copilot
├── .github/
│   └── workflows/
│       └── pages.yml
├── .gitignore
├── .gitkeep
├── LICENSE
├── README.md
├── backend/
│   ├── Dockerfile
│   ├── app/
│   │   ├── __init__.py
│   │   ├── api/
│   │   │   ├── __init__.py
│   │   │   └── routes.py
│   │   ├── core/
│   │   │   ├── __init__.py
│   │   │   ├── config.py
│   │   │   └── security.py
│   │   ├── db/
│   │   │   ├── __init__.py
│   │   │   └── session.py
│   │   ├── main.py
│   │   ├── schemas/
│   │   │   ├── __init__.py
│   │   │   └── api.py
│   │   └── services/
│   │       ├── __init__.py
│   │       ├── ai_detection.py
│   │       ├── imaging.py
│   │       └── reporting.py
│   └── pyproject.toml
├── images/
│   └── app-image.png
├── database/
│   └── init.sql
├── docker-compose.yml
└── frontend/
    ├── .eslintrc.json
    ├── Dockerfile
    ├── app/
    │   ├── dashboard/
    │   │   └── page.tsx
    │   ├── globals.css
    │   ├── layout.tsx
    │   ├── login/
    │   │   └── page.tsx
    │   ├── page.tsx
    │   ├── reports/
    │   │   └── page.tsx
    │   ├── studies/
    │   │   └── [id]/
    │   │       └── page.tsx
    │   └── upload/
    │       └── page.tsx
    ├── components/
    │   ├── ai/
    │   │   └── chat-assistant.tsx
    │   ├── dashboard/
    │   │   └── analytics-cards.tsx
    │   ├── demo/
    │   │   ├── demo-footer.tsx
    │   │   └── theme-toggle.tsx
    │   ├── dicom/
    │   │   └── dicom-viewer.tsx
    │   ├── layout/
    │   │   └── sidebar.tsx
    │   ├── reports/
    │   │   └── report-editor.tsx
    │   ├── ui/
    │   │   ├── button.tsx
    │   │   ├── card.tsx
    │   │   └── input.tsx
    │   └── upload/
    │       └── upload-dropzone.tsx
    ├── lib/
    │   ├── api.ts
    │   └── utils.ts
    ├── next-env.d.ts
    ├── next.config.mjs
    ├── package.json
    ├── postcss.config.js
    ├── public/
    │   └── .nojekyll
    ├── tailwind.config.ts
    └── tsconfig.json
```

## Quick start

```bash
cp .env.example .env
# Optional: set OPENAI_API_KEY for real streaming model responses.
docker compose up --build
```

Open:

- Frontend: http://localhost:3000
- API docs: http://localhost:8000/docs
- Health: http://localhost:8000/health

## GitHub Pages demo

The frontend includes a polished static demo for GitHub Pages with animated red/green visual design, a light/dark mode toggle, and the required source-code footer. Build it locally with:

```bash
cd frontend
npm run build:pages
```

The workflow in `.github/workflows/pages.yml` publishes `frontend/out` to GitHub Pages on pushes to `main`.

## Local development

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -e '.[dev]'
uvicorn app.main:app --reload
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

## API overview

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Create a radiology user and JWT |
| `POST` | `/api/auth/login` | Authenticate and return JWT |
| `POST` | `/api/studies/upload` | Upload DICOM and run AI detection |
| `GET` | `/api/studies` | Worklist studies |
| `GET` | `/api/studies/{study_id}/findings` | AI findings for overlays |
| `POST` | `/api/reports/stream` | Stream report draft text |
| `POST` | `/api/reports` | Save report draft |
| `POST` | `/api/assistant/stream` | Stream chat assistant response |
| `GET` | `/api/analytics/summary` | Dashboard metrics |

## Production hardening checklist

- Replace the deterministic AI baseline with validated MONAI model weights and modality-specific preprocessing.
- Add DICOMweb/WADO-RS image streaming for Cornerstone image IDs.
- Enforce PHI controls, encryption at rest, audit logs, RBAC, and deployment-specific HIPAA compliance controls.
- Add Alembic migrations, object storage lifecycle policies, and backups.
- Implement signed-report workflow, PDF export service, and RIS/PACS integrations.
- Add unit, integration, e2e, model monitoring, and security tests.

## Licence

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.
