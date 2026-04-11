# MedAudit AI

Multi-agent healthcare billing auditor using:
- MCP (tools)
- A2A agents
- Synthetic FHIR data

## Run Backend
```bash
uvicorn backend.api.routes:router --reload
```

## Run Frontend
```bash
cd frontend
npm install
npm run dev
```
