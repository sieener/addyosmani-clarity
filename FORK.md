# Fork notes (sieener)

- Upstream: https://github.com/addyosmani/clarity
- Base: tag `v0.2.1` at `e27ceeff60368cf6966b4ea00a5b9b36418ee9a0`
- Fork: https://github.com/sieener/addyosmani-clarity, branch `fork/sieener`

## Versions and tags

Version is the upstream version plus `-sieener.N`: `0.2.1-sieener.1`. Keep it equal in `.claude-plugin/plugin.json`. The `metadata.version` in `SKILL.md` stays upstream's. Tags: `v<version>` and `addyosmani-clarity--v<version>` (the installer fetches the second).

## Local edits, to re-apply after a sync

1. **Layout.** `SKILL.md`, `references/`, `scripts/prose_stats.py` and `scripts/strip_markdown.py` moved to `skills/addyosmani-clarity/`, unchanged except the frontmatter `name`, now `addyosmani-clarity`. Paths inside `SKILL.md` are relative to its folder, so they still hold. Why: agent-setup's `plugin approve` reads skills only from `skills/`.
2. **Maintainer files follow the move.** `scripts/validate_package.py` (a `SKILL_DIR` for the runtime files; the name check), `.github/workflows/validate.yml` (`py_compile` also covers the skill's scripts), `skills.sh.json` (the skill name).
3. **Manifest.** `.claude-plugin/plugin.json` (new): name, version, homepage and repository are the fork's; author and licence stay upstream's.
4. **This file and README.** `FORK.md`; README fork note, the file tree, and the lint command's paths.

## Not changed

`commands/` (its wrappers name `references/` by the old root path; agent-setup installs skills only, so they are not shipped), `evals/`, `samples/`, `site/`, `DESIGN.md`, `PRODUCT.md`, `netlify.toml`, `.claude/`.
