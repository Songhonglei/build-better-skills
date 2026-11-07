# Changelog — skill-deep-audit

All notable changes to this skill are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/); versioning follows [SemVer](https://semver.org/).

## v1.1.0 (2026-08-21)

- **Total raised 115 → 120**; pass line unchanged at 90. D3 15→18, D4 21→23.
- **Four 0-point ERRs** added for *silent* failure modes — they consume no
  budget and deduct nothing, so adopting this version **cannot lower an
  existing skill's score**:
  - `D3-E4` cross-skill references must declare their resolution base
  - `D3-E5` path derivation must survive relocation
  - `D3-E6` file reads/writes must handle failure (`except: pass` stays an ERR)
  - `D4-E6` SKILL.md length control (>600 lines)
- **`D3-E5` judges by endpoint, not hop count.** Counting `.parent` hops is a
  *relative* depth measure, so it both over- and under-reports: a nested script
  reaching its own skill root in 3 hops was flagged (false positive), while a
  root-level script escaping into a sibling skill in 2 hops was not (missed).
  Measured across 124 skills / 47 chain hits: 1 false positive removed, 1
  previously-missed real escape caught, **0 new ERRs**.
- **New** `scripts/check_path_boundary.py` — stdlib-only, read-only checker
  covering hop count, nesting depth, literal tail segments, and single-hop
  cross-line variable relays. Its coverage limits are documented explicitly:
  a hit is trustworthy, **no hit is not proof of safety**.
- **New WARNs**: `D3-W4` fixed-hop derivation inside the skill (3 pts, the soft
  counterpart to D3-E5) and `D4-W6` SKILL.md length 401–600 (2 pts, the soft
  tier below D4-E6).
- Command bodies moved from SKILL.md into `references/scan-commands.md`, keeping
  the body at 385 lines (within its own D4-E6 budget).

## v1.0.0 (2026-06-21)

- Initial open-source release.
- 7-dimension framework (D1–D7), 115-point scoring, pass line 90 + zero ERR.
- L1 static (~2 min) + L2 dryRun (~5 min) depth modes.
- Explicit ERR / WARN severity with deterministic grep patterns and
  thresholds; "False-Positive General Rules" to stabilize edge cases.
- Opt-in `--fix` workflow split into auto-fixable (5.1) and human-confirm
  (5.2) tiers, always backs up the skill folder first, never auto-re-audits.
- Scorecard template with the 4-element ERR/WARN structure (problem /
  example / fix / blast radius), full checklist table, and dependency
  section.
