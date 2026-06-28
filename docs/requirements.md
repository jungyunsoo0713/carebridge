# CareBridge — Requirements (v1)

Functional requirements

- Users can sign up and log in.
- Users can create health logs with: painScore (0-10), symptoms (tags), medicationTaken (boolean), memo (optional), occurredAt (datetime).
- Users can view a timeline of logs (recent 7 and 30 days).
- Users can view, update, and delete individual logs.
- Store daily HealthKit summary records sent from the mobile app: steps, sleepMinutes, heartRateMin, heartRateMax, restingHeartRate.
- Generate a pre-visit report for a date range containing aggregated stats.

Non-functional requirements

- Use PostgreSQL for persistent storage.
- API must be implemented with Spring Boot and expose RESTful JSON endpoints.
- Use JWT for stateless authentication.
- Validate request payloads using Bean Validation.
- Provide OpenAPI documentation for the API surface.
- Use Docker for local infra (Postgres) and prepare for AWS deployment.

Privacy & Safety

- The app stores personal health data — treat it as sensitive.
- No medical advice or automated diagnosis provided.
# CareBridge v1 Requirements

## Problem

Patients often forget symptom details when visiting a doctor. CareBridge helps users organize their symptom, pain, medication, and Apple Health reference data before a medical visit.

## Main Features

### 1. Health Log

Users can create health logs with:

- Pain score: 0-10
- Symptom tags
- Medication taken: true/false
- Memo
- Occurred time

### 2. Timeline

Users can view their health logs by date.

- Today
- Recent 7 days
- Recent 30 days

### 3. Pre-Visit Report

Users can generate a pre-visit report with:

- Average pain score
- Maximum pain score
- Frequent symptoms
- Medication missed count
- Sleep summary
- Step count summary
- Heart rate summary

### 4. Apple Health Import

CareBridge v1 reads only selected Apple Health data:

- Step count
- Sleep analysis
- Heart rate
- Resting heart rate

## Non-Goals

- No diagnosis
- No prescription
- No medical advice
- No hospital EMR integration
- No Apple Watch app