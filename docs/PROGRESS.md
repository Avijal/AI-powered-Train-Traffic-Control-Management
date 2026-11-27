# Progress

## Phase 1 - Scaffold and network model (done)
Verified: backend 26 pytest tests pass, ruff clean; frontend vitest 1 pass, eslint clean, `npm run build` OK.
Delivered:
- Backend project (`pyproject.toml`, ruff + pytest config), `.gitignore`, `.env.example`, `start_all.bat`
- Network model: `Station`, `Segment`, `Block`, `Network` (networkx routing, single/double line resource keys)
- Fictional 15-station corridor (2 junctions, branch line, goods yard spur), 45 block sections
- Train types with priority, speed, halt and stopping rules
- pytest tests for both
- Frontend skeleton (Vite + React + TypeScript + Tailwind, one vitest smoke test)

## Phase 2a - Shared contract (done)
Verified: backend 37 pytest tests pass, ruff clean; frontend 4 vitest tests pass, eslint clean, build OK.
Delivered:
- `backend/app/models/schemas.py`: Pydantic models (TrainState, BlockOccupancy, Disruption, Conflict, Action, Recommendation, KPI, StateSnapshot, plus NetworkInfo for GET /network). Strict: unknown fields rejected.
- `backend/app/optimizer/strategy.py`: abstract `Strategy.decide(state, conflicts) -> list[Action]`, no implementations.
- `docs/API.md`: REST endpoints and WebSocket envelope with example JSON.
- `frontend/src/api/types.ts` (TypeScript mirror) and `frontend/src/mocks/snapshot.json` (+ `index.ts`).
- Tests: mock JSON validated against the Pydantic models (block ids and offsets checked against the real corridor), cross-references, validators, abstract Strategy; frontend mock sanity test.
- New dependency: `pydantic` (the contract). Frontend helpers go in `src/utils/`, not `lib/`.

Contract decisions to confirm: positions are "block + offset in travel direction" or "at station"; `blocks` in a snapshot lists only occupied/closed blocks; actions are HOLD (at a station, N minutes) and PRECEDENCE (one train yields to another at a station).

## Phase 2b - Simulation engine (done)
Verified: backend 65 pytest tests pass, ruff clean; frontend checks unchanged and green.
Delivered (`backend/app/simulation/`):
- `timetable.py`: 25 trains per sim-day (4 premium, 7 express, 8 passenger, 6 freight) from route templates with seeded departure jitter, 10-min spacing per origin, stopping patterns from the existing stopping rules, 5% running-time margin.
- `blocks.py`: `BlockTracker` using `Block.resource_key`, plus a single-line segment rule (no opposing trains in one station-to-station segment; without it two trains entering from both ends deadlock).
- `runtime.py` + `engine.py`: 1 tick = 1 sim-minute; trains drive through blocks at min(limit, type speed), wait at block end or station if the next resource is taken, halt per type, never leave before the timetable; first-come-first-served order for contested resources.
- Delay tracking: last measured delay, growing automatically while a train is overdue/blocked.
- Actions: `apply_action` accepts HOLD and PRECEDENCE, validated immediately, effective on the next tick (precedence gives up after 60 min as a safety net).
- `snapshot()` returns a valid `StateSnapshot` every tick (conflicts, recommendations, disruptions empty; kpis are simple live values; predicted times = scheduled + current delay until the ML model exists).
- `scripts/run_sim.py` (headless one-day summary); tests for timetable, block tracker and engine.

Simplifications to mention in the viva: trains are points (no length); no platform limits (platform conflicts are for the conflict detector); no acceleration; no overtaking inside a block section, only at stations; no disruptions yet.
Observed (seed 42): all 25 trains finish; average delay 5.0 min (early trains count as 0), worst case an express stuck behind slow freight (~28 min) - the kind of conflict the optimizer should reduce.

## Phase 3a - Disruptions and scenarios (done)
Verified: backend 90 pytest tests pass, ruff clean; frontend 4 tests, eslint and build green.
Delivered (`backend/app/simulation/`):
- `disruptions.py`: disruption rules and the seeded generator. Fog / weather slowdown scale speed on target blocks; signal failure is slow (factor > 0) or unusable (factor 0); block closure / maintenance are factor 0; late departure holds a train at its origin for N minutes. Station codes as targets affect the blocks touching that station; empty targets mean the whole network.
- Intensity levels (weather / signal / late / closure per day): low 1/1/2/0, medium 1/2/4/1, high 2/3/7/2. Durations are capped (fog, weather, signal <= 120 min; closures <= 90 min; late 10-60 min), so every train can still finish.
- `month` is a parameter (generator and `Scenario`): fog is chosen 90% of the time in Nov-Feb and 10% otherwise; the snapshot date follows the month. The data generator can vary it.
- `scenario.py`: `Scenario(seed, intensity, month, manual_disruptions).build(network)` gives a reproducible engine. Manual ones are numbered m-001, m-002, ...
- Engine: `add_disruption`, `add_manual_disruption`, `inject_disruption(kind, duration_min, target_ids, speed_factor)` (for the dashboard inject button), `disruptions` property. Snapshots list only the active disruptions and show closed blocks (`closed: true`).
- No special-casing: disruptions only change block speed and block entry; delay spreads to other trains through the existing block rules.
- `scripts/run_sim.py --seed 42 --intensity medium --month 1`.
- Bug caught by an older test during this phase: block rows must be one per claim (a double line can hold two trains, one per direction), not one per block id.

