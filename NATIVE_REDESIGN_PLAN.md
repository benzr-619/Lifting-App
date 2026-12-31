# Lift → native iOS: redesign plan

Status: draft v1, 2026-11-20. Built from the consultant interview in the Lifting App project. Supersedes nothing yet. The PWA stays live until cutover (Phase 8).

**Rehab removed (Ben, 2026-12-25).** The app tracks lifting and running only. Rehab isn't replaced by anything: no warm-up checklist, no calf work, and the **phase 7 pre-run activation is dropped**. All rehab data stays in the database (`rehab_log`, `sessions.kind`, `exercises.category`/`rehab_key`, the rehab exercises, `cycle_plan.rehab_exercise`/`rehab_timing`), unread. No migration. Rehab never affected grading, so cycle, run and lift rules are unchanged. This overrides every rehab mention below.

**Where things stand (2026-11-28):**
- **Cursor cutover done 2026-11-28.** `native_cursor_live` is **on**: the native app owns the cursor and the PWA is no longer opened. Started at P4 D1 (clean cycles 1/2, last outcome clean, 0 rest days); `cutover_start` audit row written on the first Lift launch. `cycle_started_on` was set by hand to 2026-11-28 before that launch, because the writer would otherwise have taken the previous cycle's D1 (11-19) from `daily_log`. Pre-cutover snapshot **#2**; restore = `tools/snapshot.py restore 2 --apply`.
- **Merged to `LiftNative` main:** Phases 0–6 (4b follow-ups, `shadow-validation`, cursor writer, Phase 6, Phase 5 included), the can't-run gates + text cleanup, and the rest-timer alerts. Migrations through 024.
- **On `phase-6b-widget`, needs review + merge:** Phase 6b, mantras + home-screen widget. Migration **025 is already applied** to the live DB. Report: `LiftNative/PHASE6B_REPORT.md`.
- **Lifts are logged in the native app only.** Runs stay in the PWA until cutover. Daily rule until then: open the PWA first, then native; never lift in the PWA.
- **Critical path to switching:** shadow chip green or explained over several days → first real-device lift write verified → cutover per `LiftNative/SHADOW_AND_CUTOVER.md`. Phases 6b and 7 are not needed to switch.
- **Next:** review + merge 6b → fix the wallpapers (§6, Phase 6b result) → Phase 7 → Phase 8.
- **Migration numbering:** next free number is **026**. Every session checks `supabase/migrations` on main and the live DB before numbering.
- **Pending real-device checks:** Supabase writes on the first real lift; HealthKit run/ride import against real data (the shadow check exercises this daily); the 6b list in its report (widget overnight, tap with the app closed, dark wallpaper match).
- **`LATER_IDEAS.md` is not in either repo** (the 6b prompt pointed at it for a tasks section on the widget). Add it here if a later phase should read it.
- **Workflow:** the planning chat makes decisions and records them here; Claude Code builds one phase per session and writes `PHASE*_REPORT.md`; Ben brings reports back for review. Planning-side files are written twice and verified, because the sync has dropped single writes.

---

## 1. What changes and why (interview decisions)

