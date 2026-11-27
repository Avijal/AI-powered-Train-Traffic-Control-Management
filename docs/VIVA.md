# Viva preparation: 30 likely questions

Short, honest answers drawn from this project. Numbers are from [RESULTS.md](RESULTS.md); all of them come from
simulated, synthetic data. If an examiner pushes on a weak point, agreeing and explaining the limit is better than
defending it: the limits are written down in [LIMITATIONS.md](LIMITATIONS.md).

Key numbers to remember:
- Data: 180 simulated days, 37,440 rows, 24 input features, 3 targets (delay at the next 3 stations); split by day
  125 / 27 / 28 days (train / validation / test).
- Delay MAE at stations 1 / 2 / 3 (test): mean 12.40 / 13.00 / 13.65, Ridge 0.79 / 2.67 / 4.46, persistence
  1.25 / 3.12 / 4.97, **LightGBM 0.33 / 1.78 / 3.13**.
- Benchmark: 20 seeds x 3 intensities x 4 strategies. Average delay, low / medium / high: no control
  9.47 / 13.87 / 20.75; FCFS 9.31 / 14.29 / 21.04; priority 8.40 / 13.31 / 20.02; **CP-SAT 7.99 / 12.63 / 19.54**.
- CP-SAT minus priority (paired): -0.41 / -0.68 / -0.48 min; weighted delay -25 / -37 / -9 (the last one is not different from 0).

## The project and the data

**1. What is RailMentes in one sentence?**
A simulated railway corridor with a live controller dashboard where an AI layer predicts delays, detects conflicts up to an
hour ahead and recommends hold or precedence decisions, which we compare against simpler control strategies.

**2. Why is the data synthetic?**
Real train-running data is not public in a usable form, and a student project cannot get operational permission or
safety clearance. A simulator also gives something real data cannot: the same day replayed under different strategies,
which is exactly what a fair comparison needs. The cost is that nothing we measure is real-world performance, and we say so everywhere.

**3. How realistic is the simulation?**
Realistic enough that delays have causes: a slow train holds up the ones behind it, single lines force waiting,
closures stop traffic, fog slows a stretch. It is simplified in many ways: trains are points with no length, no platform
limits, no acceleration, the same 25 trains every day, a fictional 15-station network. Station names are Indian-style but
the network is invented.

**4. Why does the data generator reuse the simulator?**
So that delay propagation comes from the rules of the simulation, not from a formula we wrote, and so that training data and
live runs follow the same rules. The downside is that a model tested on the same simulator has partly learned the simulator.

**5. How was the data split, and why by day?**
Chronologically by day: the first 125 days train, the next 27 are used to stop training and choose the loss, the last 28 are the
test and were touched once. Rows from one day share weather and traffic, so a random row split would leak information
between train and test and flatter the model.

## The delay model

**6. What does the model predict?**
For a train on the line, its arrival delay at each of the next three stations (one LightGBM model per horizon). It is retrained
offline, loaded at start-up and called every tick for every train.

**7. What features does it use?**
24 inputs known at that instant: train type and priority, speed, hour, day of week, month, current delay, last arrival delay,
scheduled time and distance to the next stations, trains and opposing trains in the next blocks, single-line blocks ahead,
whether fog, signal failure, closure or slowdown is ahead, and the slowest speed factor ahead. No future information (a test checks it).

**8. What did the model actually learn?**
Mostly: start from the current delay, then correct it. The SHAP importance is led by the train type, whether the next station is a
halt, the hour of day, the slowest speed factor ahead and the number of trains ahead. For example: freight usually gains time (the
timetable has a 5 percent margin), a train that will halt loses time, a train entering a fog stretch falls behind. Part of that is the
simulator's own rules, not a law of real railways.

**9. Why LightGBM and not deep learning or something else?**
The data is a table of 24 columns and 37k rows: gradient-boosted trees are the standard strong choice there, train in seconds,
handle mixed features without scaling, and work with SHAP's TreeExplainer for exact explanations. A neural network would need more
data, more tuning and would be harder to explain in a viva.

