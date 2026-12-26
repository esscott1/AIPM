# AIPM Constitution

**Scope.** This constitution governs the AIPM codebase and AIPM's behavior only. It does not
govern the projects AIPM manages. Their project types and development rules live inside each
project: AIPM templates seed them when an AIPM task creates the project, and from then on the
project owns them. Adopted repos keep the rules they already have.

## Core Principles

Principles I–IV govern how AIPM is built. Principles V–X state what the AIPM software does and
never does.

### I. Human Merge to Main (NON-NEGOTIABLE)

Every pull request into AIPM's `main` MUST be merged by a human, the owner. No agent may merge
it, and no agent may change branch protection. Every change, docs included, reaches `main` only
through a pull request from a feature branch; nothing is committed directly to `main`.

Rationale: the owner is accountable for what AIPM is. Agents act through the owner's GitHub
sign-in, so GitHub alone cannot tell a human merge from an agent merge; this rule closes that gap.

### II. Spec-Driven Development

Each roadmap item MUST be built as one Spec Kit feature on its own `feat/<item>` branch. Every
spec MUST name the roadmap item and the `docs/architecture.md` sections it implements, and build
only what the roadmap's current phase holds. The owner runs every Spec Kit step on the AIPM repo;
no agent starts or approves one, including a team AIPM dispatches. A phase's exit
test MUST pass before the next phase starts. Doc-only changes and small fixes skip Spec Kit.

Rationale: the owner adopted Spec Kit to know exactly what AIPM does, what it will not do, and
how it does it.

### III. Tested

Every AIPM feature MUST ship with tests. Harness behavior is tested in Tier 1 against
`tests/fake_claude.py`; model behavior is evaluated in Tier 2 against real `claude -p`,
deliberately and never on a schedule. Evals land with the feature they test.

Rationale: AIPM's riskiest behavior is prose instructions to a model, which unit tests alone
cannot reach.

### IV. Docs Stay True

A change that alters the design MUST update `docs/architecture.md` in the same pull request; a
change that finishes a roadmap item MUST tick it in `docs/roadmap.md`; decisions and gotchas MUST
be recorded in `memory.md`. A conflict with either document is a mismatch to fix before coding.

Rationale: the docs are how the owner and every new session learn what AIPM is.

### V. Read-Only Over Projects

AIPM MUST NEVER write, commit, branch or merge in a managed repo. Every change to a managed repo
comes from a task dispatched to that project's team. Adoption only registers a repo in AIPM's own
state and changes nothing in the repo or its GitHub settings.

Rationale: the reviewer and the author are never the same session.

### VI. No Merges

AIPM MUST NEVER merge a pull request in any repo. It only approves or rejects a team's pull
request request.

Rationale: merging is a human decision in every repo AIPM touches.

### VII. Independent Review

When AIPM reviews a project, it MUST record its own assessment, on a different model, before the
team's report becomes readable. This is enforced in the plumbing, not by habit.

Rationale: a second opinion that has seen the first is an edit of it, not a second opinion.

### VIII. No Stored Credentials

AIPM MUST NEVER read, store or forward Claude or GitHub credentials. Teams run through the
unmodified `claude` CLI on the owner's claude.ai sign-in. Running a team on an API key requires
the owner to confirm twice in the PM session. `bypassPermissions` MUST NEVER be used.

Rationale: AIPM holds no secrets it could leak, and spending stays capped by the owner's plan.

### IX. Framework-Neutral

AIPM MUST NOT impose its own constitution or process on a managed project, and MUST NOT
reimplement or route around a project's framework. If a framework's gate blocks a task, the team
reports it rather than bypassing it. Changing a project's framework is a task dispatched to its
team. In a managed project, its team MAY run and approve that project's Spec Kit (or other
framework) steps itself, as the project's own rules allow; Principle II's owner-runs-every-step
rule applies only to the AIPM repo.

Rationale: AIPM manages projects that run any framework; each project owns how it is built.

### X. Bounded Jobs, Git as Truth

Every dispatched job MUST carry turn and token limits and end with a structured report. Git and
GitHub are the source of truth: AIPM MUST reconcile a project before dispatching to it and never
assume nothing changed.

Rationale: work done outside AIPM is normal, and every job's cost and outcome must be visible.

## Constraints

- The fleet server is Python 3.12+ and runs natively on Windows.
- Teams run as `claude -p` subprocesses of the unmodified `claude` CLI; no Agent SDK library.
- No API key, except as Principle VIII allows.
- Secrets and runtime state stay out of git: `projects.yaml`, `fleet/sessions.json`,
  `fleet/jobs/`, `fleet/queue.json`, `.env`.

## Development Workflow

- The feature cycle is `/speckit-specify`, `/speckit-clarify`, `/speckit-plan`,
  `/speckit-tasks`, `/speckit-analyze`, then `/speckit-implement` and `/speckit-converge` until
  converge adds nothing.
- `/speckit-plan` and `/speckit-analyze` check each feature against this constitution; a
  violation is fixed before coding.
- The pull request carries the spec folder, the code and tests, the roadmap tick and any
  `docs/architecture.md` update. The owner merges it (Principle I).

## Governance

This constitution overrides other AIPM practices. If it conflicts with `CLAUDE.md`,
`docs/architecture.md` or `docs/roadmap.md`, the conflict is resolved in a pull request that
brings them back into line. Amendments go through a pull request the owner merges, with a
semantic version bump: MAJOR for removing or redefining a principle, MINOR for adding a
principle or section or materially expanding guidance, PATCH for clarifications. Rules for the
projects AIPM manages are never added here (see Scope).

**Version**: 1.0.0 | **Ratified**: 2026-12-25 | **Last Amended**: 2026-12-25
