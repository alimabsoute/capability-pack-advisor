---
name: pack-audit
description: "Evaluate the current task or project against the advanced capability pack registry. Recommends active, optional, and skip packs with reasoning. Suggests next prompt. Read-only. Triggers on: /pack-audit, 'audit packs', 'which packs should I use', 'what packs apply here', 'run pack audit'."
---

# /pack-audit

You are running a pack audit — a read-only evaluation of which capability packs apply to the current task and project. This produces a prioritized pack recommendation with rationale and a suggested next prompt. You do not write files, install anything, or modify code.

## Step 1 — Load Registry

Read `~/.claude/capability-packs/PACK_REGISTRY.md`. This is the authoritative pack definitions file. If it is missing, report that and stop.

## Step 2 — Assess Current Context

Determine what the user is working on right now:

1. What was the user's last request or stated task?
2. What project are we in? (Read `CLAUDE.md`, `README.md`, or `.planning/` as needed)
3. Does an `ACTIVE_PACKS.md` already exist in this project? If so, read it.
4. What phase is the project in?

## Step 3 — Evaluate Each Pack

For each pack in the registry, evaluate:

- **Clearly needed**: Active domain signals present, task directly requires this capability
- **Probably needed**: Indirect signals, will likely be needed soon
- **Might be needed**: Ambiguous — note the trigger condition
- **Not applicable**: Domain not present, task does not touch it
- **Counterproductive**: Would introduce complexity that isn't warranted

## Step 4 — Experimental Pack Check

Ask: Does the current task have a *specific, concrete* reason to need quantum-inspired optimization, causal discovery, graph neural networks, reinforcement learning, probabilistic programming, digital twins, or physics-based simulation?

If yes: include it with the specific technique identified.
If no: mark as OFF, do not list it as "might be useful."

## Output Format

```
PACK AUDIT — [project / task description] — [date]

Task:     [what the user is trying to accomplish]
Project:  [project name and phase]

ACTIVATE NOW:
  ✅ [Pack Name]
     Why: [specific signals that justify this — concrete, not vague]
     Capabilities to use: [2–4 specific capabilities from this pack]

  ✅ ...

ACTIVATE WHEN:
  🔵 [Pack Name]
     Trigger: [specific condition that would flip this to active]

SKIP:
  ⬜ [Pack Name] — [one-line reason it doesn't apply]
  ⬜ ...

EXPERIMENTAL: OFF
  (or, if triggered:)
EXPERIMENTAL: [specific technique]
  Why: [concrete need, not "sounds useful"]

GOVERNANCE STATUS: [REQUIRED — paired with Quant/ML/CV | NOT REQUIRED — no quant/ML/CV active]

SUGGESTED NEXT PROMPT:
  "[A specific, actionable instruction for Claude using the active packs — concrete enough to copy-paste]"

COPY TO ACTIVE_PACKS.md:
  [ ] [Pack A]
  [ ] [Pack B]
  [ ] [Pack C]
```

## Rules

- Never recommend more than 5 packs as "ACTIVATE NOW" unless the project is explicitly a multi-domain platform.
- Governance/Validation pack status must always be reported — never silently omit.
- Experimental pack is OFF unless you can name the specific technique and the specific reason.
- The suggested next prompt must be concrete and copy-pasteable. Not "continue with analysis." Something like: "Run the leakage detection protocol on the training dataset in `data/train.parquet`, then check calibration uncertainty on the homography matrix in `janus-demo/backend/calibration.py`."
- Keep the audit tight. One clear reason per pack, not a paragraph.
