# Database schema (planned initial migration)

- `settings(key PRIMARY KEY, value_json, updated_at)` — profile, preferences, targets.
- `seasons(id PRIMARY KEY, name, theme, start_date, end_date, status, created_at, updated_at)`.
- `goals(id PRIMARY KEY, season_id REFERENCES seasons, title, target_value, unit, deadline, progress_mode, manual_progress, created_at, updated_at)`.
- `tasks(id PRIMARY KEY, title, description, status, priority, due_date, scheduled_date, estimated_minutes, goal_id REFERENCES goals, created_at, updated_at)`.
- `identity_versions(id PRIMARY KEY, content_json, created_at)`.
- `daily_records(local_date UNIQUE, mode, target_snapshot_json, reflection_json, created_at, updated_at)`.

Use foreign keys, indexes on dates and references, WAL where supported, and transactional migrations. This schema is a design document; SQLite is not wired up yet.
