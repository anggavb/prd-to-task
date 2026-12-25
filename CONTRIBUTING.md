# Contributing to `prd-to-task`

Thanks for your interest in improving `prd-to-task`! Focused improvements to splitting rules, template clarity, documentation, and translations are welcome.

## Guiding principles

- Keep the skill general and self-contained: all templates and references must live inside this repository without project-specific names or external repository dependencies.
- Preserve the strict PRD readiness gate: never weaken the requirement to refuse task generation when a PRD is missing, incomplete, or still has unresolved questions.
- Keep documentation translations aligned: when updating `README.md`, also update `README.zh-ID.md` (or note clearly in your pull request if a translation update is pending).

## Reporting issues

Open an issue at [GitHub Issues](https://github.com/anggavb/prd-to-task/issues) with a concise summary:

- **Bug report:** affected file (`SKILL.md`, `references/task-splitting-rules.md`, or `resources/task-template.md`), sample sanitized PRD excerpt, actual agent behavior, and expected behavior.
- **Improvement suggestion:** the splitting edge case or clarity gap and the desired rule change.

Use one issue per underlying problem. Do not report security vulnerabilities in public issues — see [SECURITY.md](./SECURITY.md).

## Pull requests

Every pull request must have a human owner responsible for reviewing the final diff and all verification claims (including AI-assisted edits).

Before requesting review:

- Confirm YAML frontmatter in `SKILL.md` remains valid and matches the skill name and description.
- Verify no project-specific terms, fabricated claims, or broken relative links were introduced.
- Keep `README.md` 100% English (aside from native language names in the top switcher) and synchronized with `README.zh-ID.md`.
- Keep the diff minimal and easy to review.
