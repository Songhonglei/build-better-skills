# skill-release-audit

> Pre-publish quality & safety auditor for AI agent **skills**
> (the `SKILL.md` + `scripts/` + `references/` format used by Claude Code,
> OpenAI Codex, GitHub Copilot, Cursor, OpenClaw, ClawHub, and compatible
> SkillHub registries).

A **pure auditor**: reads your skill, prints structured `✅/⚠️/❌` findings,
suggests fixes. Never edits your files, never publishes. Publishing is left
to each ecosystem's own tooling.

- **Zero hard dependencies.** Python 3.8+ standard library only. PyYAML is an
  optional enhancement (auto-detected; falls back to a built-in parser that
  handles inline JSON values).
- **No network by default.** The only network action is an opt-in
  `--auto-install` for missing Python deps.
- **Portable.** Works outside OpenClaw — no hardcoded framework paths.

## Install / Run

```bash
git clone https://github.com/Songhonglei/build-better-skills.git
python build-better-skills/skills/skill-release-audit/scripts/healthcheck.py <path/to/skill-dir>
```

Or install via `clawhub`:

```bash
clawhub install skill-release-audit
python ~/.skills/skill-release-audit/scripts/healthcheck.py <path/to/skill-dir>
```

## What it checks (6 modules)

| # | Module | Checks |
|---|--------|--------|
| 1 | Syntax & logic | Python AST parse, Bash `-n`, internal reference paths, leftover TODO/FIXME |
| 2 | Feature coverage | scripts/references mentioned in SKILL.md, stub-file detection |
| 3 | Edge cases | try/except coverage, HTTP timeout, response-status handling, Bash `set -e` |
| 4 | Data safety | data/config/cache written *inside* the skill dir (lost on update) |
| 5 | Dependencies | Python/Node/Bash deps, optional auto-install, **declaration-vs-code env check** |
| 6 | Documentation | frontmatter quality, slug rules, required files, target-specific specs |

Exit codes: `0` = no errors (warnings allowed), `1` = errors found, `2` = invalid input.

## Targets (`--target`)

Different registries have different rules. `--target` tunes which checks fire
and at what severity — it does **not** publish.

```bash
python scripts/healthcheck.py <dir> --target clawhub    # clawhub.com rules
python scripts/healthcheck.py <dir> --target github     # expects README + LICENSE
python scripts/healthcheck.py <dir> --target anthropic  # Anthropic-compat base spec
python scripts/healthcheck.py <dir> --target skillhub   # private SkillHub (version required)
python scripts/healthcheck.py <dir>                     # default: generic (loosest)
```

Profiles live in [`profiles/`](profiles/) as JSON; add your own by dropping a new
`<name>.json` there. See [`references/hub-specs.md`](references/hub-specs.md)
for per-registry specifications.

## Options

| Flag | Default | Description |
|------|---------|-------------|
| `--target <name>` | `generic` | Registry profile to validate against |
| `--lang <zh\|en>` | auto-detect | Report language (from `$LC_ALL` / `$LANG`) |
| `--auto-install` | off | pip-install missing Python deps (modifies env) |
| `--install-timeout <s>` | 60 | Per-package install timeout (with `--auto-install`) |
| `--modules <list>` | all | Run only specific modules, e.g. `--modules 5,6` |

## Declaration-vs-code env check

Mirrors registry-side security analysis: if your code reads an environment
variable (`os.environ["X"]`, `os.getenv(...)`, `process.env.X`) that isn't
declared in frontmatter under `metadata.openclaw.requires.env` / `primaryEnv` /
`envVars`, the auditor flags a metadata mismatch (severity is profile-driven).

## Part of build-better-skills

This skill is part of the [build-better-skills](https://github.com/Songhonglei/build-better-skills)
suite — a complete toolchain for the full lifecycle of agent skill development.

| Stage | Skill | Status |
|---|---|---|
| Creation | [`skill-creator`](https://github.com/anthropics/skills) (upstream) | ✅ Available |
| Creation | [`skill-build-wizard`](../skill-build-wizard/) | ✅ Released |
| Install | [`skill-hub-united`](../skill-hub-united/) | ✅ Released |
| Install | [`skill-hub-query`](../skill-hub-query/) | ✅ Released |
| Audit | [`glic-check`](../glic-check/) | ✅ Released |
| Audit | [`skill-deep-audit`](../skill-deep-audit/) | ✅ Released |
| **Audit** | **[`skill-release-audit`](../skill-release-audit/)** | ✅ **Released** |
| Release | [`skill-sign`](../skill-sign/) | ✅ Released |
| Release | [`skill-release-plus`](../skill-release-plus/) | ✅ Released |
| Documentation | [`skill-introduction`](../skill-introduction/) | ✅ Released |
| Testing | [`skill-regression`](../skill-regression/) | ✅ Released |
| Sediment | [`skill-sediment`](../skill-sediment/) | ✅ Released |
| Opensource | [`opensource-skill-to-github`](../opensource-skill-to-github/) | ✅ Released |

All suite members are released and installable. Descriptions live in the
suite README's [Stages table](https://github.com/Songhonglei/build-better-skills#stages);
per-skill versions live in each skill's `CHANGELOG.md`.

Three Audit-stage tools are **complementary**:
- `glic-check` = lightweight cognitive UGLIC review (LLM-based, tight edit loops)
- `skill-deep-audit` = heavyweight cognitive scorecard (120-point, mid-cycle)
- `skill-release-audit` = mechanical static gate (no LLM, last automated gate before publishing)

## Known Issues (historical — v1.0.0 era)

Found by running the auditor on itself in v1.0.0. The env-var-related items
(`PyYAML undeclared`, `SKILL_AUDIT_LANG undeclared`) and 3 detector bugs were
resolved by the false-positive governance rework in v1.1.0 — see
[CHANGELOG.md](./CHANGELOG.md). The remaining items are kept for reference:

- **Module 1 leftover-marker false positive**: scans table cells that start
  with `1.` (e.g. `| 1. Syntax & logic |`) and flags them as TODO/FIXME-style
  leftover markers. Workaround: ignore for Markdown table content.
- **Module 5 PyYAML undeclared**: by best-practice convention, frontmatter
  is restricted to `name` + `description` only — `python_optional` lives in
  README. Module 5 only reads frontmatter so it reports PyYAML as undeclared
  (false positive given the modern convention).
- **Module 5 `SKILL_AUDIT_LANG` undeclared**: same root cause — frontmatter
  `metadata.openclaw.requires.env` would silence it, but is intentionally
  omitted per the new frontmatter discipline.
- **`load_profile` silent degrade on corrupt named profile JSON** (C1
  from internal pre-release audit): currently prints to stderr but uses the
  generic profile. Add a louder warning in v1.0.1.
- **`i18n.py:17` docstring example references wrong key**: `deps.pkg_missing`
  should be `deps.py_missing`. Cosmetic, no functional impact.

## Changelog

See [CHANGELOG.md](./CHANGELOG.md) for the full version history.
