# Changelog — skill-build-wizard

All notable changes to this skill are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/); versioning follows [SemVer](https://semver.org/).

## v1.0.0 (2026-06-22)

- Initial open-source release
- Forked from internal `skill-creator-plus`, removed internal-only dependencies
- Stage 1 simplified: 1 automated check (git) + 2 platform-agnostic recommendations
- Stage 4 reordered: regression → **glic-check** (replaces internal `skill-healthcheck`) → release-audit → cross-env → release-plus