Observed average delay (early trains count as 0), seed 42: none 5.0, low 6.9, medium 11.0, high 17.4 min; seed 7: 4.8, 7.8, 11.0, 22.3. All 25 trains finish at every level.
Design notes: a closure blocks entry only (a train already inside crawls out at 30% speed); a late-departure disruption's window is the scheduled departure plus N minutes.

## Phase 3b - REST + WebSocket API (done)
Verified: backend 121 pytest tests pass, ruff clean; frontend 4 tests, eslint and build green; also run against a real uvicorn server (REST calls, a WebSocket stream of 8 valid snapshots at 20 ticks/s, a live disruption injection, clean disconnect).
Delivered (`backend/app/api/`, `backend/app/config.py`):
- `main.py`: FastAPI app factory, CORS for `http://localhost:5173` (and `127.0.0.1:5173`), lifespan that owns the runner. `config.py` reads host/port/seed/origin from the environment or the repo `.env`.
- `runner.py`: one active engine driven by a background asyncio task; start, pause, reset (seed, intensity, month), speed 0.5-20 ticks/s; stops itself when the day ends. Everything runs on the event loop, so the engine needs no locks. Viewers get JSON snapshots through small queues (a slow viewer loses its oldest frames).
- `routes.py`: `/health`, `/network`, `/state`, `/scenario` (new, read-only info), `/scenario/start|pause|reset|speed`, `/actions`, `/disruptions`, `/kpis`. `ws.py`: `/ws/state` (hello, current snapshot at once, then one per tick; many clients; cleanup on disconnect).
- Scripts: `scripts/run_backend.ps1`, `start_all.bat` now starts uvicorn via `python -m uvicorn`; README has the run steps.
- New dependencies: `fastapi`, `uvicorn`, `websockets` (runtime), `httpx` (tests only).
- Tests: `test_api.py` (happy paths, bad input, WebSocket, pause, reset determinism, speed, injection, CORS) and `test_config.py`.

Decisions to confirm (contract additions, existing schemas unchanged):
- `POST /actions` accepts two forms: a manual `action` (hold/precedence, applied next tick) and the `recommendation_id` + `decision` form from the original doc. Recommendations do not exist yet, so the second form always returns 404.
- `GET /kpis` returns only `no_control` (the full day run headless, cached) because the other strategies are not built. `KpiReport` in `types.ts` is now `Partial<Record<...>>`.
- `strategy` other than `no_control` in `/scenario/start` returns 400 "not implemented yet" instead of pretending.
- Speed range is 0.5-20 ticks per second (the old doc said 0.5-60).
- `POST /scenario/start` with a different `seed` rebuilds the scenario; `GET /scenario` and `ScenarioInfo` are new (the UI needs seed/intensity/month/speed, which snapshots do not carry).
- Finding: Starlette's TestClient cancels a WebSocket handler during its cleanup; an `await` inside the handler's `finally` made about 1 in 150 runs fail. The cleanup is now synchronous (unsubscribe first), 0 failures in 600 runs.

## Phase 4a - Synthetic data generator (done)
Verified: backend 152 pytest tests pass (all earlier tests unchanged), ruff clean; frontend untouched. Full 180-day run done.
Delivered:
- `backend/app/ml/features.py`: `build_features(snapshot, train, network, last_arrival_delay)` is the ONE feature function (training and live). 24 feature columns, 3 targets. `SimulationRunner.live_features()` uses it for live prediction later.
- `backend/app/ml/datagen.py`: `plan_days` (date, seed, intensity per day: none 35% / low 35% / medium 20% / high 10%), `generate_day`, `generate_dataset` (optional process pool), CSV and SQLite writers, sample picker.
- `backend/app/simulation/realism.py` + `Scenario(start_date=..., realism=...)`: optional extra dwell time (rush hour, day of week). Both default to off/none, so earlier runs are unchanged (a test checks `Scenario` with no extras equals the old engine).
- Engine hooks (no change when unused): `on_departure` callback, `dwell_extra`, `plans`, `last_arrival_delay()`.
- Small bug fixed: a train rolling through a station was shown with speed 0 for one minute in snapshots (display only, movement unaffected); it matters now because speed is a feature.
- `scripts/generate_data.py` (days, seed, start date, output, `--sqlite`, sample, progress, run time), `docs/DATA.md`, 500-row sample in `data/sample/`.
- Tests: `test_features.py` (columns, values, congestion, single line, disruption flags, no future information, live path), `test_datagen.py` (determinism incl. parallel workers, day mix, columns, no missing required values, sane targets, one row per departure, shared builder, generated row == live features, realism, 3-day end to end to CSV and SQLite).

