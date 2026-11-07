# Changelog — skill-sediment

All notable changes to this skill are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/); versioning follows [SemVer](https://semver.org/).

## v1.0.2 (2026-07-13)

- Fixed a typo in the background skill-review prompt (`converssation` → `conversation`) that fed a misspelling into the LLM sedimentation judge
- `enableAutoReview: false` now also skips registering the `skill_manage` tool, so a disabled plugin has zero side effects on normal sessions (previously the tool was still registered)
- Documented that directory migration and TTL/LRU eviction intentionally run regardless of `enableAutoReview` (data maintenance)
- Converged the `nudgeInterval` default to a single source of truth (`SKILL_NUDGE_INTERVAL`)
- Aligned plugin core version with the skill package version

## v1.0.1 (2026-06-22)

- Replaced `assets/skill-sediment-ext.tar.gz` with a flat `assets/plugin-source/` layout for multi-hub compatibility (skillhub.cn rejects binary archives)

## v1.0.0 (2026-06-22)

- Initial open-source release
- Forked from internal v0.2.0
- Translated to English (UI / docstrings / comments)
- Removed `cron-setup` subcommand (internal-only; not generic)
- Removed install-time auto Cron Job creation
- Replaced hard-coded `/home/node` with `$HOME` + `Path.home()` fallback
- Added `SKILL_SEDIMENT_TZ` env var (defaults to `Asia/Shanghai`)
- Added LICENSE, README, .gitignore, attribution lines in SKILL.md
