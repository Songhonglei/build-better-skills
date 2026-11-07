# glic-check

> Systematic, multi-dimension quality check for skills, code, configs, and docs.

GLIC and UGLIC are short checklists you can run against any change to catch
the issues that matter — syntax breaks, logic gaps, doc/code drift, scope
leaks, and (in UGLIC) user-experience pitfalls.

## What you get

| Mode | Dimensions | When to use |
|------|------------|-------------|
| **GLIC** | G + L + I + C (4) | Pure code/config quality review |
| **UGLIC** | U + G + L + I + C (5) | Anything users (humans or agents) interact with — skills, CLIs, docs |

**G — Grammar** — syntax, naming, formatting
**L — Logic** — control flow, edge cases, implicit dependencies
**I — Integrity** — completeness, doc/code alignment, boundaries
**C — Containment** — side effects, security, backward compatibility
**U — Usability & UX** (UGLIC only) — Agent executability + Human usability

## Quick start

The skill is invoked by an LLM agent (Claude Code, Cursor, OpenClaw, etc.).
Once installed, just ask:

```
"GLIC check this change"
"UGLIC this skill"
"do a glic on src/render.py"
"audit my-skill with uglic"
```

The agent will:

1. Detect the mode (GLIC vs UGLIC).
2. Read all in-scope files.
3. Run each dimension's checklist.
4. Produce a report with citations (`file:line` for every finding).
5. Tag each finding `❌ ERR` / `⚠️ WARN` / `ℹ️ INFO`.
6. Ask before fixing anything.

## Severity rules

| Tag | Meaning |
|-----|---------|
| ❌ **ERR** | Functional impact, security risk, doc misaligns with code, or user fundamentally cannot complete the core task. **Must fix.** |
| ⚠️ **WARN** | Maintainability, consistency, future risk, or user friction. **Should fix.** |
| ℹ️ **INFO** | Style preference, minor optimization. **Optional.** |

Escalation rules (enforced for every check):
- Same issue × 3+ → escalate to ERR
- Could fail silently → always ERR
- Missing doc for a public parameter → always ERR

## Why this, not "just review my code"

| Without GLIC | With GLIC |
|--------------|-----------|
| Agent reviews one thing at a time, may miss a dimension | Agent runs all dimensions deterministically |
| Findings often vague ("looks off here") | Every finding must cite `file:line` |
| No severity discipline | ERR vs WARN vs INFO with explicit escalation rules |
| Skills/CLIs reviewed only as code | UGLIC adds the user-experience lens (skills, CLIs, docs) |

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
| **Audit** | **[`glic-check`](../glic-check/)** | ✅ **Released** |
| Audit | [`skill-deep-audit`](../skill-deep-audit/) | ✅ Released |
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

## Files

```
glic-check/
├── SKILL.md            ← agent entry point + workflow
├── README.md           ← this file
├── LICENSE             ← MIT
├── .gitignore
├── scripts/
│   └── grep_antipatterns.sh  ← optional half-auto pre-scan helper
└── references/
    ├── dimensions.md   ← detailed sub-check criteria per dimension
    ├── output-format.md ← report template (GLIC + UGLIC variants)
    └── examples.md     ← 5 worked examples (small → large → high-density)
```

## Changelog

See [CHANGELOG.md](./CHANGELOG.md) for the full version history.

## License

MIT — see [LICENSE](./LICENSE).

## Author

Evan Song · [github.com/Songhonglei](https://github.com/Songhonglei)
