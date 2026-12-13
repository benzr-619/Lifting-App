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

## Grind and Flow tables Lift writes (2026-12-07, LiftNative `mantra-widget`)
The mantra widget's Meditate/Spanish check-offs insert into and delete from `public.archive` and
`public.task_events` (Grind and Flow's own tables, same auth user). This is the only exception to
"leave `public.*` alone": Lift touches only rows it can match by title + Area Home + date, and never
changes those tables' policies or schema. `public.archive.user_id` has no default, so inserts send it.
Widget taps don't write directly (2026-12-13): the extension flips the glyph and queues the tap in
the App Group, and the app sends it on its next launch or foreground. A check-off can reach Grind and
Flow hours late, stamped with the tap's time.

## `goal_reps` on range lifts is stale (found 2026-12-13)
Lateral raise has `goal_reps = 15` but `rep_range_low/high = 10/20`, floor 7; Curl (its superset partner, no range)
also has 15. The native engine ignores `goal_reps` for range lifts (catch-up base = `rep_range_low`), but the app still
uses `goal_reps` for the set 1–2 rep stepper and their stored `target_reps`. Set 3's `target_reps` is the "+1" rep
target since the 2026-12-13 revision (NATIVE_REDESIGN_PLAN.md §4); before it, every native set stored `goal_reps`.
Whether to set these two to 10 is Ben's open call. Don't change them silently.
