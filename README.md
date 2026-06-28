# CareBridge

CareBridge is a mobile health journaling app MVP designed to help users prepare for medical visits by organizing symptom, pain, medication, and Apple Health reference data into a concise pre-visit summary report.

Purpose
- Build a realistic, interview-friendly full-stack MVP demonstrating mobile + backend product development.
- NOT a diagnosis, prescription, or medical-advice product.

v1 Scope
- Authentication: sign up, login, JWT-based auth, current user endpoint.
- Health logs: create/read/update/delete health logs (pain score, symptoms tags, medicationTaken, memo, occurredAt).
- Timeline views: recent 7 and 30 days.
- HealthKit daily summary storage (reference data only): steps, sleep minutes, heart rate min/max, resting HR.
- Pre-visit report generation (summary stats over a date range).

Non-goals (v1)
- No diagnostic or treatment advice.
- No EMR / hospital integration.
- No Apple Watch app.

Tech stack
- Backend: Java 17, Spring Boot 3, Spring Data JPA
- Database: PostgreSQL
- Auth: Spring Security + JWT (planned)
- Validation: Bean Validation (Jakarta Validation)
- API docs: OpenAPI/Swagger (planned)
- Infra: Docker, AWS (ECS / RDS) deployment (planned)
- Mobile: React Native + Expo (out of scope for now)

Repository layout (initial)
```
carebridge/
├── backend/
├── mobile/
├── docs/
└── infra/
```

Getting started (backend)
1. Start Postgres (see infra/docker-compose.yml):

```bash
docker compose -f infra/docker-compose.yml up -d
```

2. Configure env (optional) and run the Spring Boot app (from `backend`):

```bash
cd backend
mvn spring-boot:run
```

Next steps
- Implement API models and endpoints for `User` and `HealthLog`.
- Add authentication (JWT) and API docs.
# CareBridge

CareBridge is a mobile health journaling app that helps users prepare for medical visits by organizing symptom, pain, medication, and Apple Health reference data into a pre-visit summary report.

## Core Concept

CareBridge helps users record personal health logs and summarize them before a medical visit.

## v1 Scope

- Manual symptom, pain, and medication logging
- Health timeline
- Pre-visit summary report
- Apple Health / HealthKit data import for reference only
- Backend API
- PostgreSQL database
- AWS deployment

## Non-Goals

- No diagnosis
- No prescription
- No medical advice
- No hospital EMR integration
- No Apple Watch app in v1
- No AI medical judgment