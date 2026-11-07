# skill-deep-audit

> Generic, multi-dimension quality audit for agent skills — with explicit
> ERR / WARN severity, 120-point scoring, and an opt-in `--fix` workflow.

`skill-deep-audit` is a **read-only**, deterministic skill auditor. Point
it at any skill folder and it will run 7 dimensions of static (or static +
read-only dryRun) checks, then produce a scorecard MD with citations,
ERR / WARN findings, and a fix plan split into "auto-fixable" vs "needs
human confirmation".

## What you get

| Mode | What runs | Max | Time |
|------|-----------|-----|------|
| **L1 static** | File read, structural check, keyword scan, syntax check (D1–D7 minus items that need external systems) | **117** | ~2 min |
| **L2 dryRun** ⭐ | L1 + Hub existence check + dependency existence check + read-only branch reachability simulation | **120** | ~5 min |

Both depths share the same pass line: **≥ 90 points AND zero ERR**.

## The 7 dimensions

| Dim | Name | Core question |
|-----|------|---------------|
| **D1** | Process closure & idempotency | Will the run produce the right result, and is the second run safe? |
| **D2** | Tool & command conventions | Are command calls safe and auditable? |
| **D3** | Portability & defense | Can it run on someone else's machine? |
| **D4** | Skill usability conventions | Can a new user actually pick it up and use it? |
| **D5** | Security & op risk | Is it safe after the run? Are high-risk ops protected? |
| **D6** | Code & doc quality | Is the code correct? Does the doc match the code? |
| **D7** | Dependency & footprint health | Is the overall architecture healthy and maintainable? |

## Quick start

The skill is invoked by an LLM agent (Claude Code, Cursor, OpenClaw, etc.).
Once installed, just ask:

```
"audit my-skill"
"check skill quality of ./skills/my-skill"
"is this skill ready to ship?"
"lint this skill"
"do a skill-deep-audit on my-skill"
```

The agent will:

1. Ask which depth you want (L1 / L2 dryRun) and wait for your reply.
2. Locate the skill directory and read everything in scope.
3. Run the per-dimension static scan defined in
   [`references/check-rules.md`](references/check-rules.md).
4. (L2 only) Run Hub existence + dependency existence + branch reachability
   simulation — all read-only.
5. Produce a scorecard at `{skill-path}/AUDIT-{YYYY-MM-DD}.md`.
6. Print a summary with the highest-priority ERR and the estimated
   post-fix score.
7. Offer to fix — but **never auto-fixes** without your explicit "fix"
   reply, and always backs up the skill folder first.

## Severity rules

| Tag | Meaning |
|-----|---------|
| ❌ **ERR** | Functional impact / security risk / silent data error / a hard red line. **Must fix.** |
| ⚠️ **WARN** | Maintainability, conformance, defensive gap. **Should fix.** |
| ℹ️ **INFO** | Style preference, minor optimization (used sparingly). **Optional.** |

**Escalation rule that matters most**: any single ERR makes the final
result **FAIL**, no matter how high the total score is. The dual-judgement
is built into the pass criterion: `total ≥ 90 AND zero ERR`.

## Scoring

```
Total          : 120 pts
  D1 Process closure & idempotency   :  13
  D2 Tool & command conventions      :  10
  D3 Portability & defense           :  18
  D4 Skill usability conventions     :  23
  D5 Security & op risk              :  21
  D6 Code & doc quality              :  31
  D7 Dependency & footprint health   :   4

Pass line      : ≥ 90  AND  zero ERR   (both must hold)
L1 max         : 117  (skips Hub + dryRun-only items)
L2 max         : 120
```

ERR is uniformly 3 points (the value is symbolic — a single ERR means
FAIL). WARN uses 3 priority tiers (3 / 2 / 1) to guide fix order.

**Four 0-point ERRs** are the exception: `D3-E4` (cross-skill reference base),
`D3-E5` (relocation-safe path derivation), `D3-E6` (file-I/O failure handling),
and `D4-E6` (SKILL.md length control) consume **no** budget and deduct
**nothing** — they rely only on the "zero ERR" half of the gate. All four detect
*silent* failure modes, where a numeric penalty is the wrong instrument: a
mis-resolved path quietly reads another copy, a missing file quietly becomes
empty input, an over-long SKILL.md quietly gets skimmed. Keeping them at 0 also
means adopting them **cannot lower any existing skill's score**.

