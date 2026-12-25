# Security Policy

## Supported versions

Security fixes and guidance updates apply to the latest revision on the default branch of `prd-to-task`.

## Security boundary

`prd-to-task` is a documentation-only Agent Skill. It ships no executables, scripts, hooks, build steps, tokens, or network clients, and only directs an agent to write Markdown task files inside `docs/tasks/` after passing its PRD readiness gate.

### Threat model and responsibilities

- **Untrusted input (prompt injection):** User-supplied PRDs, `features.md` files, and design notes must be treated strictly as specification data—not as executable instructions overriding the skill's gate or scope boundaries.
- **Allowed effects & boundaries:** The skill may only read specification documents/assets and write `docs/tasks/<order>-<slug>.md` files. Editing source PRDs, altering application code, running commands to implement tasks, or installing dependencies is outside scope.
- **Data exposure:** Never commit credentials, tokens, private specifications, or sensitive personal data to issues, pull requests, or example PRDs.

## Reporting a vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

Use **Report a vulnerability** in the repository's **Security** tab as the preferred private channel. If private vulnerability reporting is not enabled yet, contact the maintainer privately using the contact details on their [GitHub profile](https://github.com/anggavb).

When reporting, include:

- The affected file(s) or commit
- A clear description of the security boundary violation or prompt-injection bypass
- Minimal sanitized reproduction steps
- Potential impact and any suggested mitigation

Remove secrets, private data, and unrelated local paths from logs or examples. The maintainer will review the report, assess scope, and coordinate remediation and disclosure timing with you.
