# CareBridge — API Specification (v1)

Overview

This document outlines the initial REST API endpoints for the CareBridge backend.

Auth

- POST /api/auth/signup
  - Request: { "email": "", "password": "", "displayName": "" }
  - Response: 201 { "id": userId, "email": "" }

- POST /api/auth/login
  - Request: { "email": "", "password": "" }
  - Response: 200 { "accessToken": "<jwt>", "tokenType": "Bearer" }

- GET /api/auth/me
  - Requires Authorization header.
  - Response: 200 { "id": "", "email": "", "displayName": "" }

Health Logs

- POST /api/logs
  - Create a health log
  - Request: {
      "painScore": 0,
      "symptoms": ["headache", "nausea"],
      "medicationTaken": true,
      "memo": "",
      "occurredAt": "2026-06-28T08:00:00Z"
    }
  - Response: 201 { "id": "", ... }

- GET /api/logs
  - Query params: startDate, endDate, recent=7|30
  - Response: 200 [ { log }, ... ]

- GET /api/logs/{id}
  - Response: 200 { log }

- PUT /api/logs/{id}
  - Update log

- DELETE /api/logs/{id}

HealthKit Daily Summary (v1)

- POST /api/healthkit/daily
  - Stores daily summary sent by the mobile app
  - Request fields: date, steps, sleepMinutes, heartRateMin, heartRateMax, restingHeartRate

Pre-Visit Report

- GET /api/reports/previsit?start=YYYY-MM-DD&end=YYYY-MM-DD
  - Response includes aggregated metrics: avgPain, maxPain, frequentSymptoms, medicationMissedCount, sleep/step/HR summaries, and a short text summary.

Errors

- Use standard HTTP status codes and return JSON { "error": "message" }.
# API Spec

## Auth

POST /api/auth/signup
POST /api/auth/login
GET /api/auth/me

## Health Logs

POST /api/health-logs
GET /api/health-logs
GET /api/health-logs/{id}
PUT /api/health-logs/{id}
DELETE /api/health-logs/{id}

## HealthKit Summaries

POST /api/healthkit/daily-summaries
GET /api/healthkit/daily-summaries?startDate=2026-06-01&endDate=2026-06-30

## Reports

GET /api/reports/pre-visit?startDate=2026-06-01&endDate=2026-06-30