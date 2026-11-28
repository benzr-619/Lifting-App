# Data layer (shared `lift` schema)

## RLS policy form (migration 027, 2026-11-28, LiftNative repo)
Every `lift` RLS policy compares `user_id = (select auth.uid())`, not `user_id = auth.uid()`. Same rows; the
sub-select makes Postgres evaluate `auth.uid()` once per statement instead of once per row (Supabase
advisor `auth_rls_initplan`). **New `lift` tables and policies must use the `(select auth.uid())` form.**
The `public.*` policies on this instance belong to another app: leave them alone.

## Foreign-key indexes (migration 027)
`sessions(user_id)`, `session_sets(user_id)`, `exercise_state(exercise_id)`, `plateau_trials(exercise_id)`,
`checkins(user_id, mantra_id)`. A new FK needs a covering index (advisor `unindexed_foreign_keys`).
Re-run the performance advisor (Supabase MCP `get_advisors`, project `copzqbnjoakvcrvmedev`) after DDL.
Fresh indexes show as "unused index" (INFO) until queries hit them; that's expected.
