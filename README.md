<div align="center">

![Capability Pack Advisor](./assets/banner.svg)

<br/>

[![Claude Code](https://img.shields.io/badge/Claude_Code-Compatible-000000?style=flat-square&logoColor=white)](https://claude.ai/code)
[![Packs](https://img.shields.io/badge/12_Core_Packs_%2B_1_Experimental-5B21B6?style=flat-square)](#the-12-capability-packs)
[![Mode](https://img.shields.io/badge/Read--Only_Advisor-059669?style=flat-square)](#how-it-works)
[![License](https://img.shields.io/badge/License-MIT-6B7280?style=flat-square)](LICENSE)

</div>

---

## The problem

Claude Code is capable of advanced analytics, computer vision, Bayesian modeling, causal inference, SaaS product design, governance auditing, and much more — but knowing *which* combination of capabilities to activate for a given project requires expertise most people don't have upfront.

Starting a session without the right framing leads to shallow plans, missed risk checks, and analysis that sounds confident but isn't validated.

## The solution

Three primitives. Thirty seconds. Before you plan anything complex:

```
/project-intake        # What is this project, really?
/pack-audit            # Which packs apply to my current task?
"Run pack-advisor..."  # Full advisory before any sprint
```

You get back a compact report: packs to activate now, packs to hold, packs to skip, risks to flag, and a copy-paste next prompt.

---

## Quick Start

**1. Copy the agent**

```bash
cp agents/pack-advisor.md ~/.claude/agents/pack-advisor.md
```

**2. Copy the skills**

```bash
cp -r skills/project-intake ~/.claude/skills/
cp -r skills/pack-audit ~/.claude/skills/
```

**3. Copy the registry**

```bash
mkdir -p ~/.claude/capability-packs
cp packs/PACK_REGISTRY.md ~/.claude/capability-packs/
cp packs/ACTIVE_PACKS_TEMPLATE.md ~/.claude/capability-packs/
```

**4. Activate packs for a project**

```bash
mkdir -p your-project/.claude
cp packs/ACTIVE_PACKS_TEMPLATE.md your-project/.claude/ACTIVE_PACKS.md
# then check the boxes pack-advisor recommends
```

---

## How it works

```mermaid
flowchart LR
    A[Your project] --> B[project-intake]
    B --> C{Pack Advisor}
    C --> D[Activate now]
    C --> E[Activate when ready]
    C --> F[Skip]
    D --> G[ACTIVE_PACKS.md]
    G --> H[Informed planning]
    H --> I[Better output]

    style A fill:#191528,stroke:#4F46E5,color:#A78BFA
    style C fill:#181430,stroke:#7C3AED,color:#C4B5FD
    style D fill:#041F14,stroke:#10B981,color:#34D399
    style E fill:#071726,stroke:#3B82F6,color:#60A5FA
    style F fill:#1C1C1C,stroke:#374151,color:#6B7280
    style G fill:#191528,stroke:#4F46E5,color:#A78BFA
    style H fill:#191528,stroke:#4F46E5,color:#A78BFA
    style I fill:#181430,stroke:#7C3AED,color:#C4B5FD
```

The advisor reads your stack, `CLAUDE.md`, `README`, dependency files, and planning docs — then maps what it finds against the [Pack Registry](packs/PACK_REGISTRY.md). It never writes files, installs anything, or modifies code.

---

## The 12 Capability Packs

| # | Pack | Purpose | Default |
|---|------|---------|:-------:|
| 1 | **Orchestration** | Multi-domain workflow coordination | Always |
| 2 | **Data + Quality** | Data trustworthiness before any analysis | Always |
| 3 | **Quant / Math / Stats** | Regression, Bayesian, causal inference, time series, Monte Carlo | Optional |
| 4 | **Modeling + ML** | Supervised/unsupervised ML, clustering, SHAP, leakage detection | Optional |
| 5 | **Computer Vision + 3D** | YOLO, SAM, depth, homography, calibration, tracking, edge deployment | Optional |
| 6 | **Insight Engine** | Ranked, explainable business insights from analysis outputs | Optional |
| 7 | **Decision + Simulation** | What-if, counterfactual, scenario modeling, ROI, action ranking | Optional |
| 8 | **Product / SaaS UX** | Insight feeds, simulators, dashboards, investigation workflows | Optional |
| 9 | **Reporting + Executive** | Board summaries, MBRs, automated commentary, plain-English narratives | Optional |
| 10 | **Governance / Validation / Red-Team** | Sample size guards, p-hacking checks, leakage audits, trust scoring | With Quant/ML/CV |
| 11 | **Automation + Deployment** | CI/CD, Playwright, smoke tests, rollback planning, release notes | Optional |
| 12 | **Memory + Learning Loop** | Decision history, recommendation tracking, model drift, feedback capture | Optional |
| E | **Experimental / Research** | Causal discovery, GNNs, RL, probabilistic programming, digital twins | Off by default |

> The Experimental pack is never recommended just because a project is sophisticated. It requires a specific, named technique and a concrete reason.

---

## Example output

```
PACK AUDIT — Caposeo / Phase 3 data backfill — 2026-04-28

Task:     Backfill keyword ranking data from DataForSEO into Supabase
Project:  Next.js / Supabase, mid-maturity, shipping phase

ACTIVATE NOW:
  ✅ Data + Quality
     Why: Ingesting external API data with unknown schema consistency
     Use:  schema detection, missingness checks, grain detection, join validation

  ✅ Governance / Validation / Red-Team
     Why: Required with any pipeline touching production tables
     Use:  aggregation validation, rollback review, data leakage checks

  ✅ Automation + Deployment
     Why: Backfill job needs safe run/retry semantics before touching prod
     Use:  smoke tests, environment variable audit, rollback planning

ACTIVATE WHEN:
  🔵 Quant / Math / Stats — when ranking trend analysis begins (Phase 4)

SKIP:
  ⬜ Computer Vision + 3D — no image/video signals
  ⬜ Experimental / Research — standard backfill, no research need

GOVERNANCE STATUS: REQUIRED

SUGGESTED NEXT PROMPT:
  "Audit the DataForSEO ingestion logic in src/lib/data-for-seo.ts for schema
   drift, grain mismatches, and missing null handling before writing any rows
   to the keywords table."
```

---

## Pack Registry

The full pack definitions — every capability, activation signal, hard rule, and pairing recommendation — live in [`packs/PACK_REGISTRY.md`](packs/PACK_REGISTRY.md).

The advisor reads this file at runtime. Improving the registry improves all future advice without touching the agent.

---

## Design principles

**Read-only by default.** The advisor never edits files, installs packages, or runs destructive commands.

**Fewer packs, sharper reasoning.** A 3-pack recommendation with clear rationale beats 10 vague ones. "Activate now" is capped at 5 unless the project is explicitly a multi-domain platform.

**Governance is non-negotiable.** The Governance/Validation pack is required whenever Quant, ML, or CV packs are active — and the advisor enforces this automatically.

**Experimental is off by default.** The research pack requires a named technique and a concrete reason. Being sophisticated is not a reason.

**Registry drives behavior.** The advisor reads `PACK_REGISTRY.md` at runtime. Fork the registry to build your own domain-specific pack system on top of this one.

---

## Contributing

The registry is the core artifact. Contributions that improve pack definitions, tighten activation signals, or add hard rules are the most valuable.

1. Fork the repo
2. Edit `packs/PACK_REGISTRY.md`
3. Test against a real project using `/pack-audit`
4. Open a PR with before/after examples

---

## License

MIT — use it, fork it, adapt it freely.

---

<div align="center">
<sub>Built with <a href="https://claude.ai/code">Claude Code</a> &nbsp;·&nbsp; Registry v1.0 &nbsp;·&nbsp; 2026-04-28</sub>
</div>
