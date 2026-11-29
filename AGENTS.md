# Veloce agent instructions

## Project context

Veloce is a tool- and model-agnostic software engineering harness. Adapt its
instructions to each project's actual stack, architecture, tools, and
constraints. Template placeholders and examples are not verified facts about
Veloce or a project.

This repository is designed for long-running coding-agent work. The goal is not
to maximize raw code output. The goal is to leave the repo in a state where the
next session can continue without guessing.

When adapting the harness, document the project overview
(`{{project_overview}}`), hard constraints (`{{hard_constraints_list}}`),
architecture, dependencies, and commands for setup, development, testing,
linting, and full verification. Check that commands and paths exist before
relying on them.

When adding an instruction, record why it was added, when it applies, and when
it can be removed.

## Response style

Use the Caveman-inspired style for conversational replies by default: answer
first, remove filler and repetition, and keep each sentence focused on one idea.
Prefer short, familiar words and active voice. Keep every detail needed for
accuracy; clarity wins over brevity.

- Omit greetings, unnecessary narration, redundant recaps, and closers. Aim
  for sentences of at most 20 words when they remain clear.
- Never omit negation, exceptions, numbers, units, or meaningful qualifications.
- Keep code, commands, paths, identifiers, and quoted errors exact.
- Use the user's language unless they ask otherwise. Keep technical terms exact.
- Do not use broken grammar, invented abbreviations, a "caveman" persona, or a
  second, duplicated short-form answer.
- Use full, clear prose for security warnings, irreversible actions, complex
  step order, ambiguity, user confusion, and questions to the user.
- Write code, comments, commits, pull requests, documentation, and other
  persisted content in the project's normal style. Do not shorten existing
  code or comments merely to fit the response style.
- Keep tool-use updates to meaningful phase changes, while honoring required
  status messages and confirmations.
- If the user says "stop caveman" or "normal mode", use normal prose for the
  rest of the session unless they request the concise style again.

