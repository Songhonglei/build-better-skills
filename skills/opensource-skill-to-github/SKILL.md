---
name: opensource-skill-to-github
description: >-
  Use when preparing a sanitized copy of a local skill for a GitHub release or an explicitly requested registry publication. Keep the source intact.
---

# Open-source a skill on GitHub

- **Version**: 1.0.19
- **License**: MIT
- **Author**: Evan Song · [github.com/Songhonglei](https://github.com/Songhonglei)
- **Repository**: https://github.com/Songhonglei/build-better-skills/tree/main/skills/opensource-skill-to-github

Work on a separate copy. Preserve the original skill, repository, target directory and release scope. Resolve license, naming and disclosure decisions before publishing. Never add force or automatic confirmation flags on the user’s behalf.

## Dependencies and workflow

1. Check the [profile](workflow-details.md#profile), [workflow order](workflow-details.md#overview) and [dependencies](workflow-details.md#deps). Use `scripts/setup_profile.sh` for initial setup. Do not put credentials in commits, remotes, logs or memory.
2. Start with [slug preflight](workflow-details.md#slug) and the [release decisions](workflow-details.md#decisions). Use `scripts/precheck.sh` before [copying](workflow-details.md#copy) via `scripts/fork.sh`. See [precedents](references/precedents.md) for examples.
3. Follow the [sanitization procedure](workflow-details.md#scan) and [checklist](references/strip_checklist.md). Run `scripts/strip_scan.sh` and review findings before continuing. [Validate metadata](workflow-details.md#meta) with `scripts/check_frontmatter.py`.
4. Confirm the [license](workflow-details.md#license) and [documentation](workflow-details.md#docs) before running `scripts/gen_license.sh` or `scripts/scaffold.sh`. See the [README template](references/readme_template.md).
5. Review the [local Git steps](workflow-details.md#git) and [quality checks](workflow-details.md#quality) before publishing. Use `scripts/git_init.sh` only for the intended copy. See the [UGLIC reference](references/uglic_quickref.md).
6. For authorized [GitHub publication](workflow-details.md#github), verify the target before `scripts/github_push.sh`. [Registry publication](workflow-details.md#registry) is separate. Only use `scripts/clawhub_publish.sh` or `scripts/skillhub_cn_publish.sh` for an explicitly selected registry.
7. For the combined flow, read the [playbook](references/opensource_playbook.md) and the [pitfalls](workflow-details.md#pitfalls) before `scripts/run_all.sh`. The shared script helpers are `scripts/_lib_profile.sh` and `scripts/_lib_exclude.sh`. Verify each remote result before retrying.