Result (seed 42, 180 days, 2025-10-01 to 2026-03-29): 37,440 rows x 36 columns, 5.6 MB CSV (+5.7 MB SQLite), 19 seconds. `target_delay_1` mean 6.75 min, std 17.5, 30.7% of rows above 5 min. Fog days: Nov 19, Dec 14, Jan 21, Feb 18, Oct 3, Mar 3.
Important for the ML phase: predicting "same delay as now" already gives MAE 1.25 (next station), 3.05 and 4.82 for stations 2 and 3, versus 12-14 for predicting the mean. Models must be compared against this persistence baseline.
Generation speed: ~0.1 s per simulated day, no bottleneck to fix (a snapshot is built only in minutes that have a departure).

## Phase 4b - Delay prediction model (done)
Verified: backend 176 pytest tests pass (152 earlier unchanged + 24 new), ruff clean; frontend 4 tests, eslint and build green. Training run twice gives a byte-identical model file.
Delivered:
- `backend/app/ml/`: `dataset.py` (CSV loading, split by DAY 70/15/15, numeric feature matrix), `baselines.py` (mean, Ridge, persistence), `model.py` (LightGBM, one booster per horizon, predicts the change from `delay_now`, saved as JSON), `evaluate.py` (MAE, RMSE, late-or-not precision/recall, breakdowns), `explain.py` (SHAP TreeExplainer, top factors in minutes), `predict.py` (`DelayPredictor`, persistence fallback), `plots.py`.
- `scripts/train_model.py`: trains, evaluates, saves `models/delay_model.json` (git-ignored) and metrics + 4 plots in `docs/results/`.
- Live wiring: `SimulationRunner.snapshot()` sets `next_stations[].predicted_min` from the model (stations after the 3rd reuse the 3rd prediction; never earlier than the current tick). Config: `USE_ML_MODEL` (default on) and `DELAY_MODEL_PATH` in `.env`; plain `Settings()` stays model-free so older tests do not depend on the file. Missing, broken or switched-off model = persistence, which is exactly the old placeholder, plus a log warning. Explainers are built at start-up (about 2 s) so a request takes about 10 ms.
- New endpoint `GET /trains/{train_id}/explanation?horizon=&top=` (docs/API.md, `TrainExplanation` in `frontend/src/api/types.ts`). Existing schemas and responses unchanged.
- `docs/RESULTS.md`: numbers, honest caveats, viva explanation.
- New dependencies (justified by the stack in CLAUDE.md): numpy, pandas, scikit-learn, lightgbm, shap, matplotlib (matplotlib is new: for the PNG plots).

Result (seed 42, test = 2026-03-02 to 03-29): MAE at stations 1/2/3: mean 12.4/13.0/13.7, Ridge 0.79/2.67/4.46, persistence 1.25/3.12/4.97, LightGBM 0.33/1.78/3.13. LightGBM wins on MAE everywhere; with a disruption ahead and on really-late trains it still has large errors and Ridge has a slightly lower RMSE in some cuts.
Decisions to confirm: target = change from current delay (not the raw delay); Huber loss chosen on validation; the test block is late March, which has almost no fog (caveat in RESULTS.md); `GET /model` status endpoint not added (the source is in the explanation response and the log).

## Phase 5a - Conflict detection, baseline strategies, KPIs (done)
Verified: backend 244 pytest tests pass (176 earlier + 68 new; one old assertion adjusted, see Decisions), ruff clean on `app` and `tests`; frontend 4 vitest tests pass, eslint clean, `npm run build` OK.
Delivered (`backend/app/optimizer/`):
- `conflicts.py`: `ConflictDetector(network, lookahead_min=60)`. Per train it builds a timeline of block entries/exits from the predicted station arrivals in the snapshot (ML prediction, or persistence), then flags overlaps: `single_line_meeting`, `overtaking`, `block`. Severity = predicted wait x highest priority. One conflict per pair of trains, stable id `c-<a>-<b>`. Platform conflicts are not produced (the simulator has no platform limit).
- `no_control.py`, `fcfs.py`, `priority.py` (+ shared `resolve.py`): `Strategy` implementations. FCFS holds the later train for the predicted wait; priority makes the lower-priority train yield (precedence), and only when the order would otherwise be wrong. Act only when the yielding train is about to leave its station (10 min), never for a far-away winner (15 min cap), once per conflict. `Strategy.propose()` (new, default wraps `decide`) also returns the conflict ids and the saved minutes.
- `kpi.py`: `RunKpis` (avg delay with early = 0, punctuality <= 5 min, throughput, priority-weighted delay, conflicts detected, actions applied, real blocking events) and conversion to the shared `KPI`.
- `closed_loop.py`: `run_closed_loop(scenario, strategy, network, predictor=None)`; `registry.py` (`make_strategy`, `IMPLEMENTED_STRATEGIES`).
- `validation.py` + `scripts/validate_detector.py`: recall/precision against the simulator; `scripts/compare_strategies.py`: KPI table per strategy.
- Engine: `wait_events` log (every time a train was refused a block, with all blocking trains). Bookkeeping only, behaviour unchanged (all older tests pass).
- API: `POST /scenario/start` accepts `fcfs` / `priority`; snapshots carry `conflicts` and `recommendations`; `POST /actions` with `apply` / `ignore` / `undo` works; `GET /kpis` now has the three strategies; new `GET /kpis/detail`. Existing schemas unchanged. `docs/API.md` and `types.ts` updated.
- `ml/model.py`: predicts from a plain array instead of a DataFrame (same numbers, about 15% faster; the closed loop calls it every tick).
- Tests: toy snapshots for every conflict kind, no false alarms, strategy outputs, KPI maths, same-day fairness, determinism, a high-intensity day under every strategy, recommendation flow through the API, scoring maths of the validation.