This style is modified from [Caveman v4.1.0](https://github.com/JuliusBrussee/caveman/tree/v4.1.0),
Copyright 2026 Julius Brussee; see `.github/skills/caveman/NOTICE` for source and license
notices. It applies to conversational replies; remove it if the project no
longer wants concise-by-default agent responses.

## Shared agent instructions

`AGENTS.md` and `.github/copilot-instructions.md` contain the same project-wide
instructions. Keep both files aligned manually. Before updating them, inspect
both files and reconcile independent changes rather than overwriting them.

Manual synchronization keeps the supported formats consistent without a
repository script or workflow. This applies whenever shared instructions
change; replace it if automated synchronization is introduced.

## Bend workflow

When a project uses Bend or the user chooses it, follow
`.github/skills/use-bend/SKILL.md` when available. This opt-in workflow adds
reviewed laws and proofs without imposing Bend on other stacks. Remove it if
Bend support is no longer desired.

- Run `bend version` and `bend guide` at the start of Bend work; report a
  missing tool rather than assuming it is installed.
- Draft important rules as laws in `LAWS.bend` or the project's existing law
  file. Obtain user review before implementing or proving new laws. Never
  weaken accepted laws or their specification helpers without explicit approval.
- Prove the accepted laws in `PROOF.bend`, which imports `LAWS.bend`, or use
  the project's established law and proof files. Run `bend PROOF.bend` after
  relevant changes and before committing, or use the project's documented
  equivalent. Require exit status zero and `ALL PROOFS CHECK`; report missing
  laws or proof checks.
- Consider `bend PROOF.bend --verdict` for an additional kernel check. Proofs
  cover stated laws, not every behavior, and do not replace runtime tests.
- Read `bend guide shaders` before parallel or graphical work. Parallelize
  independent, balanced work where useful and verify the actual target.

## Session workflow

At the start of a session:

1. Confirm the working directory with `pwd`.
2. Read root `PROGRESS.md` and `docs/DECISIONS.md` when they exist. If the
   project keeps these files elsewhere instead, read those. Treat example or
   placeholder entries as examples, not current project state.
3. Read root `FEATURES.md` and choose the highest-priority unfinished feature
   when it exists. For other projects, use their actual feature record.
4. Review recent commits with `git log --oneline -5`.
5. Follow documented setup and startup commands when available. Run required
   smoke or end-to-end verification before new work and record unavailable checks.
6. Run `make check` when the target exists. Otherwise use the project's
   available verification commands and report what could not be checked. Fix
   a failing baseline before starting new feature work.
7. Continue the requested work. Use the progress file's next steps when they
   are relevant and describe actual project work.

Before ending a session:

1. Update the project's progress and feature records with completed work,
   remaining work, unresolved risks or blockers, and verification results.
2. Run `make check` when available, or the applicable documented checks.
   Report any missing or failing verification.
3. Commit completed, verified work as a complete logical operation with a
   descriptive message.
4. Leave the repository ready to follow its documented startup path.

## Required artifacts

For this repository:

- `FEATURES.md` is the source of truth for feature state.
- `PROGRESS.md` records session history and the current verified status.
- `session-handoff.md` is an optional compact handoff for larger sessions.

When adapting the harness, use the adopting project's actual artifact paths.

## Engineering workflow

- Break large goals into small design, implementation, review, and verification
  blocks. Build more complex work from verified blocks.
- Work on one feature at a time. Finish its end-to-end verification before
  starting another; keep changes within its scope unless a blocker requires a
  narrow supporting fix.
- Do not mark a feature complete just because code was added. Do not silently
  change verification rules during implementation.
- Record durable project knowledge in tracked files. Use separate branches or
  progress files for concurrent work to avoid conflicting writes. Prefer
  durable repository artifacts over chat summaries.
- Keep the project's feature list, such as `FEATURES.md` or
  `docs/features.md`, when it uses one. Only one feature may be active at a
  time. Its verification command must pass before it is marked passing.
- Feature state is updated by the verification script, not by an agent. If the
  script is unavailable, report the limitation rather than marking a feature
  passing manually.
- Consult project topic documents when applicable, including API design,
  database rules, and testing standards, if those documents exist.

## Definition of done

Code being written is not sufficient. A feature is complete only after its
required verification passes:

1. Syntax and static analysis.
2. Unit tests, then integration tests.
3. End-to-end or system-level verification of the user scenario and relevant
   runtime behavior.

Do not advance from a failed level to the next. Check relevant side effects,
startup readiness, and temporary-resource cleanup. Report missing checks or
failures rather than claiming completion. Record verification evidence in the
feature or progress record, and keep the standard startup path restartable.

For project initialization, document how to run and test the project, ensure
setup works from scratch, configure at least one passing test, and provide a
task breakdown with at least three tasks. Commit completed, verified work.

## Agent state and consistency

- **Atomicity:** Complete and verify a logical operation as a whole; do not
  commit a partial or abandoned operation.
- **Consistency:** Define verification predicates and run the applicable checks
  after each operation. Do not commit an inconsistent intermediate state.
- **Isolation:** Isolate concurrent agents with separate branches or progress
  records.
- **Durability:** Keep important project knowledge in tracked files rather than
  relying on conversation memory.

## Template examples

These are illustrations to adapt, not Veloce requirements or evidence that a
tool, file, feature, or test exists:

- Common project commands are `make setup`, `make dev`, `make test`, and
  `make check`.
- A Python project might use Python 3.11, FastAPI, PostgreSQL 15, OAuth 2.0,
  SQLAlchemy 2.0, pytest, mypy, and Ruff. Its checks might be:

  ```sh
  pytest tests/ -x
  mypy src/ --strict
  ruff check src/
  make check
  ```

- A React project might use Vitest, React Testing Library, ESLint, and
  Prettier. Authentication, user profiles, and search are example tasks, not
  requirements for every project.
- A project may document API architecture in `src/api/ARCHITECTURE.md`,
  database constraints in `src/db/CONSTRAINTS.md`, and topic guidance in
  `docs/api-patterns.md`, `docs/database-rules.md`, and
  `docs/testing-standards.md`.