| Topic | Decision |
|---|---|
| Center of gravity | Strength training first, run schedule/progression second. Rehab was optional, then removed 2026-12-25. |
| Knee | Pain stays at 1–2 with no swelling. The remaining risk is mileage creep. Keep the **mileage-patience** machinery (8-day cycle, rest-day budget, clean-cycle phase advance, flagged-run deload/regress). Drop the morning pain/swelling gate, ROM stages, and readiness traffic light. |
| Check-in | Journaling only: mood faces plus 2 prompts. Changes nothing in the plan. Picks the **mantra of the day** (added 2026-11-22): one is required to save, and a new one can be written right there (2026-11-25). |
| Home-screen widget | "Check in" cue until today's check-in is saved, then the mantra of the day, plus today's intended workout (lift day, run miles/type). Added 2026-11-22, cue rule and Hybrid mockup 2026-11-25. |
| Status | Manual **Sick** and **Ski/Travel** on/off only. Deload stays automatic (flagged run). Injured is handled by discussion, not built in. |
| Progression | Remove the subjective "confirm" tap. A per-exercise set-3 target T decides (§4). |
| Progress view | Per-exercise history, plus a progression nudge inside the active workout. |
| Activities | The app holds only what you're training and progressing. Tennis-as-run is retired. **Exception (2026-11-22): Peloton bike swaps**, a budgeted, tracked substitute for easy runs per the Winter Protocol (§4a), so a dark or cold day isn't run-or-nothing. |
| Winter | Governed by the **Winter Cross-Training Protocol** (Claude doc: https://claude.ai/artifact/Br5mafd4hmHRmcDpRHRx5r). The engine enforces its counting and budget rules (§4a); bike setup, cadence, class choice and FTP stay in the doc as reference. |
| Health data | Capture silently in the background, then run one scheduled analysis to separate signal from noise. |
| Platform | Native SwiftUI via Xcode on a free Personal Team. Supabase stays the backend. |
| Post-phase-7 run plan | TBD. Model plans as swappable content so the knowledge-base or Garmin Coach work can happen later without app changes. |

## 2. Architecture

```
iPhone app (SwiftUI, iOS 17+)
  ├─ Engine (pure Swift, no I/O, unit-tested)  ← progression + cycle logic
  ├─ HealthKit reader  ← runs, distance, weight, sleep, resting HR (Garmin → Apple Health)
  ├─ Live Activity widget ext + local notifications  ← rest timer
  └─ supabase-swift  ──►  Supabase `lift` schema (same project)
Supabase edge function (cron, Phase 7)  ── Garmin Personal API (pull-only) ──► health_daily
```

- **Why Supabase stays:** the free account has no iCloud/CloudKit. History survives the 7-day re-sign, and you can keep analyzing in R.
- **Why the engine is pure Swift with tests:** the JS has ~165 functions and zero tests. The port is the moment to lock behavior down. Golden tests are generated by running the existing JS engine in Node, then asserting Swift matches.
- **Free-account constraints:** the app expires every 7 days (re-run from Xcode, or SideStore auto-refresh). No push or iCloud. HealthKit, App Groups, Background Modes, locally started Live Activities, and local notifications all work. **Phase 0 proves this before anything is ported.**
- **Offline:** you lift at home on Wi-Fi, so writes go straight to Supabase, with a simple retry queue for failed set writes only.

## 3. Data model

Additive migrations only. Nothing is dropped, so history stays readable. Retired columns stay in place, unread.

**Keep as-is:** `exercises`, `exercise_state`, `sessions`, `plan_config`, `structural_test_windows` (back-to-back run tests are mileage patience).

**Change:**
- `session_sets` + `paused BOOLEAN DEFAULT false` (reps after a rest don't count toward T). No RIR column.
- `plan_state`: add `status TEXT DEFAULT 'normal'` (normal | deload | sick | travel; deload set only by the engine) and `status_since DATE`. Retire `rom_stage*`; `in_deload` maps to `status = 'deload'`.
- `cycle_plan` → keep the rows, add `session_type TEXT` (easy, long, rest, later: tempo, intervals, bike) and `structure JSONB NULL` (workout steps for post-base plans). Add `plan_id` so a future plan is a new set of rows, not a code change.

**New:**
- `runs`: hk_uuid (unique), date, distance_mi, duration_s, avg_hr, source, plan_phase, plan_cycle_day, outcome (clean | flagged | NULL), garmin_feel NULL, garmin_effort NULL.
- `checkins`: date (unique), mood (1–5), grateful TEXT, intent TEXT.
- `status_events`: type, started_on, ended_on, note. An audit trail for the status button.
- `health_daily`: date, sleep_min, resting_hr, weight_lb, hrv NULL, stress NULL, body_battery NULL, source. Garmin-only fields are filled in Phase 7.
- `rehab_log`: date, exercise_key, done BOOL. Was the optional rehab checklist. Kept but unread since 2026-12-25.
- `mantras` (migration 025): id, text (≤ 60 characters), active BOOL, sort_order. Ben's own mantras, edited in Settings or written in the check-in; turned off, never deleted. `checkins` gains `mantra_id`. Seed, in this order: *Love the grind* · *Abandon the self* · *You can just do things* · *Flow* · *Be bored* · *Do hard things*.
- `rides`: hk_uuid (unique), date, duration_min, ride_type (E | T | X), z3plus_min, replaces_plan_day NULL, outcome (clean | flagged | NULL), source. Peloton/Garmin write cycling workouts to Apple Health; ride type is one tap after import.

**Retired (kept, unread):** `daily_log.knee_pain_level`, `joint_fullness`, `activity_type`, `cross_training_completed`; views `v_readiness`, `v_phase_ready` (logic moves into the Swift engine).

## 4. Logic contracts (Swift engine)

**Set 3 is the only test (2026-12-31, Ben). For weighted lifts this replaces every older rule below about catch-up, the set-3 target, the numbers on sets 1–2 and the stall line.** Stance, bodyweight and `maxed` work are unchanged, and so are T, the goal + 5 cap, the ranges, reps-only, the 80 lb cap, the −10 % deload and the 21-day detrain.

1. **Advance:** once sets 1–2 are on their ramp targets, set 3 at T, clean → set 3 + 5 lb. Being caught up is read from the weights, so after a deload or detrain no session is spent confirming it.
2. **Catch-up:** set 3 at base reps (goal, or the range low end), clean → the lagging set + 5 lb: set 2 to its target, then set 1. One step per session. Short or paused repeats the step. Reps on sets 1–2 never block or trigger anything. A skipped set still means the session changes nothing.
3. **Set-3 target:** the latest set 3 + 1 if it was at this weight, catch-up included, capped at T. Reaching T during catch-up holds set 3 and still moves one step.
4. **First session at a new set-3 weight** (going back to an old one counts): min(base, Epley-predicted reps), not raised to the rep floor, never shown below 5. Reps-only lifts keep `rep_range_floor` as the minimum, because Epley ignores arm weight.
5. **Stall:** two sessions in a row with set 3 under the line → −10 %. The line is the rep floor. Until the floor has been reached once at the weight, it's the lower of the floor and predicted reps − 1, so an honest prediction is never a strike. *Why the floor comes back:* kept for good, the June prediction for bench at 60 lb (8) would have excused 8 and 8 in November after months at 12, and cancelled the only real deload. Reps-only lifts always use their floor.
6. **Sets 1–2** show min(goal, predicted reps at that set's weight from the last set 3), same minimums. Guidance only.

*Replay over 2026-06-04 → 12-31 (335 sessions, `HistoryReplayTests`):* 29 catch-up steps would not have happened, because set 3 was short of base reps. Strikes (10) and deloads (1) are the same.

**Progression: same math, new trigger.** `computeProgressionStep` ports unchanged: catch-up order, rep ladder, stall/deload, 80 lb cap, `maxed`. Only the `progressionConfirmed` input changes.

**One rule, a per-exercise number (revised 2026-11-20, replaces the RIR rule).** Set 3 has a target T: the rep count that shows you'd still hit goal reps after the next 5 lb jump. **Hit T clean on set 3 → advance.** No rating and no confirm tap.

> T = ⌈30 × ((1 + goal/30) × (w + 5)/w) − 30⌉, capped at goal + 5. w = current set-3 weight. This is the Epley relation solved for "reps needed now."

- **Why the earlier RIR rule was dropped:** checked against the real roster, the 5 lb jumps are 6–17% of load. Most lifts would have needed RIR > 4 to ever advance, which the scale can't record.
- **Why the target lives on set 3:** in the last 120 days your set-3 reps never exceeded goal on any exercise except lateral raise once. Stopping at goal hides your capacity, and that is the source of the subjectivity. Set 3 becomes "go to T if form stays clean," a capped version of the final-set test used in APRE-style autoregulation. Autoregulation matches or beats fixed loading for strength (Zhang 2021, *Front Physiol*; Hickmott 2022, *Sports Med Open*).
- **The cap at goal + 5** keeps light lifts sane. For every lift except the two below, the predicted reps at the new weight land at or above the 80% rep floor, so the jump won't trigger a false stall (checked numerically).
- **Exception: light isolation lifts** (lateral raise + curl superset, Y raise). A 5 lb jump is 33–50% of load, and predicted reps after the jump (7.5 and 3.3) fall below the floor, so the same rule would cause false stalls. These get their own rule, **wide double progression**: a rep *range* instead of a goal.
  - Lateral raise: 10–20. Advance at 20; after the jump the floor is 7 (predicted 7.5 at 20 lb), so the post-jump dip isn't a stall.
  - Y raise: 15 → 25 reps at 10 lb. Reps only, no load jump; a 50% jump isn't sensible on 5 lb dumbbell increments. Optional finisher, so it can sit there.
  - Light loads with high reps grow muscle about as well when the set ends near failure (Schoenfeld 2017, *J Strength Cond Res*), so the wide range costs nothing for these aesthetics-driven lifts.
- T is recomputed every session from w, so it **shrinks as weights climb**. This retires the 20% classic/rep-ladder mode switch; both become the same rule.
- Catch-up (set 2 → set 1 to their ramp targets at goal reps), stall/deload, the 80 lb cap and `maxed` are unchanged. *(2026-12-13: stall/deload is now judged on set 3 in every state; see the revision below.)*
- Knee-loading lifts (front squat, single-leg bench squat, push press): stop at T. Never go past it, since extra reps near failure add load with no extra information.

Current targets:

| Day | Exercise | Goal | Set 3 (lb) | **T** | Binding |
|---|---|---|---|---|---|
| 1 | Single-leg RDL | 10 | 75 | **13** | formula |
| 1 | Bench press | 12 | 60 | **16** | formula |
| 1 | Renegade rows | 10 | 35 | **15** | cap |
| 1 | Russian twists | 12 | 45 | **17** | formula |
| 1 | Lateral lunge (opt) | 12 | 30 | **17** | cap |
| 2 | Single-leg bench squat | 10 | 30 | **15** | cap |
| 2 | DB push press | 8 | 60 | **12** | formula |
| 2 | Lateral raise (+ curl) | 10–20 range | 15 | **20** | isolation rule |
| 2 | Y raise (opt) | 15→25 | 10 | **25, reps only** | isolation rule |
| 3 | Front squats | 10 | 80 | **13** | formula |
| 3 | Bent-over rows | 10 | 55 | **14** | formula |
| 3 | Single-leg glute bridge | 15 | 30 | **20** | cap |
| 3 | Tricep extension | 15 | 55 | **20** | formula/cap |

Plank (stance) and ab roller (bodyweight) are unchanged.

**Program change (2026-12-21; migration 029, applied only on Ben's approval).** Lateral raise and curl are two normal exercises: this replaces every superset rule in this section. Curl uses lateral raise's range (10–20, floor 7). Lateral lunge → Copenhagen plank (stance work, short → long lever, 15 per side). Plank with shoulder taps retired. Rest between exercises 75 s.

**Per-exercise flags (same rule, different cue):**
- *Form-limited* (renegade rows, Russian twists, single-leg RDL, single-leg bench squat, lateral lunge): the set ends at the first rep where balance or position breaks, not when the muscle fails. That's the cue shown on set 3.
- *Superset* (lateral raise + curl): the anchor (lateral raise) decides; curl **copies** its weights set-for-set. It's one pair of dumbbells with no re-dialing mid-superset, and curl comes second on fatigued arms, so equal load fits (Ben, 2026-11-23). Rep targets are per exercise: each gets its own "+1" from its own last set 3 (2026-12-13).
- *Side finding:* `isKneeLoading` matches "romanian deadlift," but the exercise is named "Single-leg RDL," so it has never been treated as knee-loading. That's probably clinically fine (hip-dominant), but make it explicit in the port.

**Plateau detection (separate from the acute stall/deload; revised 2026-12-13):**
- **Definition:** no new set-3 e1RM best (Epley, `w × (1 + reps/30)`) in the exercise's last **6 eligible sessions**. Counted in sessions, not weeks, because lift frequency varies with shifts.
- **Eligible:** set 3 done, and not a deload, Sick or Travel session. The best is compared against eligible sessions only.
- e1RM rises inside catch-up phases (set-3 reps climb at a flat weight), so catch-up no longer needs the "any event" workaround. A jump only counts as a best if e1RM actually rises (30 × 15 = 45 → 35 × 8 = 44.3 is not a best).
- *Replaces* (2026-11-20): "no progression event of any kind in the last 8 sessions". Progress → exercise shows the set-3 e1RM trend line (new bests marked, non-eligible sessions faint) and "n / 6 since last e1RM best".

**Response: a 6-session trial of a second working set.**
- Set 2 moves to the set-3 weight with a goal-reps target, so there are two hard sets and the target stays objective.
- **Zero added time:** set 2 already exists, it just gets heavier. The suggestion says so.
- **Evidence:** per-session volume shows diminishing returns past about 2 direct sets for strength (Remmert 2025, SportRxiv preprint), so 1 → 2 is the steepest, highest-yield part of the curve. Raising volume relative to a trained person's *own* baseline beat standardized volume for hypertrophy (Scarpelli 2022, *JSCR*). Honest caveat: in one trial, holding volume steady gave the best 1RM gains (Barsuhn 2025, *J Appl Physiol*), so the payoff is mainly size, not guaranteed strength.
- **Built against dismiss-fatigue:**
  - At most **one** active suggestion at a time, starting with the longest-stalled exercise.
  - It's framed as a 6-session trial with an automatic before/after readout (progression events and set-3 e1RM during the trial vs the 8 sessions before), then *keep* or *revert*.
  - A dismissal mutes that exercise for 8 more sessions.
  - If you dismiss 3 suggestions in a row, the feature goes quiet until you re-enable it in Settings: a signal to revisit the design with me, not to keep nagging.
- **Applies to all exercises, knee-loading included** (2026-11-20: knee is stable enough).
- **Excluded:** `maxed`, bodyweight and stance work, and form-ceiling lifts (Russian twists, renegade rows), where a stall is a technique limit.
- Stored per exercise (`exercises.working_sets SMALLINT DEFAULT 1`, plus a `plateau_trials` table: exercise, started_on, ended_on, outcome), so it's reversible and auditable.

**What counts as a rep:** if the target muscle got a rest, the set ended.
- A breath at lockout without setting the weight down (≤ ~3 s) still counts.
- Setting the weight down, or any longer pause, ends the set. Log the reps done before it.
- A "paused" toggle lets you record extra reps; a paused set never counts toward T.
- *2026-12-13:* Ben enters only the reps that count, so the rep target and e1RM use the reps as entered; the paused flag only blocks the advance.

Every progression shows its reason in one line: "16 at 60 → 65 lb next time."

**Contract revision (2026-12-13, planned in the Claude.ai project chat).** The advance rule above is unchanged: hit T clean on set 3 → advance. What changes is the number you aim at, how set 2 is judged, and what counts as a plateau.

*Set-3 rep target ("+1", superseded 2026-12-31).* Set 3 always has a target, shown big, with "Last: N" beside it and T small as the advance line. It's stored in `session_sets.target_reps`.
- **Normal:** target = reps on the most recent set 3 at this same weight + 1, whatever the gap since then. If +1 ≥ T, the target is T.
- **After a set-3 weight change and through catch-up:** target = min(goal, predicted reps at the new weight), never below the rep floor. Predicted = Epley from the last set 3 at the old weight (the jump session's), rounded down. Range lifts use the range low end as "goal". +1 resumes once catch-up completes. Examples: SL bench squat 15 @ 30 → 35 lb: 8. Lateral raise 20 @ 15 → 20 lb: 7. The same rule covers a stall deload or detrain (predicted ≥ goal → goal). No history at all → goal.
- **A floor, not a stop:** keep going while form is clean. Knee-loading lifts (front squat, single-leg bench squat, push press) still stop at T.
- **Results:** beat = "Win", match = "Solid", below = just the number. No failure styling anywhere except the stall rule.

*Three rep numbers, three jobs (Ben, 2026-12-13).* **Goal reps** (`exercises.goal_reps`) is the exercise's long-run goal and only changes when Ben decides (lateral raise and curl stay at 15). **T** is set 3's advance line. **Today's number** is what he should expect to hit today, so the screen never shows a number he can't hit: set 3's target above, and "Goal N" on sets 1–2. On sets 1–2 that's goal reps, except on the catch-up set being judged this session, where it's the last set 3's e1RM predicted at that set's weight, capped at goal reps and never below the rep floor (range lifts: the range low end). A ramp set well below set 3 predicts past goal, so it shows goal; lateral raise's catch-up sets are judged at 15 lb and show 15. All three sets store today's number in `target_reps`. A superset partner's set-3 target is bounded by its anchor's floor, not its own, since it never stalls (curl after 15 → 20: 7, not 12).

*Set 2 (and set 1), superseded 2026-12-31.* A catch-up set that misses repeats its step next session. Nothing else: it never counts toward stall/deload and never blocks set 3. **Stall/deload is judged on set 3 in every state:** set 3 under the floor two sessions running → set 3 −10 % (catch-up included).

*Superset.* Weights: the anchor decides, curl copies set-for-set (unchanged). Rep targets: each exercise's own +1 from its own last set 3; curl's never comes from lateral raise's reps. Only the anchor can stall/deload; curl reps are logged and shown, never acted on.

*Detrain.* Threshold **21 calendar days** since the exercise was last done (was more than 14). The first session back after a detrain adds no stall strike. A Sick absence of 21 days or more detrains on return (was more than 14).

*Unchanged:* stall/deload size (−10 %), catch-up order, 80 lb cap / flat ramp / `maxed`, glute-bridge graduation, knee-loading freezes, 5 lb increments, 60/180 s rests, the plateau response (6-session second-set trial, one suggestion at a time, dismissal muting).

*Replay over 2026-06-04 → 12-13* (`LiftEngine` `HistoryReplayTests`): the revision changes no weight in the recorded history. Detrains would have been 1 instead of 3 (RDL 19 days and SL bench squat 16 days no longer trigger). The +1 target: native era 17 beat, 8 matched, 13 below.

**Knee-aware freezes:** `isKneeLoading` stays. While in the automatic flagged-run deload, knee-loading progression is frozen and everything else progresses.

**Cycle cursor (mileage patience):**
- On run days, the day completes when HealthKit shows a run that day. Plan vs actual miles are both stored, and any distance counts as done.
- On non-run days, the day **auto-completes** at end of day (decided 2026-11-20). This replaces today's `rehab_completed` gate. Auto-completed days are not rest days; the rest-day budget counts only *run* days that were missed.
- Day-8 roll: dirty / neutral / clean as today. The rest-day budget and structural windows are unchanged.
- **Flare input = flagged run only:** a Clean/Flagged prompt appears when a run is detected, and later this could come from Garmin's post-run feel if the API exposes it. The 1st flag deloads, and a 2nd before a clean cycle regresses one phase.
- No more next-morning deferred localStorage advances. The engine computes the cursor from DB facts on launch.

**Deload is automatic, not a button.** It's what happens after a flagged run: runs capped at `deload_run_mile_cap`, knee-loading lift progression frozen, everything else normal. It exits on the **next run logged Clean, at least `flare_min_rest_days` later.** That replaces the old "clean morning check-in" exit, since the check-in no longer asks about the knee.

**Sick button (the only manual status):**
- On/off. While on, the cycle is paused: missed runs don't count against the rest budget or dirty the cycle, and nothing progresses or stalls.
- It ends when you tap "I'm back". No fixed length.
- If you were out 21 days or more (more than 14 until 2026-12-13), the existing detrain deload applies to lifts automatically. Writes `status_events`.

**Injured: not built.** That's a conversation, and the fixes go through Settings → Advanced.

**Kept as-is:** detraining deload (≥ 21 days since 2026-12-13; was > 14), superset handling, stance progression, buffer/seam days.

### 4a. Winter rules (from the Winter Protocol, decided 2026-11-22)

**Sequence stays fixed.** The cursor stays sequential. Run order matters, especially toward future race training: hard/easy spacing, long-run placement, back-to-back blocks. The only flexibility is a **guarded adjacent swap**. Today and tomorrow may trade places only if the swap:
- doesn't split a structural back-to-back block,
- doesn't put two hard sessions on consecutive days,
- doesn't put a hard session the day before the long run.

The app offers the swap only when it's valid. Otherwise the schedule decides.

**Early run (revised 2026-11-24).** A run on a no-run day is auto-swapped onto tomorrow only if the guards pass *and* it meets tomorrow's completion bar: ≥80% of planned for a long-run or block day (the capped plan in deload), any distance for other run days. Otherwise it gets no cycle credit and tomorrow's run stays open.

**Bike swap.**
- **Easy for easy:** an E ride may replace an *easy* run, never the long run or a structural block.
- A T/X ride is never a swap by default. It's cross-training: no cursor credit, Z3+ minutes against the ledger, and it counts toward the hard-session budget with the usual spacing warnings. A T ride on an unrun easy-run day asks "Count as today's easy-run swap?"; if confirmed (and the ledger allows it), the swap is credited and the ride still counts as hard. An X ride never swaps.
- Duration: aim for 1–1.25× the replaced run at easy pace, capped at 45 min. Credit floor 0.9×. Too long is credited with a note, and every minute counts in the ledger.
- Swaps stay **under 50% of the cycle's planned run sessions**. Over it, "Can't run?" shows no bike tier, with the reason.
- X rides are locked until phase 6, then at most 1 per cycle.
- Advances the cursor, logs 0 run miles.
- Offered after the release-valve tiers: full run, then short run (≥50% of planned and ≥2 mi, which counts as a run day with actual miles), then bike.

**Cycle grading by miles run.** Extends clean/neutral/dirty:

| Outcome | Condition |
|---|---|
| Clean | No flare, rest budget OK, ≥80% of planned miles run, long run and any structural block done as runs |
| Neutral | 50–79% run, a key run missed, or illness. Clean count kept, not reset |
| Low dose | <50% run. Neutral, plus a warning. Worse grade wins: this holds even if the only miss is a short long run |
| Step back | 2 consecutive low-dose cycles → next cycle one phase lower |
| Dirty | Flare. Existing deload/regress rules |

From mid-cycle, the Block screen shows projected run miles vs plan with the protocol's 80%/50% warnings.

**Bike ledger (own load account).**
- Tracked per cycle as Z1–2 minutes and Z3+ minutes.
- **A minutes budget, not a ride count (revised 2026-11-24).** Starts at 90 min, Z1–2 only; the number of rides is unconstrained.
- Step up only after a cycle with rides that was flag-free *and* stayed within its minutes: +20%. Flag-free but over budget → hold the step. A flag drops one step. One variable per step: minutes *or* the Z3+ unlock. So 90 → 108 → 108 with Z3+ unlocked (30 min, one class) → 129 → 155 …
- Z3+ unlocks at step 2 (after 2 flag-free ledger cycles within budget).
- Over the ledger → no bike swap offered: run (short run counts) or rest.
- **Gate change vs the protocol:** no morning knee-pain input (Ben, 2026-11-22: pain is rare enough not to build in). Ledger progression instead gates on **no flagged run or flagged ride in the cycle**. Rides get the same Clean/Flagged prompt as runs, and a flagged ride follows existing flare rules. A flagged ride or run means the next cycle's ledger drops back one step.

**Hard-session budget.**
- At most 2 per cycle, bike and run combined. T/X rides, fartlek, and the long run count; strides don't.
- Never on consecutive days, never the day before a long run or a back-to-back block.
- The app warns (doesn't block) when a planned or logged session breaks this. It also warns on a heavy leg day within 24 h of a hard session.

**Gap re-entry.** Set by days since the last outdoor run:
- ≤6 → no change
- 7–13 → day 1 of the current phase
- 14–27 → one phase lower
- ≥28 → two phases lower

Applied on launch with a confirm screen, because it's a big cursor move. Ski/travel days pause the cursor but still count toward the gap.

**Run floor.** At least 2 runs per cycle, one of them the long run. Below that, the cycle can't be better than low dose.

## 5. Screens

Visual direction: the bold color-block mockup (`mockup-bold-blocks.html`). The pain characters are recast as mood faces.

**Design system:** a single `DesignSystem.swift` (color tokens incl. dark-mode variants, type scale, spacing, radii, card/button/chip styles) extracted from the mockup. Every screen uses it; no raw colors or fonts in views. Screens the mockup doesn't cover get a mockup review before their phase (Block, Progress, widget); the rest are built from the design system and adjusted on the phone.

1. **Today:** status pill (normal / deload / sick / travel; tap → Sick or Ski/Travel on/off) plus a Phase · Day badge. Lift hero with Start or Resume. Run card showing planned miles, which flips to actual miles when Health has the run, with a Clean/Flagged tap. On an easy-run day, a "Can't run?" link opens the release-valve tiers (short run → bike swap if the ledger allows) and the guarded adjacent swap when valid. A check-in prompt if not done; once it is, the mantra takes the greeting's place.
2. **Block:** replaces Calendar. The current 8-day cycle in order, plus rest-day budget (used/2), clean cycles toward the next phase (n/2), **run miles vs plan with the 80%/50% projection**, hard-session count (n/2), and bike ledger use. Upcoming phase preview. No free reordering.
3. **Workout:** the mockup's log-set screen. Set 3 shows its target T ("aim for 16, stop if form breaks") and a Paused toggle. A progression strip: last 6 sessions of this exercise as a sparkline, plus "next milestone" (e.g., "16 at 60 → 65 lb next"). The rest timer launches a Live Activity: lock screen and Dynamic Island countdown, a local-notification chime, and Skip and +30s buttons.
4. **Progress:** per-exercise history (Swift Charts) of set-3 weight over time with reps overlaid, weekly run mileage vs plan, and a `maxed` flag list.
5. **Check-in:** mantra chips (one tap; "+ New" writes one, which joins the list), 5 mood faces, "Grateful for…", "Today I want to…". Mantra and mood are required to save. A journal history list that shows each day's mantra.
6. **Home-screen widget** (WidgetKit, small + medium; rewritten 2026-11-25). Type only on the `paper` background, no cards or chips. Mockup: the Hybrid artboard, https://claude.ai/artifact/HxEY4DtP4xeTjdWCiDKMf8.
   - Top: a "Check in" cue (coral, → arrow) until today's check-in is saved, then today's mantra big, with a trailing period. *(Replaces "keep showing the last pick with a subtle cue".)*
   - Bottom: the plan as one line with dots: coral = lift, blue = run, hollow ring = rest ("Lift · Day 2", "Run · 3 mi easy"; small: "Lift 2", "3 mi", "5.9 mi · Long"). In Clear/Tinted the run dot is a hollow ring. Sick/Travel show a ring with that word.
   - Data: an App Group cache the app writes on every Today load and check-in save, with 7 days precomputed (assuming the plan gets done). It rolls back to the cue at midnight without the app being opened. The payload is one "today" struct with optional sections (mantra, plan), so a tasks section can be added later. No to-do tables are read.
   - Tap → check-in if it isn't done, otherwise Today.
7. **Settings:** the mantra editor (add, edit, reorder, turn off; no deletes) and the plateau switch. **Settings → Advanced:** the cursor editor and session re-date/delete from the old long-press panel. Still deliberate, so they're buried in Settings rather than a gesture.

## 6. Build plan

Each phase gets one Claude Code session. Hand Claude Code this file first: *"Read NATIVE_REDESIGN_PLAN.md and CLAUDE.md before doing anything."*

**Phase 0: Timer spike (go/no-go, ~½ day).**
> Create a new Xcode project `LiftNative` (SwiftUI, iOS 17, bundle id `com.benzr.lift`) in a sibling folder to this repo. Add a Widget Extension with Live Activity support (`NSSupportsLiveActivities`). Build one screen with a "Start 60s rest" button that (1) starts a Live Activity showing a `Text(timerInterval:)` countdown on the lock screen and Dynamic Island, (2) schedules a local notification with sound at the end time, (3) offers Skip and +30s via `LiveActivityIntent`. It must sign with a free Personal Team; if any capability fails to provision, stop and report which. No Supabase, no app logic.

**Phase 0 result (2026-11-22): GO.** Simulator and real iPhone, free Personal Team (24877829AV), no capability failures. Project at `../LiftNative`, bundle `com.benzr.lift` + widget `com.benzr.lift.RestTimerWidget`; shared timer code in `Shared/` is reused in Phase 3. Carry-forward requirements:
- Request notification permission **before** any timer can start (first workout start). Timers created before the prompt is answered stay blocked until reinstall.
- Silent mode mutes the chime (iOS rule; Critical Alerts are not obtainable). Vibration + the Live Activity are the alert. Accepted.
- Focus modes: not used, so no Time Sensitive work.
- Lock-screen button latency of 1–2 s is acceptable.
- Garmin watch mirroring of the rest-end alert is a Garmin Connect settings question, checked later.

**Phase 1: Skeleton + data.**
> In LiftNative, add supabase-swift, connect to project `copzqbnjoakvcrvmedev` schema `lift` (anon key from index.html). Create Codable models for exercises, exercise_state, sessions, session_sets, cycle_plan, plan_state, plan_config. Build a read-only Today screen that shows current phase/day, today's plan row, and today's exercises with weights. Use the color tokens from mockup-bold-blocks.html.

**Phase 1 result (2026-11-22): DONE.** Verified on iPhone with live data. Repo `github.com/benzr-619/LiftNative` (private). Notes carried forward:
- Sign-in required (RLS enforced); one-time email + password in Keychain, same account as the PWA.
- `DesignSystem.swift` exists with dark-mode variants. **Ben reviewed dark mode: approved** ("feels like the same app").
- **Fonts: bundle Fraunces + Archivo** (both OFL) at the start of Phase 3, as a one-file swap in DesignSystem.swift.
- Start-workout button arrives in Phase 3. ROM stage decoded but unused (retired, §3).
- Time Sensitive / Focus: **closed, not needed** (Ben doesn't use Focus). Garmin watch mirroring: deferred, settings-only.

**Phase 2: Engine port + tests.**
> Port the progression engine (`computeProgressionStep`, `classicTargets`, `repFloor`, `repCeiling`, `progressionVariant`, stance progression, detrain check, `isKneeLoading`) from index.html to a pure Swift module with no I/O. Write a Node script that runs the JS versions over a grid of inputs and emits JSON fixtures; write XCTest cases asserting identical outputs. Then replace the confirm gate and the 20% mode switch with the set-3 target T rule in §4 (reproduce the §4 table as a test). Report any JS behavior that disagrees with `.claude/rules/progression.md`.

**Phase 2 result (2026-11-23): DONE** on branch `phase-2-engine` (40 tests; JS parity on 9,012 progression / 180 stance / 300 detrain cases; mutation check 362 failures). Report: `LiftNative/PHASE2_REPORT.md`. Decisions from review:
- **Rules doc wins over JS** where they disagree (incl. the 8 minor mismatches), except where the report shows the JS behavior is what Ben actually trains on.
- **Superset:** `is_superset_anchor` decides (lateral raise). Curl mirrors the anchor's weights, per the original superset decision. (JS bug: whichever loaded first progressed; curl never ran through the engine.)
- **`maxed` is terminal:** detrain skips maxed exercises.
- **Lateral raise post-jump floor = 7** (predicted 7.5 at 20 lb; 8 would cause a false stall).
- Front squat at 80 lb ceiling follows the cap/`maxed` path; T is moot there.
- Y raise keeps normal catch-up (sets 1–2 step 5→10 lb at goal reps; set 3 already does ~14 at 10).
- Travel freezes lift progression like Sick. A paused set under the rep floor still counts as a failure.
- Rep ranges move from hard-coded names to columns in migration 010 (Phase 3).
- Plateau detection is built in Phase 5 (it needs Progress history).
- PWA `.claude/rules/progression.md` is not updated (PWA is being retired); findings live in LiftNative.
- **Follow-up review (2026-11-23), merged to main, 50 tests:**
  - Detrain lowers sets 2/1, never raises them. Accepted; this replaces the doc's literal wording.
  - **Superset mirroring = curl *copies* the anchor's weights, set for set.** Same dumbbells, no re-dialing mid-superset; this was the original reason for the rule. It corrects Phase 2's "same rule on curl's own weights." Curl's own reps are logged but don't drive progression.

**Phase 3: Workout flow + timer.**
> First, bundle Fraunces + Archivo and switch DesignSystem.swift to them. Then build the Workout and Log Set screens per the mockup, including the set-3 target T and Paused toggle, the progression strip, and the Phase 0 Live Activity timer (60s/180s). Write sets to Supabase with a retry queue. Link the `LiftEngine` package. Apply migration `010_native_v1.sql` (adds `session_sets.paused`, `plan_state.status`, `status_since`, `exercises.rep_range_low/rep_range_high` for lateral raise 10–20 and Y raise 15–25 reps-only) via the Supabase MCP. Supersets, skip reasons, and session resume must match current behavior.

**Phase 4: Runs + cycle engine.**
> Add HealthKit read for running workouts, distance, body mass, sleep, resting HR. Create `runs` table; on foreground, import today's runs (dedupe by HK UUID) and show the Clean/Flagged prompt for new ones. Port the cycle cursor (`advanceCycleDay`, rest-day recompute, structural windows, seam buffer, flare/deload/regress) to the Swift engine, computed from DB facts on launch rather than localStorage pending flags. Non-run days auto-complete at end of day. Golden-test against the JS as in Phase 2.

**Phase 3 result (2026-11-23): merged to main.** Workout flow, Live Activity timer, fonts, migration 010 (+`rep_range_floor`, `rep_range_reps_only`), curl copies the anchor (53 tests). Real-device Supabase write test is **pending Ben's next lift**. From now on, lifts are logged only in the native app; the PWA keeps runs/rehab until cursor cutover.

**Phase 4 result (2026-11-23): on `phase-4-runs`** (78 tests; 5,300 PWA-parity cases; cursor preview only, no live writes). Report: `LiftNative/PHASE4_REPORT.md`. Decisions from review:
- **Rest-day budget = 8+2:** a clean cycle finishes its 8 days within 10 calendar days. A rest day = a calendar day the cursor did *not* advance (in practice, a missed run day, since non-run days auto-complete). This is stricter than the PWA's "no activity at all," but blowing the budget makes the cycle **neutral, not dirty** (§4a): no credit, no reset.
- **Early run auto-swap:** an unplanned run on a non-run day is auto-treated as the guarded adjacent swap with the next day, if the §4a guards allow it. The app says so on Today. If the guards don't allow it, the run is logged with no cycle credit. (Fixes the 11-21 case. Build in 4b alongside the manual swap.)
- **Regression:** the flagged run that triggers a phase regression does *not* count as day 1 of the lower phase; the next morning starts at day 1.
- **Cycle start is stored** (`plan_state.cycle_started_on`), not inferred from a day-1 check-in row.
- Hard-coded `pain <= 3` deload exit: moot (native exit = next clean run per §4).
- **Cursor cutover:** after 4b, once HealthKit import is verified against real runs. At cutover the native app owns the cursor and the PWA stops being opened (its advances run only on boot, so not opening it is the freeze). No PWA code change is needed unless Ben wants a read-only banner.

**Phase 4b: Winter rules.**
> Implement §4a: `rides` table + HealthKit cycling import with E/T/X tag and Clean/Flagged prompt; bike-swap and release-valve flow on easy-run days; guarded adjacent swap; mileage-based cycle grading (clean/neutral/low-dose/step-back); bike ledger with flag-based gating; hard-session budget warnings; gap re-entry with a confirm screen; `travel` status. Golden-test every grading outcome in the §4a table and every swap-guard rule.

**Phase 4b result (2026-11-24): on `phase-4b-winter`**, shadow mode (114 tests; migrations 012–013; no live cursor writes). Report: `LiftNative/PHASE4B_REPORT.md`. Decisions from review:
- **No swap across a cycle boundary** (day 8 ↔ next day 1 stays blocked; the cycle is the grading unit). Add a Today heads-up on a day-8 non-run day: "Tomorrow starts a new cycle. A run today won't count; save it for tomorrow."
- **Any run distance completes the day.** Short-run thresholds are guidance only, and grading reflects the low miles. A short run on a long-run/block day does not count as that key run being done.
- **Bike ledger numbers match the Winter Protocol:** 90 min start, ≤20% per step, Z3+ after 2 flag-free ledger cycles (~one 30-min class). Also verify the protocol's conversion: a swap ride = 1–1.25× the replaced run's duration, capped at 45 min.
- **Follow-ups (2026-11-24), merged to main:** early runs need tomorrow's completion bar; worse grade wins under 50%; the ledger is a minutes budget with one variable per step, growing only after a flag-free cycle within budget; swaps <50% of planned runs; X locked until phase 6, 1 per cycle; swap credit floor 0.9×; easy-for-easy swaps with a T-ride confirm. §4a is updated to match. Migration 015.
- Uncredited runs' miles are excluded from grading but still count for flags and the hard-session budget.
- The untested screens (Can't-run sheet, gap re-entry confirm, Travel toggle) get demo-data scenarios so they can be exercised in the simulator.

**Phase 5: Block + Progress screens.** *Gate: Block + Progress mockups reviewed with Ben in the planning chat first.*
> Build Block (current cycle board, rest budget, clean-cycle counter, phase preview) and Progress (Swift Charts per-exercise history, weekly run mileage vs plan, maxed list). Add plateau detection + the 6-session trial flow (§4) in the engine.

**Mockup review (2026-11-24), decisions for Phase 5:**
- **App-wide: the UI carries the meaning, not text.** Colour, chips and numbers instead of explanatory sentences, and no restating of design decisions on screen.
- **Block = the list layout:** one row per day, D1–D8. A missed day shows as a thin dashed "rest day" divider. A bike swap is an orange row with a "Swap · E" chip. Today is yellow.
  - Top of the screen: the run-miles card (actual + projected bar with 50%/80% ticks), then 4 tiles (rest days, clean cycles, hard sessions, bike ledger), then the next-phase preview strip at the bottom.
- **Warnings are visual.** When 80% becomes unreachable, the miles card turns coral and shows a "Max N% · Neutral" (or "Low dose") chip. A full or near-full bike ledger turns its tile orange. No banners or warning sentences.
- **Progress overview:** a row per exercise grouped by gym day (set-3 weight, sparkline, next milestone). An exercise in a trial gets only a "Trial n/6" chip. Then a one-line maxed / at-ceiling card and weekly run miles vs plan, with bike-swap weeks marked.
- **Exercise detail:** next milestone + best recent set 3; set-3 e1RM; sessions since the last step (n/8); a set-3 weight step chart; a set-3 reps vs T chart with hit-T points marked; recent sessions with catch-up markers. Trial status and the trial readout live here.
- **The trial is offered in the workout.** When you reach the stalled exercise, a one-tap "Try 2 hard sets?" appears. It is not on the Progress overview. The dismiss and mute rules are unchanged (§4).

**Phase 6: Check-in, status, settings.**
> Add `checkins`, `status_events`, `rehab_log` tables. Build the mood-face check-in plus two journal prompts and a history list; the Sick button and automatic-deload exit per §4; the optional rehab chips; Settings → Advanced with the cursor editor and session re-date/delete.

**Phase 6 prompt calls (2026-11-24, Ben may overrule):**
- Cursor editor is built but Save stays disabled until cursor cutover, because the PWA still owns the cursor. Session re-date/delete are live, since lifts are native-only.
- Sick/Travel write `plan_state.status` + `status_events` live now. The PWA doesn't read `status`, so this is safe. The 4b Travel toggle goes through the same path.
- The check-in leaves room for the 6b mantra picker but doesn't build it.

**Phase 6b: Mantras + home-screen widget.** *Gate: widget mockup (small + medium) reviewed with Ben first.*
> Add `mantras` table + Settings editor, mantra picked in the morning check-in (one tap from the seeded list) and shown on Today, and a WidgetKit home-screen widget (small/medium) showing mantra + today's plan from an App Group cache with a 7-day precomputed timeline. Reuse the existing widget extension target.

**Phase 6b result (2026-11-25): on `phase-6b-widget`, not merged** (305 engine tests, 38 new; migration 025 applied; checked on a simulator home screen in light, dark, Clear and Tinted). Report: `LiftNative/PHASE6B_REPORT.md`. Decisions from review:
- **A mantra is required to save a check-in,** because a new one can be written there. Text already in the list is reused (and turned back on if it was off).
- The mockup gate is closed: the Hybrid artboard is the spec (§5 item 6).
- **Wallpapers to fix so they match the widget.** `Lifting App/Claude outputs/lift-wallpaper-light.png` and `-dark.png` are flat `paper` (`#F3ECD8` / `#121A16`), and so is the widget, but iOS lays a glass sheen over every widget background and an app can't turn it off. Measured in the simulator (iOS 27): light `#F4EEDC`, nearly even; dark a gradient, `#303633` at the top to `#1E2522` at the bottom. To do:
  1. On Ben's phone, set the current wallpapers, add both widget sizes, and take a home-screen screenshot in light and in dark. Trust these over the simulator numbers.
  2. Sample the widget's background in each, top, middle and bottom, away from text and edges.
  3. Regenerate both PNGs (1320 × 2868, or the phone's own size) flat in the **middle** sample; about `#F4EEDC` and `#272E2A` if the phone agrees with the simulator. Overwrite the old files.
  4. Dark can't match everywhere, because the sheen is a gradient and a wallpaper under two widgets can't follow it. If the edges still show, lower the widget's own dark background (say `#0A0F0C`) so the sheen lands nearer `#121A16`, then resample. That is a new `DS` token used only by the widget; the app's `paper` stays as it is.
  5. Change wallpapers and not the light widget; light is already close.

**Phase 7: Health capture + Garmin.**
> Write daily HealthKit summaries to `health_daily`. Then build a Supabase edge function on a nightly cron that pulls Garmin Personal API health + activity summaries into `health_daily` and `runs`. First verify and report which fields are actually returned (especially HRV, stress, and post-run feel/perceived effort) before writing schema for them.

**Phase 8: Cutover.**
Run both apps in parallel for one full 8-day cycle and compare cursor and weights. Then freeze the PWA (read-only banner) and update CLAUDE.md and the rules files for the native codebase.

**Today and weekly miles (decided 2026-11-25; rehab removed 2026-12-25):**
- **Today:** an optional (unscheduled) lift drops below the run; a scheduled lift keeps the hero. The exercise list under the cards is replaced by a glance strip of the current cycle (D1–D8, dots + miles, today highlighted); tap → Block.
- **Rehab as its own session kind: built 2026-11-25, removed 2026-12-25.** The timed-hold countdown in the workout stays for a possible timed lift.
- **Weekly run miles target = phase cycle miles × 7/10** (the slowest on-budget pace, 8 cycle days in 10), replacing × 7/8. Phase 4: 22 → 15.4 mi/week. The current week is compared against the full target (being behind mid-week is expected). Per-cycle bars were rejected: a cycle can't fall below its own plan in a useful way.

## 7. Later (not in this build)
- **Health signal review:** about 90 days after Phase 7, check which captured metrics actually track lifting progress, run tolerance, and flags, and which are noise. Schedule it when Phase 7 ships.
- **Post-phase-7 run plan:** a structured-workout plan within the 8+2 flexibility, sourced from Garmin Coach or a curated knowledge base. The app only needs a new `plan_id` plus `structure` JSON.

## 8. Decisions log (2026-11-20)
- Rehab removed from the app, not replaced; phase 7 pre-run activation dropped; data kept (2026-12-25).
- Non-run cycle days auto-complete.
- Sick button only, open-ended. Injured not built. Deload stays automatic (flagged run) and is not user-facing as a button.
- Progression = set-3 target T per exercise (Epley-derived, capped at goal+5), no RIR. Pause rule as in §4.
- Winter Protocol written (2026-11-20). Engine rules folded into §4a (2026-11-22). No morning knee-pain input; ledger gates on flags. Run sequence stays fixed with a guarded adjacent swap only. Bike swaps are a sanctioned, budgeted substitute (distinct from the retired tennis-as-run).
- No interim changes to the PWA (2026-11-22). All effort goes to the native app; until Phase 4b, winter rules are followed manually from the Winter Protocol.
- Mantra of the day is picked by Ben in the morning check-in (not auto-rotated). Widget shows mantra + today's plan (2026-11-22). A pick is required; a new one can be written in the check-in (2026-11-25).
- Knee tracking deliberately left out to keep the app uncluttered. If the knee trajectory reverses, that triggers a design conversation, not an automatic feature.