Results (details and caveats in `docs/RESULTS.md` section 2):
- Mean of 8 seeds, persistence: priority rule lowers average delay by 13% / 9% / 5% (low / medium / high intensity) and priority-weighted delay by 19% / 13% / 8%. FCFS is within +-2% of no control (the simulator already serves trains in order of arrival).
- Detector vs the simulator (15 scenarios, ML model): recall 98-100%; precision 90% at a 15 min look-ahead down to 58-79% at 60 min. The ML model makes the flags flicker more than persistence.

Decisions to confirm:
- Live runs only RECOMMEND; the controller applies each recommendation (`POST /actions`). The headless comparison applies all of them. An auto-apply switch for the demo is a small addition if you want it.
- `conflicts_avoided` (existing KPI field) = fewer real waits than no control. `prediction_mae/rmse` stay null in `/kpis`.
- `/kpis` first call: about 6 s without the ML model, about a minute with it (3 full days with a model prediction every tick); cached afterwards. The runs share one thread pool so the live simulation can stutter while it runs.
- The detector validation counts a flag as correct if it names the same two trains and segment and is within 10 min of the real wait. Changing that tolerance changes the numbers.
- One existing test assertion changed: `test_missing_model_falls_back_to_persistence_and_says_so` compared a whole snapshot with the raw one; snapshots now also carry conflicts, so it compares the trains. Two API tests changed because `fcfs` is now implemented (`/kpis` keys; the "not implemented" example is `ai_optimizer`).