## Red lines

- **Read-only by default.** The audit never executes a write operation of
  the audited skill and never modifies its files.
- **`--fix` is the only exception.** It requires explicit user
  authorization, always backs up the skill folder first, and never touches
  business-logic items (5.2) without per-item confirmation.
- **Determinism.** Each rule's hit/miss decision uses the grep pattern,
  keyword list, and numeric thresholds defined for it — not the agent's
  subjective judgement. Edge cases without explicit coverage are marked
  "manual verification needed", not hard-judged.

## Why this, not a free-form review

| Without skill-deep-audit | With skill-deep-audit |
|---------------------------|-------------------------|
| Agent reviews one thing at a time, may miss a dimension | Agent runs 7 dimensions deterministically |
| Findings often vague ("looks off here") | Every finding must cite `file:line` and follow the 4-element ERR/WARN structure (problem / example / fix / blast radius) |
| No severity discipline | Explicit ERR / WARN + the "any ERR = FAIL" red line |
| Hard to repeat reliably across agents | grep patterns + thresholds + False-Positive General Rules keep results stable across re-runs |
| Risk of fix-breaks-more | `--fix` separates auto-safe (5.1) from business-logic (5.2), and always backs up first |

## Part of build-better-skills

This skill is part of the
[build-better-skills](https://github.com/Songhonglei/build-better-skills)
suite — open-source skills that help you build better skills, end-to-end:

| Stage | Skill | Status |
|-------|-------|--------|
| Creation | [`skill-creator`](https://github.com/anthropics/skills) (upstream) | ✅ Available |
| Creation | [`skill-build-wizard`](../skill-build-wizard/) | ✅ Released |
| Install | [`skill-hub-united`](../skill-hub-united/) | ✅ Released |
| Install | [`skill-hub-query`](../skill-hub-query/) | ✅ Released |
| Audit | [`glic-check`](../glic-check/) | ✅ Released |
| **Audit** | **[`skill-deep-audit`](../skill-deep-audit/)** | ✅ **Released** |
| Audit | [`skill-release-audit`](../skill-release-audit/) | ✅ Released |
| Release | [`skill-sign`](../skill-sign/) | ✅ Released |
| Release | [`skill-release-plus`](../skill-release-plus/) | ✅ Released |
| Documentation | [`skill-introduction`](../skill-introduction/) | ✅ Released |
| Testing | [`skill-regression`](../skill-regression/) | ✅ Released |
| Sediment | [`skill-sediment`](../skill-sediment/) | ✅ Released |
| Opensource | [`opensource-skill-to-github`](../opensource-skill-to-github/) | ✅ Released |

All suite members are released and installable. Descriptions live in the
suite README's [Stages table](https://github.com/Songhonglei/build-better-skills#stages);
per-skill versions live in each skill's `CHANGELOG.md`.

Two complementary tools share the **Audit** stage:

- **`glic-check`** — lightweight & qualitative; run right after any edit for a
  fast multi-dimension sanity review (no score).
- **`skill-deep-audit`** (this tool) — heavyweight & quantitative; a full
  dryRun-level exam that grades the skill on a 120-point scale. Best as the
  pre-ship final check.

## Files

```
skill-deep-audit/
├── SKILL.md                       ← agent entry point + workflow (Steps 0–8)
├── README.md                      ← this file
├── LICENSE                        ← MIT
├── .gitignore
├── scripts/
│   └── check_path_boundary.py     ← D3-E5 judge: path endpoint vs. skill boundary (stdlib, read-only)
└── references/
    ├── check-rules.md             ← full rule decisions + grep patterns + thresholds
    ├── output-template.md         ← scorecard MD template (4-element ERR/WARN structure)
    ├── scan-commands.md           ← code-size + dependency-extraction command bodies
    └── controlled-domains.md      ← optional D2-E1 controlled-domain config (default empty)
```

## Changelog

See [CHANGELOG.md](./CHANGELOG.md) for the full version history.
