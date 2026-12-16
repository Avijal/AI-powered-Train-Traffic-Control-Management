<div align="center">

# 🚆 RailMentes

### AI-Powered Railway Traffic Management

*Predict delays. Anticipate conflicts. Make better-informed dispatch decisions.*

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-ML-258B54?style=for-the-badge)
![OR-Tools](https://img.shields.io/badge/OR--Tools-CP--SAT-6750A4?style=for-the-badge)

[![RailMentes CI](https://github.com/Avijal/AI-powered-Train-Traffic-Control-Management/actions/workflows/ci.yml/badge.svg)](https://github.com/Avijal/AI-powered-Train-Traffic-Control-Management/actions/workflows/ci.yml)

[Dashboard](#dashboard) · [System design](#system-design) · [Performance](#performance) · [Installation](#installation) · [Documentation](#documentation)

</div>

[![RailMentes dashboard displaying an optimization recommendation](docs/screenshots/slice2-1920x1080-04-demo-recommendation.png)](docs/screenshots/slice2-1920x1080-04-demo-recommendation.png)

## About the project

Railway congestion and disruptions can propagate delays across a network, making dispatch decisions difficult when trains compete for limited track capacity.

**RailMentes** explores how machine learning, constraint programming and real-time visualization can support this problem. It integrates a reproducible railway simulation with arrival-delay forecasts, predictive conflict detection and optimization recommendations in an interactive controller dashboard.

A controller can monitor trains, inspect the reasons behind predicted delays, review suggested holds or precedence decisions and compare alternative dispatch policies under identical conditions.

> [!IMPORTANT]
> This is a research and educational prototype. The network is fictional, the data is synthetic and all performance estimates come from simulation. RailMentes is not a production signalling or railway safety system.

<div align="center">

| **15** | **25** | **37,440** | **0.33 min** |
| :---: | :---: | :---: | :---: |
| Simulated stations | Trains per day | Synthetic records | Next-station test MAE |

</div>

## Dashboard

Explore the main interfaces using screenshots from the repository.

| Network monitoring | Delay explainability |
| :---: | :---: |
| [![Network monitoring](docs/screenshots/slice2-1920x1080-01-map-idle.png)](docs/screenshots/slice2-1920x1080-01-map-idle.png) | [![Train details during fog](docs/screenshots/1920x1080-running-fog-drawer.png)](docs/screenshots/1920x1080-running-fog-drawer.png) |
| Interactive railway corridor and live train positions. | View disruptions and SHAP-based delay explanations. |
| **Conflict management** | **Time–distance analysis** |
| [![Conflict recommendation](docs/screenshots/slice2-1920x1080-04-demo-recommendation.png)](docs/screenshots/slice2-1920x1080-04-demo-recommendation.png) | [![Time–distance graph](docs/screenshots/slice2-1920x1080-05-time-distance.png)](docs/screenshots/slice2-1920x1080-05-time-distance.png) |
| Inspect suggested dispatch actions and decide whether to accept them. | Visualize scheduled, actual and forecast train trajectories. |
| **Strategy benchmarking** | **Scenario replay** |
| [![Strategy comparison](docs/screenshots/slice2-1920x1080-15-compare-table.png)](docs/screenshots/slice2-1920x1080-15-compare-table.png) | [![Scenario replay](docs/screenshots/slice2-1920x1080-16-replay.png)](docs/screenshots/slice2-1920x1080-16-replay.png) |
| Compare delay, punctuality and other KPIs. | Evaluate an alternative strategy on the same simulated day. |

[View all screenshots](docs/screenshots/) · [Follow the guided demo](docs/DEMO.md)

## Core capabilities

- **Railway simulation:** a seeded, minute-by-minute simulation covering passenger, express, premium and freight services, with single-track and double-track sections, a junction and block-occupancy rules.
- **Disruption scenarios:** fog, speed restrictions, signal failures, block closures and delayed departures can be simulated or injected through the dashboard.
- **Machine learning:** LightGBM estimates arrival delays for the next three stations; SHAP attributes predictions to their contributing features.
- **Predictive conflict detection:** identifies potential block conflicts, opposing-train meetings and overtaking situations up to 60 simulated minutes ahead.
- **Constraint optimization:** OR-Tools CP-SAT proposes train holding and precedence decisions. Live actions require approval from the controller.
- **Interactive analytics:** a React dashboard with real-time WebSocket updates, map navigation, time-distance graphs, comparison charts, replay and keyboard shortcuts.
- **Reproducible experiments:** synthetic data generation, model training, baseline comparisons and multi-seed evaluation scripts.
- **Offline fallback:** bundled sample data displays a static demonstration when the backend is unavailable.

## System design

```mermaid
flowchart TD
    A["React controller dashboard"] -->|"REST commands"| B["FastAPI / SimulationRunner"]
    B --> C["Railway simulation engine"]
    C --> D["Feature engineering"]
    D --> E["LightGBM delay forecasts"]
    E --> F["Predictive conflict detector"]
    F --> G["Dispatch strategy / CP-SAT"]
    G --> H["Recommended action"]
    H -->|"WebSocket snapshot"| A
    C -->|"WebSocket snapshot"| A
    A -->|"Apply / ignore"| B
    E --> I["SHAP explanations"]
    I --> A
    C -.-> J["Synthetic data and evaluation"]
```

The simulation runner advances the fictional railway by one minute per tick. Its current state feeds the predictor and conflict detector; the selected dispatch strategy then evaluates candidate actions. The dashboard receives state snapshots over WebSockets while REST endpoints handle user commands. Offline experiment scripts reuse the simulation engine for repeatable model and strategy evaluation.

### Machine learning pipeline

```mermaid
flowchart LR
    A["180 simulated days"] --> B["37,440 feature records"]
    B --> C["Chronological train / validation / test split"]
    C --> D["Train LightGBM"]
    D --> E["Forecast three station horizons"]
    E --> F["Evaluate MAE and RMSE"]
    D --> G["SHAP explanations"]
```

[Architecture details](docs/ARCHITECTURE.md) · [Dataset and features](docs/DATA.md) · [API reference](docs/API.md)

## Technology stack

| Area | Implementation |
| --- | --- |
| Backend | Python 3.12, FastAPI, Pydantic, NetworkX, WebSockets |
| Machine learning | LightGBM, SHAP, scikit-learn, pandas, NumPy |
| Optimization | Google OR-Tools CP-SAT |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, Radix UI, Zustand |
| Visualization | D3, Recharts, Framer Motion, matplotlib |
| Testing | pytest, Ruff, Vitest, ESLint, TypeScript compiler |

## Performance

The figures below summarize existing committed experiments on synthetic data. Lower delay and prediction error are better.

### 1. Train delay forecasting

The test set contains 28 simulated days excluded from training and validation. Values are mean absolute error (MAE), in minutes.

| Approach | Next station | Second station | Third station |
| --- | ---: | ---: | ---: |
| Historical average | 12.40 | 13.00 | 13.65 |
| Ridge regression | 0.79 | 2.67 | 4.46 |
| Persistence (current delay) | 1.25 | 3.12 | 4.97 |
| **LightGBM** | **0.33** | **1.78** | **3.13** |

<p align="center">
  <img src="docs/results/delay_mae_comparison.png" alt="Mean absolute error for each prediction model and station horizon" width="80%"/>
</p>

LightGBM achieved approximately **74% lower next-station MAE** than persistence. Ridge regression remains competitive, particularly on RMSE for some disruption and late-train groups. The test period contains little fog, and the model learns patterns from the simulator itself.

### 2. Dispatch strategy evaluation

Four control policies were evaluated with matching random seeds and three disruption intensities, using the ML predictor. Each value summarizes 20 simulated days per strategy and intensity.

| Disruption intensity | No control | FCFS | Priority rule | CP-SAT |
| --- | ---: | ---: | ---: | ---: |
| Low | 9.47 | 9.31 | 8.40 | **7.99** |
| Medium | 13.87 | 14.29 | 13.31 | **12.63** |
| High | 20.75 | 21.04 | 20.02 | **19.54** |

*Metric: mean average train delay in minutes.*

<p align="center">
  <img src="docs/results/benchmark_avg_delay_min.png" alt="Average simulated delay grouped by control strategy and disruption intensity" width="85%"/>
</p>

Compared with the priority rule, CP-SAT reduced average simulated delays by approximately **2–5%**. This is a modest improvement of 0.4–0.7 minutes, not a real-world guarantee. Without the trained predictor, the advantage is not statistically reliable; at high disruption intensity, priority-weighted delay and punctuality improvements are also uncertain. Throughput was unchanged.

### 3. Conflict prediction

Across the simulated detector evaluation, 98–100% of realized waits were identified in advance. Precision ranged from 70–90% at a 15-minute horizon and 58–79% at a 60-minute horizon.

For experiment methodology, confidence intervals, complete metrics and interpretation, see the [evaluation report](docs/RESULTS.md), [prediction metrics](docs/results/delay_metrics.md), [strategy benchmark](docs/results/benchmark_summary.md) and [benchmark without ML](docs/results/benchmark_persistence_summary.md).

## Installation

### Requirements

- Git
- Python **3.12**
- Node.js **20+** and npm
- Windows PowerShell

No GPU, Docker or database server is required.

### Quick start — Windows

```powershell
git clone https://github.com/Avijal/AI-powered-Train-Traffic-Control-Management.git RailMentes
cd RailMentes
.\scripts\dev_setup.ps1
.\start_all.bat
```

The setup script installs dependencies, prepares the environment, generates synthetic data and trains the delay model. Start the guided demo or a new scenario from the dashboard.

| Service | Local address |
| --- | --- |
| Controller dashboard | http://localhost:5173 |
| FastAPI documentation | http://127.0.0.1:8000/docs |

Optional setup flags: use **-SkipData** to begin with persistence-based forecasts or **-RunChecks** to run tests, lint and the frontend build.

<details>
<summary><b>Manual Windows setup</b></summary>

Run these from the cloned repository:

```powershell
cd backend
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
cd ..\frontend
npm install
cd ..
Copy-Item .env.example .env
.\backend\.venv\Scripts\python.exe scripts\generate_data.py
.\backend\.venv\Scripts\python.exe scripts\train_model.py
.\start_all.bat
```

</details>

If PowerShell blocks the setup script, review it first and enable script execution for the current process with **Set-ExecutionPolicy -Scope Process Bypass**. If either server's port is occupied, stop the previous instance or configure the backend address and frontend API URL using the supplied environment examples.

## Repository layout

```text
RailMentes/
├── backend/
│   ├── app/
│   │   ├── api/          # API routes and simulation coordination
│   │   ├── ml/           # Feature extraction, LightGBM and SHAP
│   │   ├── models/       # Network and train schemas
│   │   ├── optimizer/    # Conflict detection and dispatch policies
│   │   └── simulation/   # Tick engine, timetable and disruptions
│   ├── tests/
│   └── pyproject.toml
├── frontend/
│   ├── src/              # Dashboard, components, state and API client
│   └── package.json
├── data/sample/          # Example synthetic dataset
├── docs/
│   ├── results/          # Saved experiment metrics and plots
│   └── screenshots/      # Dashboard screenshots
├── scripts/             # Setup, training and evaluation
├── .env.example
├── start_all.bat
└── README.md
```

Full generated datasets and trained model files are created locally rather than stored in version control.

## Testing and reproducibility

From the repository root, after setup:

```powershell
# Run a single simulated day
.\backend\.venv\Scripts\python.exe scripts\run_sim.py --seed 42 --intensity medium

# Compare strategies for one day
.\backend\.venv\Scripts\python.exe scripts\compare_strategies.py --seed 42

# Validate the conflict detector
.\backend\.venv\Scripts\python.exe scripts\validate_detector.py

# Reproduce the benchmark (with and without ML)
.\backend\.venv\Scripts\python.exe scripts\run_benchmark.py
.\backend\.venv\Scripts\python.exe scripts\run_benchmark.py --no-model
```

To run application checks:

```powershell
cd backend
.\.venv\Scripts\python.exe -m pytest
.\.venv\Scripts\python.exe -m ruff check app tests
cd ..\frontend
npm test
npm run lint
npm run build
```

## Limitations and future scope

- The simulation uses a fictional corridor and repeated timetable with simplified train movement, without platform capacity or train-length modeling.
- The optimizer supports holds and precedence rather than full rerouting. Estimated recommendation savings can overstate realized savings by around 1.4×.
- The guided demo uses a selected seed; offline mode shows sample data, not a running simulation.
- Future extensions could investigate real corridor data, varied schedules, richer train dynamics, platform constraints and uncertainty-aware forecasts.

See the [full limitations](docs/LIMITATIONS.md) before interpreting any results.

## Documentation

| Resource | Details |
| --- | --- |
| [Architecture](docs/ARCHITECTURE.md) | Component design and simulation workflow |
| [API](docs/API.md) | REST commands and WebSocket contracts |
| [Data](docs/DATA.md) | Synthetic dataset, targets and features |
| [Results](docs/RESULTS.md) | Evaluation protocol and performance |
| [Guided demo](docs/DEMO.md) | Steps to explore the application |
| [Limitations](docs/LIMITATIONS.md) | Modeling assumptions and constraints |

---

<div align="center">

**RailMentes · Final-year B.Tech project**

Repository maintained by [Avijal Lakhera](https://github.com/Avijal)

*Exploring practical applications of AI, machine learning and optimization in transportation.*

</div>