## Phase 5b - CP-SAT optimizer, background KPIs, benchmark (done)
Verified: backend 311 pytest tests pass (244 earlier + 67 new/changed), ruff clean on `app` and `tests`; frontend 4 vitest tests, eslint and build green. Branch `feature/phase5b-cpsat` (Phase 4b and 5a were committed first).
Delivered:
- `backend/app/optimizer/cpsat/`: `problem.py` (turns the detector's predicted timelines into small independent problems: trains, hops, track visits, "who is first" groups), `solver.py` (the CP-SAT model: hold and wait minutes per train and hop, one yes/no per group; objective = priority-weighted final delay + action and hold penalties), `strategy.py` (`CpSatStrategy`: components -> solve -> PRECEDENCE or HOLD with a human-readable reason and the saving; priority-rule fallback). Stateless, deterministic (1 worker, fixed seed, deterministic-time limit). No information beyond what the other strategies get.
- Strategy renamed `ai_optimizer` -> `cpsat` everywhere (schemas, types.ts, mock snapshot, docs, tests). `registry.py`, `POST /scenario/start`, `GET /kpis`, `compare_strategies.py` include it.
- Background KPIs: `api/kpi_jobs.py` (spawn-based process pool, one task per strategy, spawn-safe top-level worker), runner starts the job at start-up and after every reset (`PRECOMPUTE_KPIS`, default on; plain `Settings()` off), `GET /kpis` and `/kpis/detail` answer `202` + `Retry-After: 2` + `KpiProgress` while computing, `503` if a worker crashed, the `200` body is unchanged. `docs/API.md` and `types.ts` (`KpiProgress`) updated.
- `scripts/run_benchmark.py` (20 seeds x low/medium/high x 4 strategies; `--no-model` quick mode; CSV, markdown, paired comparison with bootstrap intervals, 5 charts). Results and honest verdict in `docs/RESULTS.md` section 3; files `docs/results/benchmark*`.
- New dependency: `ortools` (installed in the venv, listed in `pyproject.toml`).
- Tests: `test_cpsat.py` (brute-force optimality on 26 random tiny problems + hand-built cases, constraints and hold caps, forced fallback (UNKNOWN / INFEASIBLE / exception), determinism, same-day fairness, no extra information, no stacked holds, tie-break regression), the existing closed-loop tests now run for `cpsat` too (fairness, determinism, high-intensity day finishes with all 25 trains), API tests for the 202/200 flow through the real process pool, precompute on reset, crashed worker -> 503.

Result (20 seeds, ML model): CP-SAT beats the priority rule on average delay by 0.41 / 0.68 / 0.48 min (low / medium / high, intervals exclude 0) and on weighted delay at low and medium; at high intensity weighted delay and punctuality are not different. Without the ML model it is no better than the priority rule. Modest gain (2-5%), see RESULTS.md section 3.

Decisions / things to know:
- Solver speed: `linearization_level=2` made proofs of optimality about 60x faster (worst solve 0.23 s, all OPTIMAL); the first benchmark run (before it) had 114 non-optimal plans from the 2 s wall limit, which is why the final numbers come from a re-run.
- Stateless v1: the strategy proposes the same action again on the next tick; the closed loop / runner guards (once per conflict, once per train and station) keep holds from stacking. A stateful variant (remember issued actions) is the obvious next step if wanted.
- `expected_delay_saved_min` for cpsat is plain delay minutes; the weighted figure is in the reason. The saving is the optimizer's estimate (about 1.4x too high on average, see RESULTS.md).
- Penalty values tuned on seeds 101-110 (persistence), documented in RESULTS.md; benchmark seeds 1-20 were never used for tuning.

## Phase 6a - Frontend slice 1: live network view (done)
Verified: frontend 69 vitest tests pass, eslint and tsc clean, `npm run build` OK. Backend and schemas untouched. Also run in a real browser (headless Chrome) against a live backend: Start/Pause, strategy switch, injected fog / closure / signal failure, Apply, Ignore + Undo, train drawer with the SHAP explanation; no console warnings or errors; requestAnimationFrame ran at the display rate and a marker changed position on 204 of 217 frames at 20 ticks/s.
Delivered (`frontend/src/`):
- `api/`: typed REST client (`client.ts`, `ApiError` with the backend's `detail`), WebSocket client with reconnect and 1 s -> 15 s exponential backoff (`socket.ts`), `bootstrap.ts` (wires both into the store), `config.ts` (`VITE_API_URL`, default `http://localhost:8000`).
- `store/useRailStore.ts` (Zustand): snapshot + previous snapshot + measured snapshot interval, connection status, settings, selected train. `store/controls.ts`: start / pause / reset / speed / strategy / inject / apply-ignore-undo, each with a toast.
- Offline fallback: if the first connection attempt fails (or nothing happens for 4 s) the bundled mock snapshot and `mocks/network.json` are shown with an "Offline demo data" badge; a live snapshot replaces them automatically. If the connection drops after having been live, the last live frame stays and the badge says "reconnecting".
- `utils/`: `layout.ts` (map computed from `GET /network`: longest path = main line by km, other stations on branches that alternate below/above, blocks placed inside segments, train point incl. reverse direction and double-line rails), `interpolate.ts` (slide maths), `delay.ts` (colour buckets <= 5 / 15 / 30 min), `feed.ts`, `time.ts`, `trainTargets.ts`, `disruptions.ts`, `labels.ts`.
- `components/map/`: SVG map (tracks: single = one thick rail, double = two thin rails; occupied blocks highlighted, closed blocks hatched, signal failures dashed amber, drifting fog, pulsing conflict markers), `TrainsLayer` (markers moved by a requestAnimationFrame loop that writes SVG attributes, no React re-render per frame; slides from the current position to each new snapshot over the smoothed snapshot interval; glow, fading trail, shape per train type, hover tooltip, click = select).
- `components/`: header + connection badge, control bar (start/pause, speed 0.5-20, strategy incl. cpsat, seed / intensity / month + reset, inject-disruption dialog, clock + day progress), KPI strip, alerts feed (Framer Motion cards, severity chips, Apply / Ignore), train drawer (route with scheduled vs predicted clock times, "why late" bars from `/trains/{id}/explanation` with horizon tabs, falls back to the snapshot's `delay_factors` offline), disruption strip.
- shadcn/ui-style primitives (hand-written in `components/ui/`, Radix based; `components.json` points the shadcn CLI at `utils/cn.ts`), Sonner toasts, Inter + JetBrains Mono bundled via fontsource (no CDN).
- `prefers-reduced-motion`: no trails, glows, pulses or fog drift (fog and conflict rings stay as still marks); Framer Motion transforms are switched off with `MotionConfig reducedMotion="user"`. Markers still slide, because position is data, not decoration.
- Tests: delay buckets, interpolation maths, layout (real corridor and a made-up network, so it is not hard-coded), train points, store (fallback, live replace, reconnect), socket backoff and reconnect with a fake socket, feed building, App smoke tests.
- New dependencies: zustand, framer-motion, sonner, lucide-react, class-variance-authority, clsx, tailwind-merge, tailwindcss-animate, @radix-ui/{react-slot,react-select,react-slider,react-dropdown-menu,react-dialog}, @fontsource-variable/{inter,jetbrains-mono}, dev: @types/node.

Decisions to confirm:
- Apply cannot be undone by the backend (`POST /actions` undo is only for ignored items), so only Ignore has an undo toast; the Apply toast says it is final. A delayed "commit after 5 s" apply would give a real undo but holds back an operational decision.
- `cpsat` is in the strategy dropdown (the backend implements it). Changing strategy while running calls `POST /scenario/start` with the new strategy.
- Injection targets are whole sections (all blocks of a station pair) or the whole network (fog only); single-block targeting is not in the dialog.
- Offline demo shows the static mock frame; it does not simulate movement.
- Day progress is tick / 1440.
- D3 and Recharts are not used yet (nothing to chart in this slice); they arrive with the KPI comparison.

## Phase 6a.1 - Visual redesign of the dashboard (done)
Verified: frontend 105 vitest tests pass (69 + 36 new), eslint and tsc clean, `npm run build` OK. No backend changes. Also run in headless Chrome against a live backend at 1366x768 and 1920x1080 (idle; running with injected fog + signal failure and an open train drawer; zoomed; panels toggled): 0 console errors or warnings, load-time layout shift 0.00 to 0.01, about 130 fps average with 25 trains moving (worst frame 28 ms), no CSS animations running under `prefers-reduced-motion`. Screenshots: `docs/screenshots/`.
Delivered (`frontend/src/`):
- Layout: the map is the hero. One glass top bar holds brand, Start / Pause / Reset, speed, strategy, a Scenario popover (seed, month, intensity), Inject, the simulation clock (with a sun / moon icon), the "Synthetic data" chip and the connection badge. KPIs and active disruptions float over the map's top edge as glass chips. Alerts (left) and the train drawer (right) are slim collapsible panels (`SidePanel.tsx`) that shrink to a rail with a badge; open / closed state is remembered in localStorage (`store/useUiStore.ts`); keys: `[` alerts, `]` train panel, `Esc` closes the train. The alerts panel starts collapsed below 1600 px width.
- Map: wheel zoom about the cursor, drag to pan, double ease (`utils/camera.ts`: `CameraController`, pure maths, tested), zoom buttons, fit-to-screen (`0` / `F`), `+` / `-` keys, minimap with the viewport box (click or drag to move). The camera writes one transform attribute; markers, strokes and labels are sized in screen px through a CSS variable (`--ms`), so nothing re-renders per frame and things stay readable at any zoom.
- Declutter: three detail levels (`utils/labelPlacement.ts`): major stations and junctions only at the default zoom, size-2 stations from 150%, the rest from 240%. Labels sit on the side away from branches, alternate above / below, never overlap (checked in screen space) and have a dark halo.
- Layout spacing: `computeLayoutForAspect` stretches the vertical lane gap to the shape of the window so the corridor fills the canvas (bucketed, taken from the window, not the element, so opening a panel never re-lays-out the map). Thicker tracks with a dark casing, bigger markers.
- Depth: layered dark surfaces, map grid, vignette, glass panels with fine borders, one cool accent, amber warnings, red critical. Day / night wash on the map driven by the simulation clock (`utils/daylight.ts`).
- Motion: dashes flowing along occupied blocks in the train's direction, trains fade in, hover lift, pulsing ring on the selected train, KPI numbers count to new values (`AnimatedNumber.tsx`), Framer Motion panel and card transitions, staggered first-load sequence. Reduced motion: no flow, pulses, fog drift or trails; the camera jumps instead of gliding; Framer transforms are off.
- Typography: Inter and JetBrains Mono from npm (already self-hosted, no CDN), a named type scale (`micro / caption / body / title / display` in `tailwind.config.ts`), tabular numerals for all numbers and ids, lucide icons throughout.
- New dependency: `@radix-ui/react-popover` (the Scenario popover).

Bugs found while checking in the browser and fixed:
- The header wrapped to two rows while loading at 1366 px (layout shift of 0.7). Fixed with a fixed-width connection badge, a clock placeholder of the final size, no divider elements and an icon-only Scenario button below 1536 px. The header now stays one row down to 1280 px.
- `cn()` (tailwind-merge) did not know the custom font sizes and silently dropped `text-body` next to a text colour. `utils/cn.ts` now declares them (test added).
- The train drawer asked the backend for an explanation of a train that had left the line (after Reset), producing a 400 in the console. It now asks only when the train is on the line and has enough stations ahead.

Existing tests changed (markup changed, behaviour the same): `App.test.tsx` opens the alerts panel in `beforeEach` (jsdom is narrow, so it would start collapsed); the drawer is now `complementary` instead of `dialog` (it is a side panel, not a modal); the map SVG is found by label because it stays hidden until it has a size; only major stations are labelled at the default zoom, so the test checks those labels and a marker for every station. Four new App tests cover the panels and shortcuts.

Known limits:
- At 1366 px with both panels open the map is about 690 px wide; the corridor stays readable but small. Collapse a panel (`[` or `]`) for more room.
- The corridor layout is chosen once per window shape; resizing the window across a bucket re-lays-out the map and the trains jump to their places.
- Below 1280 px the header wraps to two rows (stable, no shift).
- Headless Chrome on this machine reports `prefers-reduced-motion: reduce` by default (Framer Motion prints a dev-mode notice about it); the screenshots were taken with the preference set to "no preference", and a separate run checked the reduced mode.

## Phase 6b - Frontend slice 2: time-distance graph, strategy comparison, replay, demo, command palette (done)
Verified: frontend 209 vitest tests pass (105 earlier, unchanged + 104 new), eslint and tsc clean, `npm run build` OK; backend 318 pytest tests pass (311 earlier, unchanged + 7 new), ruff clean on `app` and `tests`. Run in headless Chrome against a live backend at 1366x768 and 1920x1080 (guided demo from start to Apply, all three tabs, palette, help, replay, a Compare tab computing from scratch): 0 console errors or warnings; on the time-distance tab at 20 ticks/s: 60 fps, worst frame 17 ms, no long tasks. Screenshots: `docs/screenshots/slice2-*.png`. Phase 5b and 6a.1 were committed first as one commit, as agreed.
Delivered:
- **Backend (one read-only endpoint):** `GET /benchmark/summary?variant=ml|persistence` (`api/benchmark.py`, route in `routes.py`, `Settings.results_dir`) serves `docs/results/benchmark*_summary.csv` as mean and SD per intensity and strategy; `404` with "Run scripts/run_benchmark.py" if the file is missing, `500` if it is unreadable. `docs/API.md` section added. Existing schemas unchanged. 7 tests in `tests/test_benchmark_api.py` (real file, persistence variant, bad variant, parsing, missing, malformed, empty).
- **Tabs:** Map | Time-distance | Compare (keys 1 / 2 / 3, ARIA tab list with arrow keys). Header, control bar, alerts panel, KPI strip and train panel stay; the map stays mounted (hidden) so its zoom and the connection survive. Chart views are lazy-loaded (D3 and Recharts only when first opened).
- **Time-distance graph** (`components/timedistance/`, `utils/timeDistance.ts`, `store/useHistoryStore.ts`): distance on the vertical axis (main line in real km; branch and spur stations on offset lanes in a tinted band under it, with a legend note), clock time across. Planned = thin and faded, actual = bold, predicted = dashed (future only), a "now" line, conflicts and closed blocks / fog as shaded areas, zoom (wheel and buttons), pan (drag), hover tooltip, click selects the train (same selection as the map and the drawer), colour by type or by delay. D3 owns the SVG and updates a fixed set of paths per snapshot; React does not re-render per tick. Label "actual path recorded since page load": the backend sends only the present moment, so the history is recorded in the browser (reload = earlier part lost; the planned timetable is rebuilt from the schedule).
- **Compare tab** (`components/compare/`): caveat panel first (synthetic data, simulation only, the CP-SAT vs priority-rule gains quoted from RESULTS.md section 3, "saves X min" is a prediction that overstates by about 1.4x); live KPIs of all four strategies from `GET /kpis` with the 202 polling in `utils/kpiPolling.ts` (waits by `Retry-After` clamped to 1-10 s, progress bar and names of finished strategies, error state with a retry button, gives up with a message after 7 minutes, restarts when the run restarts, never a frozen screen); the 20-seed benchmark as five bar charts (Recharts) with error bars you can switch between ± 1 SD and the 95% interval of the mean (t-distribution from SD and n, labelled), plus a table (mean ± SD, interval underneath, best value per intensity highlighted, ties and action counts not highlighted); toggle between the ML-model headline and the persistence secondary result. The paired bootstrap intervals stay out of the endpoint, as agreed.
- **Replay same day:** reset with the backend's own seed, intensity and month, then run a different strategy. The previous run's KPI trace is kept, and a banner shows average delay of the earlier run at the same time of day next to the current one.
- **Command palette (Ctrl+K), shortcuts, help dialog (?):** start / pause, reset, switch strategy, replay with a strategy, inject a disruption, switch tab, panels, guided demo, help. Disabled commands are shown dimmed with a reason. Keys: 1 / 2 / 3, Space (not while a button has focus), ? , Ctrl+K; existing `[`, `]`, Esc and map keys unchanged (the map keys now act only on the Map tab). Skeleton loaders, empty and error states for the graph, KPIs and benchmark; focus rings and ARIA roles on everything new.
- **Guided demo:** see below.
- New dependencies: `d3`, `recharts`, `@types/d3`.

### Demo seed and why
Seed **222**, month **1** (January), intensity **medium**, strategy **cpsat**, shown at 10 ticks/s (4 ticks/s after the first conflict). Found by running seeds 201-232 (January, medium, ML model, all with the full closed loop) under no control, priority and CP-SAT, then keeping seeds with fog, a single-line meeting and a recommendation, ranked by the weighted-delay gain over no control. Seed 222: fog from minute 32 (before any conflict), first single-line meeting flagged at minute 171, first recommendation around minute 306. Full-day KPIs (same day, every recommendation applied): no control 16.5 min average delay, 52% punctual, weighted delay 1200; priority 16.6, 52%; **CP-SAT 12.5, 60%, 869** (-24% average delay). It is also a day where the priority rule does not help, so it shows the optimizer's extra value.
**Honest note:** this is the best-looking of the 32 seeds scanned (the top 3 gains were 24-33%), chosen to show the mechanism clearly. It is not a typical day: the 20-seed benchmark says 2-5% over the priority rule. The caption text and the Compare tab say so. The captions follow events in the snapshots (fog, single-line conflict, recommendation, applied, day finished), not timers; the demo pauses when the first recommendation appears (and opens the alerts panel) so you can press Apply and Start. If the recommendation has disappeared by the time the pause lands (predictions flicker), the demo resumes by itself and waits for the next one.

Bugs found while checking in the browser and fixed:
- The first demo pause landed about 14 ticks after the recommendation appeared, by which time it had already gone ("No recommendation from the current strategy"). Fix: slow to 4 ticks/s after the first conflict and resume automatically if the pause finds no recommendation (tests added).
- The demo caption covered the time-distance legend and the Compare table; it now sits higher on those tabs and is hidden on Compare until the day is over.
- The alerts panel starts collapsed below 1600 px, so the recommendation was not visible at 1366 px; the demo now opens it.
Observed in this phase and fixed in Phase 7: when conflicts changed quickly (10 ticks/s) the alert cards (`AlertsFeed`, Framer `layout` animation) could overlap for a moment while they animated.

Decisions / things to know:
- The time-distance history is client-side only (see above). Distances on the branch lanes are measured along the branch, not main-line km.
- Live KPI cards and the Compare caveats use the full-day headless runs from `/kpis` (every recommendation applied). The live strip in the header is the interactive run, where the controller applies recommendations by hand, so the two differ until you apply everything.
- Mean ± SD, and the interval of the mean, are computed in the browser from the SD and the number of seeds in the summary file.
- The temporary inspection screenshots (`zz-inspect.png`, `slice2-*-zz-failure.png`) mentioned in the first version of this note are no longer in the repository.

## Phase 7 - Polish and delivery (done)
Verified: backend 318 pytest tests pass (unchanged), ruff clean on `app` and `tests`; frontend 212 vitest tests pass (209 + 3 new), eslint and tsc clean, `npm run build` OK. No new features. The same checks also passed inside a clean copy of the repository after a from-scratch setup with `scripts\dev_setup.ps1 -RunChecks` (venv, pip, npm, data, model, all checks, exit 0).
Delivered:
- **Alert cards no longer overlap** (`AlertsFeed.tsx`). Cause: Framer's transform-based `layout` animation plus margin spacing (`space-y`) and a transform on enter fought each other when cards entered, left or reordered. Now each row (`FeedRow`) animates only height and opacity, the gap is padding inside the row, and there is no `layout` prop (a first attempt with `layout="position"` still overlapped). Measured in headless Chrome on a high-intensity CP-SAT day at 20 ticks/s: before, cards overlapped in 840 of 3,140 animation frames (worst 314 px); after, 0 of 3,334 (up to 8 cards). Trade-off: a reorder now snaps instead of gliding. 3 new tests (`AlertsFeed.test.tsx`: gap is padding, severity order and no remount on reorder, removal).
- **README.md** rewritten as a front page: pitch, honest 20-seed results (including where CP-SAT does not win), screenshots, features, architecture, stack, from-scratch Windows setup, structure, limitations, future work.
- **docs/ARCHITECTURE.md** (4 Mermaid diagrams, components, design decisions), **docs/DEMO.md** (5-minute script, demo seed explained honestly, fallback plans), **docs/VIVA.md** (30 questions with the RESULTS.md numbers), **docs/LIMITATIONS.md**.
- **scripts/dev_setup.ps1**: finds Python 3.12 and Node 20+, creates the venv, installs backend and frontend, creates `.env`, generates data, trains the model; `-SkipData`, `-RunChecks`.
- **Housekeeping:** `.env.example` now lists only what the backend reads (BACKEND_HOST/PORT apply only to `python -m app.api.main`; the Vite app does not read the root file) and `frontend/.env.example` says so; `.gitignore` also ignores `.env.*`, `*.local`, build/test leftovers. No secrets in the repository; the zz-* screenshots are gone.

Fresh-setup findings (from the clean copy and the browser):
- Everything needed is in the repository; `data/` and `models/` regenerate with `generate_data.py` (about 34 s) and `train_model.py` (about 17 s).
- No backend: the page shows the bundled sample frame with "Offline demo data", no page errors. The Compare tab shows its caveat panel, but the live comparison and the benchmark need the backend ("Cannot reach the backend"); DEMO.md says so.
- Backend with no model file: logs a warning, falls back to persistence, runs and the explanation endpoint answers 503.
- Guided demo (clean copy, 1366x768): fog caption at about 4 s, conflict at about 17 s, recommendation at about 52 s where it pauses; Apply and Space resume work; 0 console errors or warnings. DEMO.md has the measured pacing.
- Not fixed, noted: `ruff check` on `scripts/` reports 35 findings (long lines, backslashes in docstrings). `scripts/` was never in the lint scope (README and `dev_setup.ps1` check `app tests`).
- The "BACKEND_PORT in .env" setting does not affect `start_all.bat` (ports are fixed at 8000 / 5173); documented, not changed.

Candidates for you to delete (I did not delete anything): `docs/screenshots` is 17 MB in 42 files; the 1366x768 duplicates (`1366x768-*.png` and `slice2-1366x768-*.png`) and the older first-slice shots are not used by the README. Nothing else stray was found (no debug files; `data/`, `models/`, `frontend/dist`, `.venv` and caches are git-ignored).

## Next
- Project delivered; remaining items are optional extras.
- Optional: stateful optimizer, auto-apply switch for the live demo (would make the demo story fully automatic)
- Optional: server-side per-train history so a page reload keeps the recorded path

## Decisions
- Name is RailMentes everywhere. No TanStack Query (Zustand + small typed fetch client).
- Roles: A = Shubham (sim + backend), B = Avijal (ML + optimizer), C = Ritik (frontend + DevOps).
