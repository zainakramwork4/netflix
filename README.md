Netflix Clone — Monorepo
========================

Tech stack
- Frontend: Next.js (TypeScript)
- Backend: .NET 8 (C# Web API) + SignalR
- Database: PostgreSQL
- Media: AWS S3 + CloudFront (MinIO locally)
- Reco: Python microservice
- Deployment: Docker (docker-compose for local)

Local development (quick start)
1) Ensure Docker Desktop is running.
2) Copy `.env.example` to `.env` and adjust values.
3) Start services:
   - docker compose up -d --build
4) Frontend: http://localhost:3000
5) API: http://localhost:8080 (health: /healthz)
6) Reco service: http://localhost:5001
7) MinIO Console: http://localhost:9001 (local S3)

Repository layout
- frontend/        Next.js app
- backend/         .NET 8 Web API
- recommendation/  Python FastAPI microservice
- db/              Database init/migrations
- infra/           Docker, scripts

Notes
- AWS S3/CloudFront is used in production; MinIO is provided for local S3-compatible testing.
- JWT secrets in `.env` for local only; use a proper secret manager in prod.


# netflix
