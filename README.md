<div align="center">

# Capability Pack Advisor

**Stop guessing which tools to activate.**  
A read-only advisory system for Claude Code that inspects your project and tells you exactly which capability packs to use — before you start planning.

<br/>

[![Claude Code](https://img.shields.io/badge/Claude_Code-Compatible-000000?style=flat-square&logo=anthropic&logoColor=white)](https://claude.ai/code)
[![Packs](https://img.shields.io/badge/12_Core_Packs-+_1_Experimental-5B21B6?style=flat-square)](#the-12-capability-packs)
[![Mode](https://img.shields.io/badge/Mode-Read--Only_Advisor-059669?style=flat-square)](#how-it-works)
[![License](https://img.shields.io/badge/License-MIT-6B7280?style=flat-square)](LICENSE)

</div>

---

## The problem

Claude Code is capable of advanced analytics, computer vision, Bayesian modeling, causal inference, SaaS product design, governance auditing, and much more — but knowing *which* combination of capabilities to activate for a given project requires expertise most people don't have upfront.

Starting a session without the right framing leads to shallow plans, missed risk checks, and analysis that sounds confident but isn't validated.

## The solution

Three primitives that take 30 seconds to run before planning anything complex:

```
/project-intake        # What is this project, really?
/pack-audit            # Which packs apply to my current task?
Run pack-advisor before planning this.   # Full advisory before any sprint
```

You get back a compact, structured report: which packs to activate, which to skip, specific risks to watch for, and a copy-paste prompt to start with.

---

## Quick Start

### 1. Copy the agent

```bash
cp agents/pack-advisor.md ~/.claude/agents/pack-advisor.md
```

### 2. Copy the skills

```bash
cp -r skills/project-intake ~/.claude/skills/
cp -r skills/pack-audit ~/.claude/skills/
```

### 3. Copy the registry

```bash
mkdir -p ~/.claude/capability-packs
cp packs/PACK_REGISTRY.md ~/.claude/capability-packs/
cp packs/ACTIVE_PACKS_TEMPLATE.md ~/.claude/capability-packs/
```

### 4. Activate packs for a project

```bash
mkdir -p your-project/.claude
cp packs/ACTIVE_PACKS_TEMPLATE.md your-project/.claude/ACTIVE_PACKS.md
# then check the boxes that pack-advisor recommends
```

---

## How it works

```mermaid
flowchart LR
    A[Your project] --> B[/project-intake]
    B --> C{Pack Advisor}
    C --> D[✅ Activate now]
    C --> E[🔵 Activate when...]
    C --> F[⬜ Skip]
    D --> G[ACTIVE_PACKS.md]
    G --> H[Informed planning]
    H --> I[Better output]
```

The advisor reads your stack, CLAUDE.md, README, dependency files, and planning docs — then maps what it finds against the [Pack Registry](packs/PACK_REGISTRY.md). It never writes files, installs anything, or modifies code. It only reads and reasons.

---

## The 12 Capability Packs

| # | Pack | Purpose | Default |
|---|------|---------|---------|
| 1 | **Orchestration** | Multi-domain workflow coordination | ✅ Always |
| 2 | **Data + Quality** | Data trustworthiness before analysis | ✅ Always |
| 3 | **Quant / Math / Stats** | Regression, Bayesian, causal inference, time series, Monte Carlo | Optional |
| 4 | **Modeling + ML** | Supervised/unsupervised ML, clustering, SHAP, leakage detection | Optional |
| 5 | **Computer Vision + 3D** | YOLO, SAM, depth, homography, calibration, tracking, edge deployment | Optional |
| 6 | **Insight Engine** | Ranked, explainable business insights from analysis | Optional |
| 7 | **Decision + Simulation** | What-if, counterfactual, scenario, ROI, action ranking | Optional |
| 8 | **Product / SaaS UX** | Insight feeds, simulators, dashboards, trust UX | Optional |
| 9 | **Reporting + Executive** | Board summaries, MBRs, automated commentary, plain-English narratives | Optional |
| 10 | **Governance / Validation / Red-Team** | Sample size checks, p-hacking guards, leakage audits, trust scoring | ✅ With any Quant/ML/CV |
| 11 | **Automation + Deployment** | CI/CD, Playwright, smoke tests, rollback, release notes | Optional |
| 12 | **Memory + Learning Loop** | Decision history, recommendation tracking, model drift, feedback capture | Optional |
| E | **Experimental / Research** | Causal discovery, GNNs, RL, probabilistic programming, digital twins | Off by default |

> The Experimental pack requires a specific, named technique and a concrete reason. It is never recommended just because the project is advanced.

---

## Example output

Running `/pack-audit` on an analytics SaaS project returns something like:

```
PACK AUDIT — Caposeo / Phase 3 data backfill — 2026-04-28

Task:     Backfill keyword ranking data from DataForSEO into Supabase
Project:  Caposeo (Next.js / Supabase), mid-maturity, shipping phase

ACTIVATE NOW:
  ✅ Data + Quality
     Why: Ingesting external API data with unknown schema consistency
     Capabilities to use: schema detection, missingness checks, grain detection, join validation

  ✅ Governance / Validation / Red-Team
     Why: Required alongside any data pipeline touching production tables
     Capabilities to use: data leakage checks, aggregation validation, rollback review

  ✅ Automation + Deployment
     Why: Backfill job needs safe run/retry semantics before touching prod
     Capabilities to use: smoke tests, environment variable audit, rollback planning

ACTIVATE WHEN:
  🔵 Quant / Math / Stats
     Trigger: When ranking trend analysis begins (Phase 4)

SKIP:
  ⬜ Computer Vision + 3D — no image/video signals
  ⬜ Experimental / Research — standard backfill, no research need

GOVERNANCE STATUS: REQUIRED

SUGGESTED NEXT PROMPT:
  "Audit the DataForSEO ingestion logic in seo-pulse/src/lib/data-for-seo.ts
   for schema drift, grain mismatches, and missing null handling before
   writing any rows to the keywords table."
```

---

## Pack Registry

The full pack definitions — including every capability in each pack, activation signals, hard rules, and pairing recommendations — live in [`packs/PACK_REGISTRY.md`](packs/PACK_REGISTRY.md).

This is the authoritative reference. The advisor agent reads it at runtime, so improvements to the registry take effect immediately without re-installing anything.

---

## Adding to your project

Copy the template into any project:

```bash
cp packs/ACTIVE_PACKS_TEMPLATE.md your-project/.claude/ACTIVE_PACKS.md
```

Then check the boxes the advisor recommends. The template includes a section for logging why each pack was activated and when to re-audit.

---

## Design principles

- **Read-only by default.** The advisor never edits files, installs packages, or runs destructive commands.
- **Fewer packs, better reasoning.** A 3-pack recommendation with clear rationale beats 10 vague ones. The advisor caps "activate now" at 5 unless the project is explicitly a multi-domain platform.
- **Governance is non-negotiable.** The Governance/Validation pack is required whenever Quant, ML, or CV packs are active. The advisor enforces this automatically.
- **Experimental is off by default.** The research pack requires a named technique and a concrete reason. It is never recommended because a project is sophisticated.
- **Registry drives behavior.** The advisor reads `PACK_REGISTRY.md` at runtime. Improving the registry improves all future advice without touching the agent.

---

## Contributing

The registry is the core artifact — contributions that improve pack definitions, add activation signals, or tighten the hard rules are the most valuable.

1. Fork the repo
2. Edit `packs/PACK_REGISTRY.md`
3. Test against a real project using `/pack-audit`
4. Open a PR with before/after examples

---

## License

MIT — use it, fork it, adapt it.

---

<div align="center">
<sub>Built with <a href="https://claude.ai/code">Claude Code</a> · Registry v1.0 · 2026-04-28</sub>
</div>
