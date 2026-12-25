<div align="center">

<h1>prd-to-task</h1>

<p><strong>Break a finalized PRD into atomic, token-friendly implementation tasks.</strong></p>

<p>An Agent Skill that enforces a strict PRD readiness gate and emits sequential <code>docs/tasks/&lt;order&gt;-&lt;task-name&gt;.md</code> files for any software project.</p>

<p>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-7c3aed?style=flat-square" alt="MIT license" /></a>
  <a href="./SKILL.md"><img src="https://img.shields.io/badge/format-Agent%20Skill-9230f6?style=flat-square" alt="Agent Skill" /></a>
  <a href="#prerequisites"><img src="https://img.shields.io/badge/requires-Finalized%20PRD-f59e0b?style=flat-square" alt="Requires finalized PRD" /></a>
  <a href="#scope-and-boundaries"><img src="https://img.shields.io/badge/output-docs%2Ftasks%2F-0f766e?style=flat-square" alt="Outputs docs/tasks/" /></a>
</p>

<p>
  <sub><strong>English</strong> · <a href="./README.zh-ID.md">Bahasa Indonesia</a></sub>
</p>

</div>

---

`prd-to-task` turns a finalized Product Requirements Document (and optional `features.md` or design references) into small, focused, single-purpose implementation task files saved under `docs/tasks/`. It works for any stack—desktop, web, mobile, CLI, or backend—and bundles its own template and splitting rules with no external dependencies.

## Prerequisites

> [!IMPORTANT]
> **A finalized, unambiguous PRD is required before any task file is generated.**

- Provide an explicit PRD path (for example `@docs/PRD.md`) or keep a discoverable file such as `docs/PRD.md`, `PRD.md`, or `docs/prd.md`.
- Optional supporting inputs such as `docs/features.md`, UI design references, or asset folders are read when present.
- If the PRD is missing, empty, inconsistent, or still contains unresolved markers (`TBD`, `TBC`, `TODO`, `WIP`, `Draft`, `???`, open questions, or pending confirmations), the skill **refuses to create `docs/tasks/`**, lists every unresolved item with its section/line, and asks you to resolve and confirm the PRD first.

## What it produces

Each task is written as its own file under `docs/tasks/<order-number>-<task-name>.md` (3-digit zero-padded prefix, lowercase kebab-case, for example `001-prepare-workspace.md`) using the bundled [`resources/task-template.md`](./resources/task-template.md):

| Section | Purpose |
| --- | --- |
| **Metadata table** | `ID`, `Milestone`, `Priority`, `Dependencies`, `PRD Reference`, optional `Features Reference`, and optional `Design Reference` |
| **Goal** | 1–2 sentences describing the single outcome of the task |
| **Scope** | Concise checklist (typically 2–6 concrete items) for one atomic unit of work |
| **Out of Scope** | Adjacent work explicitly deferred to keep context small |
| **Completion Criteria** | Concrete, verifiable checks (tests, lint, build, visual inspection) |
| **Technical Notes** | Grounded details copied faithfully from the PRD (APIs, defaults, constraints, edge cases) |

## Get started

### Option 1 — Project / workspace install

```bash
npx skills add anggavb/prd-to-task
```

### Option 2 — Global install

```bash
npx skills add anggavb/prd-to-task -g
```

Restart or refresh your agent session if required so the newly installed skill is discovered.

## Usage

```text
Use prd-to-task to break @docs/PRD.md and @docs/features.md into small implementation tasks in docs/tasks/.
```

```text
Check if @docs/PRD.md is finalized and split it into atomic tasks under docs/tasks/.
```

Tasks are written sequentially (`001-...md`, `002-...md`, ...) to `docs/tasks/` without creating an extra index file unless you explicitly request one.

## How it works

1. **Gate check** — Locates the PRD (and optional supporting docs) and rejects generation if the PRD is missing, empty, contradictory, or has unresolved open questions.
2. **Load bundled references** — Reads [`resources/task-template.md`](./resources/task-template.md) and [`references/task-splitting-rules.md`](./references/task-splitting-rules.md).
3. **Requirement inventory** — Extracts functional requirements, non-functional targets, architecture, security rules, UI/asset notes, testing plans, and milestones.
4. **Atomic decomposition** — Orders work from foundation to release, splitting any broad candidate task that mixes layers, spans multiple screens/features, or bloats past a compact single-session scope.
5. **Write task files** — Emits one Markdown file per task under `docs/tasks/001-<slug>.md`, `docs/tasks/002-<slug>.md`, and so on.
6. **Validate and summarize** — Checks naming (`^\d{3}-[a-z0-9-]+\.md$`), contiguous numbering, dependency ordering, full requirement coverage, and reports a milestone summary.

## Scope and boundaries

| Allowed | Not allowed |
| --- | --- |
| Read PRD, `features.md`, design notes, and asset listings | Edit the source PRD, `features.md`, or application source code |
| Create `docs/tasks/<order>-<slug>.md` after passing the PRD gate | Generate partial tasks when the PRD still has unresolved items |
| Split broad tasks into smaller sequential task files | Invent features, libraries, defaults, or requirements absent from the PRD |
| Summarize milestones and verification results in the reply | Start implementing any generated task automatically |

## Repository structure

```text
prd-to-task/
├── SKILL.md                           # Skill manifest, gate rules, and workflow
├── references/
│   └── task-splitting-rules.md        # PRD readiness audit and atomic splitting rules
├── resources/
│   └── task-template.md               # Standard task file template
├── README.md                          # English documentation (primary)
├── README.zh-ID.md                    # Indonesian documentation
├── CODE_OF_CONDUCT.md                 # Community standards
├── CONTRIBUTING.md                    # Contribution guidelines
├── SECURITY.md                        # Security policy and reporting guidance
└── LICENSE                            # MIT license
```

## Validation checklist

- Every generated filename matches `^\d{3}-[a-z0-9-]+\.md$` with no gaps, duplicates, or empty files.
- Dependencies only point to lower-numbered tasks (no circular dependencies).
- All in-scope PRD requirements map to at least one task while out-of-scope items remain excluded.
- No leftover `<...>` placeholders and no files modified outside `docs/tasks/`.

## Support and contributing

[Report a bug or suggest an improvement](https://github.com/anggavb/prd-to-task/issues) · [Contributing guide](./CONTRIBUTING.md) · [Code of conduct](./CODE_OF_CONDUCT.md) · [Security policy](./SECURITY.md)

## License

`prd-to-task` is [MIT licensed](./LICENSE).