**10. Why does the model predict the change from the current delay?**
Persistence ("it stays as late as now") is already very strong, with MAE 1.25 min at the next station. Predicting the change lets
the model start from that answer and learn only a correction, which is easier and avoids doing worse than the baseline.

**11. How good is it, honestly?**
It beats persistence on MAE at every horizon: 0.33 vs 1.25 (next station), 1.78 vs 3.12, 3.13 vs 4.97 (74, 43 and 37 percent lower
error). But a plain Ridge regression is close (0.79 / 2.67 / 4.46) and has a slightly lower RMSE for some groups (trains that are really
late, disruption ahead). With a disruption ahead the error is still 4.8 to 8.7 minutes. It does not remove large misses.

**12. What are the weaknesses of the evaluation?**
Synthetic data from the same simulator; test days in late March with almost no fog (0.3 percent of rows have fog ahead), so the
disruption results rest on 156 rows; the same 25-train timetable in train and test; one data seed and one model seed, no confidence
intervals on the model metrics.

**13. How do you explain a prediction?**
SHAP: for one train and one upcoming station it gives, in minutes, how much each factor added to or removed from the
train's current delay (for example fog ahead +3.9 min). The numbers add up to the prediction. The dashboard shows them as "Why late?".

**14. What happens if the model file is missing?**
The backend logs a warning and falls back to persistence (scheduled time plus current delay), which is how the system worked before
the model existed. The rest of the system works unchanged; `scripts/train_model.py` recreates the model in about 15 seconds.

## Conflicts and the optimizer

**15. How are conflicts detected?**
For each train the detector builds a timeline of which blocks it will occupy and when, using the predicted arrival times, over the
next 60 minutes. Two trains on the same track at overlapping times is a conflict: a single-line meeting, an overtaking (a faster train
catching a slower one where nobody can pass) or a block conflict. Severity is predicted wait times the highest priority involved.

**16. How accurate is the detector?**
Against the simulator's own log of real waits: 98 to 100 percent of real waits were flagged at least 5 minutes ahead. Precision is lower: 70 to
90 percent at a 15-minute look-ahead, 58 to 79 percent at 60 minutes, because small errors in predicted times decide whether two trains
really overlap. The ML model makes the flags flicker more than persistence does.

**17. What are the four strategies?**
No control (do nothing), first-come-first-served (the train that reaches the contested track first goes, the other is held),
a priority rule (the more important train goes first, the other yields at a station) and the CP-SAT optimizer. All implement the same
interface, so the comparison runs the same code and the same seeded day for each.

**18. How does CP-SAT work in your project?**
CP-SAT is Google OR-Tools' constraint solver. We take only the trains that the detector says conflict, and write for each train how many
minutes it is held at each station and, for each pair, who goes first. Constraints: one train per block, no head-on trains on a single
line, 1 minute headway, no passing between stations, holds at most 20 minutes. The objective is the smallest priority-weighted predicted
delay (premium counts 4x, freight 1x) plus small penalties for acting. The problems are tiny (2 to 4 trains), the median solve takes
9 to 18 ms and every solve in the benchmark finished optimal.

**19. Why is the gain over the priority rule only modest?**
The simulator already serves trains in order of arrival, so only a deliberate re-ordering helps, and the priority rule already makes
the biggest such change with 1.5 to 3 actions a day. CP-SAT adds weighing of who loses how much and of knock-on effects, but its only tools
are holds and precedences, and its plan rests on predicted minutes. Result: 0.4 to 0.7 minutes of average delay, 2 to 5 percent, against a day-to-day spread of 3 to 5 minutes.

**20. When does CP-SAT not win?**
Without the ML delay model it is no better than the priority rule (all intervals include 0, and punctuality at medium intensity is 1.4 points
worse). At high intensity its gain in weighted delay and punctuality is not detectable with 20 seeds. Punctuality and throughput
hardly move for any strategy. FCFS is no better than no control.

**21. Why does FCFS not help?**
The simulator already lets trains through a block in order of arrival, so telling the later train to wait only repeats what happens anyway,
plus the cost of prediction errors. It is a baseline, not a competitor.

