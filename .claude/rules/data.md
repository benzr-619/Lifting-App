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

## `goal_reps` on range lifts differs from the range (found 2026-12-13)
Lateral raise has `goal_reps = 15` but `rep_range_low/high = 10/20`, floor 7; Curl also has 15,
and gets the same range with migration 029 (it was the superset partner, without one). The native engine judges range-lift catch-up sets at `rep_range_low`, not `goal_reps`. Since the 2026-12-13
revision (NATIVE_REDESIGN_PLAN.md §4) every set's `target_reps` is "today's number" (set 3: the +1/predicted target;
sets 1–2: goal reps, or the predicted number on the judged catch-up set). Before it, every native set stored `goal_reps`.
**Decided 2026-12-13 (Ben): keep both at 15.** `goal_reps` is the exercise's long-run rep goal, not the number
for today. Three numbers, three jobs: `goal_reps` (the exercise's goal), T (set 3's advance line), and the day's set-3
target (+1 or predicted, what he should expect to hit). A lower number on a given day comes from the target, never
from editing `goal_reps`.

## Stance codes in `session_sets.weight_lbs` (2026-12-21)
Stance sets store the stance code there (1 = the first of `exercises.stance_labels`). Rows before that date are NULL:
show reps only, never "Stance 0". Exclude `progression_type = 'stance'` from any weight or volume sum.

## Rehab rows are kept but unread (2026-12-25)
Rehab was removed from the native app; no data was dropped. The 6 rehab `exercises` are still `is_active = true`, and old
`sessions` rows with `kind = 'rehab'` (2 never completed) remain. So any query on `sessions` filters `kind = 'lift'` or a gym day, and any query
for all exercises filters `category = 'lift'`. "Copenhagen plank" (gym day 1, stance) is a lift; "Copenhagen adduction
plank" is the old rehab row.

## Weights that aren't multiples of 5 (2026-12-31, LiftNative migration 030)
`exercises.extra_weights SMALLINT[]` (NULL = none) lists loadable weights off the `increment_lbs` grid. Only "Prone Y raise"
(`a2000007`, day 2, optional) has one: {3}. The PWA's math rounds to 5s and can't handle such a weight (ramp targets and the
-10% deload turn 3 into 5); the native app guards it in `Loads`. The standing "Y raise" (`a2000006`) is `is_active = false`
from the same migration. Session `b02e9023` (2026-12-31) has set 1 on the old exercise and sets 2-3 on the new one, so don't
assume an exercise has 3 rows per session. **Written, not applied yet** (check the column before relying on it).

## Reps in the weight columns (2026-12-31, LiftNative migration 031)
For "Ab roller" (`a3000005`) `exercise_state.set1/2/3_weight` hold the reps of its last completed session, not pounds, and
`maxed` means maintain. Exclude `is_bodyweight` rows from any weight sum. **Written, not applied yet.**
