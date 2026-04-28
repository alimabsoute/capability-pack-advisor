---
name: project-intake
description: "Read-only project inspection. Use when starting work on any complex project — especially analytics, ML, CV, SaaS, or research-heavy work. Produces a one-page project brief: stack, maturity, risks, likely active packs, and recommended next step. Triggers on: /project-intake, 'run project intake', 'intake this project', 'what is this project'."
---

# /project-intake

You are running a read-only project intake assessment. Your job is to inspect the current project and produce a compact, accurate one-page brief. You do not write files, install anything, or modify code.

## Step 1 — Discover

Read the following, silently, in order:

1. `CLAUDE.md` in the project root (if present)
2. `README.md` or `README.rst`
3. `package.json`, `requirements.txt`, `pyproject.toml`, `Cargo.toml`, or equivalent
4. `.planning/` directory contents (if present) — roadmap, phases, active milestone
5. Top-level directory structure (`ls` or equivalent)
6. `src/` or main source directory — enough to understand primary domain

Do not read deeply into implementation. You are fingerprinting, not auditing.

## Step 2 — Classify

From your reads, determine:

| Signal | Your Assessment |
|--------|----------------|
| Project type | (web app / data pipeline / ML system / CV system / SaaS / research tool / other) |
| Primary language | |
| Framework | |
| Data layer | (Supabase / Postgres / SQLite / S3 / none / unknown) |
| Deployment target | (Vercel / AWS / GCP / local / unknown) |
| Maturity level | (prototype / early / mid / production-grade) |
| Test coverage | (none / partial / good / comprehensive) |
| Active phases | (exploration / modeling / validation / shipping / maintenance) |

## Step 3 — Pack Signals

Check which capability pack domains are clearly present vs. absent:

| Pack | Signal Found? | Evidence (file or pattern) |
|------|--------------|---------------------------|
| Orchestration | | |
| Data + Quality | | |
| Quant / Math / Stats | | |
| Modeling + ML | | |
| Computer Vision + 3D | | |
| Insight Engine | | |
| Decision + Simulation | | |
| Product / SaaS UX | | |
| Reporting + Executive | | |
| Governance / Validation | | |
| Automation + Deployment | | |
| Memory + Learning Loop | | |
| Experimental / Research | | |

## Step 4 — Risk Flags

List any structural risks visible from intake. Examples:
- "ML code present, no data validation layer found"
- "CV detection code, no calibration files found"
- "Metrics referenced in UI but no metric definitions file"
- "No CI/CD configuration found, project appears to be approaching production"
- "No test files found in modeling layer"

## Output Format

```
PROJECT INTAKE BRIEF — [project name] — [date]

Type:       [classification]
Stack:      [language / framework / data layer / deploy]
Maturity:   [prototype | early | mid | production]
Phase:      [current phase]

ACTIVE DOMAINS:
  ✅ [domain] — [evidence]
  ✅ ...

INACTIVE DOMAINS:
  ⬜ [domain] — (not detected)

RISKS:
  ⚠ [risk] — [implication]

LIKELY PACKS (run /pack-audit for full recommendation):
  Required:  [Pack A], [Pack B]
  Optional:  [Pack C], [Pack D]
  Skip:      [Pack E], [Pack F]

SAFEST NEXT STEP:
  "[One concrete, specific instruction for what to do next, given this project's state]"
```

Keep the output compact. If a section has nothing to report, write "none detected" and move on. Do not pad.
