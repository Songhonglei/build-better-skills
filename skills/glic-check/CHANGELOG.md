# Changelog — glic-check

All notable changes to this skill are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/); versioning follows [SemVer](https://semver.org/).

## v1.1.0 (2026-09-22)

- **False-positive governance rules**: `references/dimensions.md` adds the
  four-item env-metadata evidence rule (an env var mentioned in a doc example,
  test fixture, or commented-out code is not a "missing declaration").
- **SKILL.md workflow** adds checker-finding citation discipline: every ERR /
  WARN must cite its evidence location (`file:line`), not a vague impression.
- `scripts/grep_antipatterns.sh` hardening: `set -euo pipefail` with guard fix.

## v1.0.1 (2026-06-21)

Self-check + three-tier sample validation pass found 6 real gaps in v1.0.0;
all fixed in this patch.

- ✨ **U-Agent**: Added explicit "SKILL.md length budget" sub-check (WARN > 500 lines, ERR > 800)
- ✨ **U-Agent**: Added "progressive read hint" sub-check (long SKILL.md should tell agent when to lazy-load each reference)
- ✨ **I-Skill**: Added "cross-section references resolve correctly" sub-check (broken `see Step X.Y` is a silent failure)
- ✨ **I-Skill**: Added "no build/runtime artifacts committed" sub-check (sign.key, __skill_meta__.json, .install-source.json, etc.)
- ✨ **I-Skill**: Added "frontmatter field discipline" sub-check (only `name` + `description`, others break strict YAML parsers)
- ✨ **SKILL.md Step 2**: Read-target guidance now distinguishes small vs large targets (structural scan first, then deep-read)
- ✨ **SKILL.md severity escalation**: Clarified "3× WARN → ERR only within the same check, not across separate targets"
- ✨ **NEW: `scripts/grep_antipatterns.sh`** — half-auto pre-scan that surfaces vague directives, SKILL.md length, frontmatter extras, artifact files, and section-reference candidates
- ✨ **Example 5**: New worked example for large skill with 18 findings (3 ERR / 13 WARN / 2 INFO) — sets honest expectation that complex skills produce more findings

## v1.0.0 (2026-06-21)

- Initial open-source release
- GLIC (4-dim) + UGLIC (5-dim) modes
- 4 worked examples, per-target checklists (code/skill/config/doc)
- Severity rules with explicit escalation (silent-failure = ERR, 3× WARN → ERR, missing public-param doc = ERR)