**22. Is the "saves X minutes" on a recommendation reliable?**
No, it is the optimizer's own prediction. Over 24 medium and high days the actions claimed 48 delay-minutes per day in total against 35 actually
gained versus no control: about 1.4 times overstated. The dashboard and the Compare tab say so.

**23. How did you tune the optimizer, and how do you know you did not overfit?**
Two penalty values (25 per action, 0.1 per hold minute) were chosen on seeds 101 to 110 only. The benchmark uses seeds 1 to 20, which were never used for
tuning. The grid showed the penalties barely matter (differences inside the noise).

## Safety, system and engineering

**24. How is safety handled?**
In three layers. Physical rules live in the simulator's block tracker (one train per block, no opposing trains in a single-line section), so no
strategy can break them. The strategies only use two actions (hold at a station, precedence) and the optimizer encodes the same rules and caps holds at 20
minutes. In live use the system only recommends: a human presses Apply or Ignore. We do not claim it is a safety system; it is decision support
validated in a simulation, and a real one would need interlocking, certified software and far more validation.

**25. Why recommend-only in live runs but apply-all in the benchmark?**
Live: a controller stays responsible and can reject advice. Benchmark: to measure what a strategy achieves, every proposal must be applied. So a live
run matches the KPI table only if every recommendation is applied; the dashboard says this.

**26. How does the system run in real time?**
A background asyncio task steps the engine one simulated minute per tick (0.5 to 20 ticks per second), builds a snapshot with predictions, conflicts
and recommendations, and sends it as JSON over a WebSocket to every client. Commands go through REST. The slow full-day KPI runs happen in separate
worker processes so the live simulation does not stutter much.

**27. What is the architecture and what is its key idea?**
Simulator, delay model, conflict detector, strategies and KPI code are separate modules joined by one data object (the snapshot) and one strategy interface.
One shared feature function serves training and live prediction, which avoids train/serve skew. See ARCHITECTURE.md.

**28. How did you test it?**
pytest on the backend (simulation rules, features without future information, data generator determinism, detector on toy cases, brute-force check that CP-SAT is
optimal on random tiny problems, API and WebSocket), vitest on the frontend (layout maths, store, offline fallback, components), plus ruff, eslint and
TypeScript. Runs are deterministic from the seed, so results can be reproduced exactly.

## Results, future and teamwork

**29. What would you do with real data?**
First verify the question is the same: get timetables and actual running logs (for example train movement records) for one real section, rebuild the
simulator's parameters from them, retrain, and test on a later period and a different season. Expect worse numbers: real delays have causes our
simulator does not model (rolling stock, crew, platforms, weather over days). We would also test the optimizer in a replay of real days before any
live use, with the controller in the loop.

**30. What did each team member build, and what would you do next?**
Project roles: Shubham Sengar built the simulation and backend (network, engine, disruptions, API, runner); Avijal Lakera built the ML and optimizer parts
(features, delay model, detector, strategies, CP-SAT, benchmark); Ritik Yadav built the frontend and delivery (dashboard, charts, offline mode, start scripts).
*(These are the roles planned at the start in docs/PROGRESS.md; adjust the sentence to what each of you actually did before the viva, and be ready to explain
every file you list.)* Next steps: a stateful optimizer that remembers its holds, rerouting, platform capacity and train length in the simulator, prediction
intervals, and real data.

## Short answers to hostile follow-ups

- *"So the AI barely helps?"* On this simulator, with these tools, the optimizer's gain over a sensible rule is small but statistically clear at low and
  medium disruption. The bigger finding is how much of the benefit comes from a good delay prediction and a simple priority rule.
- *"Is 0.33 minutes MAE impressive?"* Not by itself: the baseline is 1.25 and the data is simulated by the same rules. The honest claim is "better than a strong baseline in the simulator".
- *"Why not reinforcement learning?"* Not enough time, harder to explain and to make safe; CP-SAT gives provably optimal answers for small problems.
- *"Could it control a real railway?"* No. It is decision support in a simulation.
