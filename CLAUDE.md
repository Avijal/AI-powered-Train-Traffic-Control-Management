# RailMentes: AI-Powered Train Traffic Control System

Final-year B.Tech project. Team: Shubham Sengar (23csu408), Avijal Lakera (23csu412), Ritik Yadav (23csu422).
Software only. Must run as a live demo and look portfolio-grade. Deadline: 14 Nov 2026.

## What it is
A simulated railway corridor (Indian-style stations and train types) with an AI layer that:
1. Predicts train delays (ML)
2. Detects upcoming conflicts in block sections and at junctions
3. Recommends and applies optimal rescheduling/precedence decisions (optimization)
4. Shows everything on a live controller dashboard
All data is SYNTHETIC. Never claim it is real Indian Railways data.

## Tech stack (do not change without asking)
- Backend: Python 3.12, FastAPI, WebSockets, SQLite (SQLAlchemy), networkx
- ML: scikit-learn + LightGBM, SHAP for explainability
- Optimization: Google OR-Tools (CP-SAT)
- Frontend: React 18 + Vite + TypeScript, Tailwind, shadcn/ui, Framer Motion, Zustand, D3, Recharts
- Tests: pytest (backend), vitest (frontend). Lint: ruff, eslint
- Run: native Windows, NO Docker. Provide start_all.bat and clear README setup steps.

## Repo layout
backend/app/{simulation,ml,optimizer,api,models}
backend/tests
frontend/src
data/ (generated)
docs/ (architecture, diagrams, results)
scripts/

## Rules
- Work in small steps. After each step: run tests, then summarize what changed.
- Never commit secrets. Use .env and .env.example.
- Every module gets type hints, docstrings and at least basic tests.
- Keep functions small and readable; students must be able to explain every file in a viva.
- Prefer simple, explainable approaches over clever ones.
- Before big changes, show a plan and wait for approval.
- Use git branches: feature/<name>. Commit messages: "feat: ...", "fix: ...", "docs: ...".
- When unsure about a requirement, ask instead of guessing.
- Keep a running docs/PROGRESS.md with what is done and what is next.
- The user is on Windows (PowerShell). Give Windows-compatible commands.
- After every change, run the relevant checks yourself (pytest, ruff, npm test, npm run lint, npm run build) and fix failures before reporting back. Only report a phase as done when all checks pass.
- Run git push only when the user explicitly asks for it (never force-push). Never delete files or modify files outside this repo.

## KPIs to measure and show in the dashboard and report
Average delay (min), punctuality % (<= 5 min late), throughput (trains/hour), conflicts avoided, delay-prediction MAE/RMSE.
Always compare: (a) no control, (b) First-Come-First-Served, (c) priority rule, (d) AI optimizer.