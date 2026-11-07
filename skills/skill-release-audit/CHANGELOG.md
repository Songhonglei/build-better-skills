# Changelog — skill-release-audit

All notable changes to this skill are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/); versioning follows [SemVer](https://semver.org/).

## v1.2.0 (2026-09-22)

- **Env-var false-positive governance v1.2**: JS env-object data-flow tracking —
  alias bindings, `fn(process.env)` parameter propagation, Zod `parse`/`safeParse`
  results, and config-loader return values now count as indirect uses
  (`ENV_DECLARED_INDIRECT`, console silent, JSON evidence keeps hit paths);
  indirect uses only affect the reverse declared-unused check.
- Module-1 runtime-external path classification (INFO not WARN), data-safety
  template exemption, 8 frozen regression fixtures. Platform-neutral env
  contracts preserved.

## v1.1.0 (2026-09-22)

- **Env-var false-positive governance v1.1**: new `_env_check.py` classifier
  (AST extraction + 7 finding codes: required / optional-override /
  runtime-injected / ambient / test-only / review + declared-reverse-check)
  replaces the old "reads == must declare" logic.
- `healthcheck.py` adds `--format json` (visible issues vs `env_evidence`
  separated); all 5 profiles support per-finding-code `env_severity`.
- Platform env contracts in `config/env_contracts.json` (platform-neutral:
  internal runtime-injected entries removed for the open-source edition).
- Fixes 3 detector bugs (os.getenv misses, or-fallback dead regex, `==` misread
  as write); frozen regression fixtures included in `tests/`.

## v1.0.4 (2026-06-22)

- Version-sync release: align the SKILL.md version with the latest published
  on clawhub (no functional changes).

## v1.0.1 (2026-06-21)

Documentation-only patch — reclassified within the build-better-skills suite.

- **Stage reclassification**: moved from Release/Audit → **Audit** stage,
  joining `glic-check` and `skill-deep-audit` as the three complementary
  Audit-stage tools (cognitive lightweight / cognitive heavyweight /
  mechanical gate). The Release stage is now reserved for `skill-release`
  (packaging + publishing tool, coming soon)
- **Stages table**: added `skill-deep-audit` row (was missing in v1.0.0)
- **Complementary workflow**: now documents the 3-tool workflow
  (`glic-check` → `skill-deep-audit` → `skill-release-audit`)
- No code changes — all 6 modules, 5 profiles, and bilingual reporting
  remain identical to v1.0.0

## v1.0.0 (2026-06-21)

Initial open-source release. Forked from internal v1.2.0 (stable, in production
use). Highlights:

- 6 modular checks (`scripts/check_*.py`) — all run in parallel
- 5 registry profiles (`profiles/*.json`) — clawhub / anthropic / github / skillhub / generic
- Bilingual reporting (`scripts/i18n.py`) — zh / en, auto-detects locale
- Frontmatter fallback parser handles inline JSON without PyYAML dep
- Zero-network default; `--auto-install` opt-in for Python deps
- `--target` tunes checks per registry, never publishes
- Comprehensive `references/` docs (hub-specs / dep-patterns / safe-paths)
