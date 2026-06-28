# CareBridge — Database Schema (v1)

Conceptual tables

1) users
- id: UUID (PK)
- email: varchar, unique
- password_hash: varchar
- display_name: varchar
- created_at, updated_at

2) health_logs
- id: UUID (PK)
- user_id: UUID (FK -> users.id)
- pain_score: smallint
- symptoms: jsonb (array of strings) or join table for tags
- medication_taken: boolean
- memo: text
- occurred_at: timestamptz
- created_at, updated_at

3) healthkit_daily_summary
- id: UUID (PK)
- user_id: UUID (FK)
- date: date
- steps: integer
- sleep_minutes: integer
- heart_rate_min: integer
- heart_rate_max: integer
- resting_heart_rate: integer
- created_at, updated_at

Notes
- Use `jsonb` for `symptoms` initially to keep the model simple and flexible.
- Add indexes on `user_id`, `occurred_at`, and `date` for efficient queries.
# DB Schema Draft

## users

- id
- email
- password_hash
- created_at
- updated_at

## health_logs

- id
- user_id
- pain_score
- symptoms
- medication_taken
- memo
- occurred_at
- created_at
- updated_at

## healthkit_daily_summaries

- id
- user_id
- date
- step_count
- sleep_minutes
- heart_rate_min
- heart_rate_max
- resting_heart_rate
- synced_at
- created_at

## visit_reports

- id
- user_id
- start_date
- end_date
- average_pain_score
- max_pain_score
- frequent_symptoms
- medication_missed_count
- summary_text
- created_at