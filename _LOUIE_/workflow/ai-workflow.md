# LOUIE AI Workflow

## CRITICAL RULE

**NEVER implement directly without first:**

1. Creating a feature document
2. Showing the implementation plan
3. Receiving user confirmation

**NEVER start feature work without:**

1. Architecture and tech stack confirmed by user (`_LOUIE-output/architecture.md` + `_LOUIE-output/tech-stack.md`)

These rules apply ALWAYS, without exception.

---

## The Agent Chain

```
  Tom          Sophie        Leo          Nina         Max          Ava
(Analyst) → (Architect) → (Designer) → (Coder) → (Reviewer) → (Tester)
                              ↑
                              optional
                              (skip for backend-only)

Ivy (Muse) — runs independently, feeds ideas back to Tom
```

Only if the project profile is `game` (`_LOUIE-output/runbook.md` § Project Profile): Kai and Mira join this chain and content runs through `louie-content` — see `_LOUIE_/profiles/game/README.md`. Standard projects skip this paragraph.

### Agent Responsibilities

| Agent | Role | Produces |
|-------|------|----------|
| **Tom** (Analyst) | Requirements interview | `_LOUIE-output/implementations/[feature]/requirements.md` |
| **Sophie** (Architect) | Architecture + tech stack + runbook (initial) | `_LOUIE-output/architecture.md`, `_LOUIE-output/tech-stack.md`, `_LOUIE-output/runbook.md` |
| **Leo** (Designer) | UI/UX design | UI section in `[feature]/feature.md` |
| **Nina** (Coder) | Implementation + runbook updates + bugfix docs | Source code + `_LOUIE-output/implementations/[feature]/feature.md` (and `decisions.md` when an ADR is made) + bugfix docs + appended entries in `runbook.md` |
| **Max** (Reviewer) | Code review + runbook + bugfix coverage check | Review comments on `[feature]/feature.md` |
| **Ava** (Tester) | Test writing | Test files + coverage notes in `[feature]/feature.md` |
| **Ivy** (Muse) | Product ideation | Idea list for user consideration |

---

## Scenario 1: Starting a New Project

This is the full chain. Run every step in order.

### Step 1: Talk to Tom (Analyst)

```
Invoke _LOUIE_/agents/analyst.md

My idea: [describe your project or first feature]
```

Tom creates the feature folder and produces `_LOUIE-output/implementations/[feature]/requirements.md`.

### Step 2: Talk to Sophie (Architect)

```
Invoke _LOUIE_/agents/architect.md

Requirements are ready in _LOUIE-output/implementations/[feature]/requirements.md
```

Sophie produces `_LOUIE-output/architecture.md`, `_LOUIE-output/tech-stack.md`, and `_LOUIE-output/runbook.md`.

**CONFIRMATION GATE:** Review all three documents. No one proceeds until you approve.

### Step 3: Create Feature Document

Create `_LOUIE-output/implementations/[feature]/feature.md` using `_LOUIE_/templates/feature-template.md`. Fill in all sections based on the requirements and architecture.

**CONFIRMATION GATE:** Review the feature document and implementation plan. Confirm before coding.

### Step 4: Talk to Leo (Designer) — if the feature has UI

```
Invoke _LOUIE_/agents/designer.md

Feature folder: _LOUIE-output/implementations/[feature]/
```

Leo first proposes a UI direction and discusses it with you (a Proposal & Discussion Gate, same as Sophie's), then writes the finalized component structure and UX into `feature.md` after you approve. Skip this step for backend-only features.

### Step 5: Talk to Nina (Coder)

```
Invoke _LOUIE_/agents/coder.md

Feature folder: _LOUIE-output/implementations/[feature]/
```

Nina implements the feature, updates `feature.md` (and creates `decisions.md` if an ADR was made), and hands off to Max.

### Step 6: Talk to Max (Reviewer)

```
Invoke _LOUIE_/agents/reviewer.md

Feature folder: _LOUIE-output/implementations/[feature]/
Review the implementation.
```

Max reviews and provides feedback. If changes are needed, Nina fixes them before proceeding.

### Step 7: Talk to Ava (Tester)

```
Invoke _LOUIE_/agents/tester.md

Feature folder: _LOUIE-output/implementations/[feature]/
Write tests for the implementation.
```

Ava writes tests and provides a final ship/no-ship recommendation.

---

## Scenario 2: Adding a Feature to an Existing Project

Use `louie-feature`:

```
louie-feature
Add a notification system for real-time alerts.
```

This runs the full chain automatically — Tom interviews, Sophie evaluates fit with existing architecture, then feature doc → Leo → Nina → Max → Ava.

---

## Scenario 3: Extending an Existing Feature

Use `louie-extend`:

```
louie-extend user-authentication
Add OAuth2 support for Google and GitHub login.
```

A small extension (under ~50 lines, contained, nothing open) does not get the full chain: `louie-extend` hands it to the `louie-update` flow — slim Max review, scoped tests, one Change History line. `louie-update` escalates the other way when a change outgrows 50 lines.

---

## Scenario 4: Bug Fix

Use `louie-bugfix`:

```
louie-bugfix user-authentication
The password reset link expires immediately instead of after 24 hours.
```

Nina diagnoses and fixes, Max reviews, Ava adds a regression test.

---

## Scenario 5: Code Review

Use `louie-review`:

```
louie-review user-authentication
```

Max reviews against architecture, guidelines, and the feature document.

---

## Scenario 6: Importing an Existing Project

Use `louie-import` when adding LOUIE to a project that already has source code (and optionally v1-style docs at `docs/implementations/`):

```
louie-import
```

The command auto-detects mode:

- **Cold import** — no prior LOUIE-shaped docs. Sophie scans the codebase to infer architecture, tech stack, runbook, and discovered features. Tom interviews to fill gaps (project goal, target users, acceptance criteria).
- **v1-docs import** — `docs/implementations/overview.md` plus per-feature `*.md` siblings exist. Sophie still scans the code; v1 docs are translated into LOUIE feature docs. Tom asks only what's missing.

In both modes, discovered features are written with status **Implemented** (the running code is the source of truth). After Sophie + Tom finish, the standard architecture confirmation gate applies.

`louie-import` does not run Leo, Nina, Max, or Ava. It is a documentation pass — no source code is modified. After it completes, the project behaves like one that went through `louie-setup` plus several rounds of `louie-feature`.

The init scripts (`_LOUIE_/setup/<tool>-init.{sh,bat}`) detect existing projects and recommend running `louie-import` after install.

---

## Scenario 7: Evaluating a Codebase Against LOUIE Standards

Use `louie-evaluate` when you want a whole-codebase quality assessment — handed a project from another dev or AI, or auditing your own for accumulated dead code, duplication, and needless abstractions:

```
louie-evaluate
```

Restrict scope to a subpath:

```
louie-evaluate src/api
```

The command auto-detects mode on `_LOUIE-output/architecture.md` presence:

- **LOUIE mode** — uses the project's own `architecture.md` / `runbook.md` / `tech-stack.md` plus `coding-guidelines.md` as the lens. Sophie's structural pass is skipped.
- **Non-LOUIE mode** — Sophie does a light structural pass into `_LOUIE-output/evaluation/codebase-map.md`; Max evaluates against `coding-guidelines.md` only, then recommends `louie-import` for full tracking.

Max produces persistent findings in `_LOUIE-output/evaluation/` (`summary.md`, `findings.md`, plus `code-quality.md` / `dead-code.md` / `dry-violations.md` / `over-engineering.md`), tiered Critical / Should Fix / Suggestions with stable IDs. The findings survive across sessions.

Phase 2 is an optional apply loop — **walkthrough** (default, per-finding apply/modify/skip/defer/quit), **apply-all** (every finding, all tiers, unattended with a failure pause), or **no** (exit, files saved). Applied changes route through the existing gated flows (`louie-bugfix` for real bugs, `louie-update` for small cleanups), so the Three Critical Rules stay intact.

It reuses Sophie + Max + Nina (apply-time only) — no Leo, Ava, Tom, or Ivy. See `_LOUIE_/commands/louie-evaluate.md` for the full procedure.

---

## Scenario 8: Product Ideation

Use `louie-ideate`:

```
louie-ideate
I think the dashboard could be more useful. What ideas do you have?
```

Ivy suggests ideas. At the end she'll offer to sort each one: **pursue now** (run `louie-feature` to build it), **save to the roadmap** (capture in `_LOUIE-output/roadmap.md` for later), or **drop**.

---

## Scenario 9: Capture an Idea Without Committing

Use `louie-roadmap` when you want to write a bigger change / epic down without kicking off a full feature chain. Captured ideas live in `_LOUIE-output/roadmap.md` (created at `louie-setup`) — pre-feature-folder, no requirements, no architecture eval. The roadmap is for epics, not every feature — routine features go straight through `louie-feature` and are tracked in `implementations/overview.md`. Restatus or edit entries with `louie-roadmap-change`.

```
louie-roadmap add "CSV import for recipes"
```

When you're ready to build a captured idea, promote it:

```
louie-roadmap promote R-007
```

Promotion delegates to `louie-feature --from-roadmap R-007`, which seeds Tom with the captured notes and runs the full chain. The roadmap entry moves from `## Captured` to `## Promoted` with a back-link to the new feature folder.

This is distinct from `implementations/overview.md` — "Planned" features there already have a folder, requirements, and architecture evaluation. Roadmap entries earn that during promotion.

---

## Scenario 10: Resuming After a Break

Use `louie-continue` when you stopped mid-feature — closed the laptop, restarted the machine, opened a fresh session — and want to pick up where you left off:

```
louie-continue
```

It reconstructs *where you stopped* from artifacts on disk + git, **not** from chat history (a command can't recover past conversations). It finds in-progress work via the overview's `Status: In Development` rows (features) and git's uncommitted diff / branch (bugfix + extend), reads the feature's `feature.md` breadcrumbs (Status, Implementation Plan phases, Open Questions, last Change History line) and the git state, infers which chain step is next, and proposes the single next action before continuing through the normal gates. If several things are in flight, it asks you to pick (structured choice). On runtimes with native session-resume (e.g. Claude Code's `claude --resume`), it also *suggests* that as an optional way to restore the original conversation — but it has already rebuilt the state from your files.

---

## Scenario 11: Driven by an Autonomous Agent (Agentic Mode)

When LOUIE is operated by an autonomous agent (an orchestrator with no human answering prompts), the chain commands accept `--agentic`:

```
louie-feature --agentic
Add CSV export to the reports page. Users: account admins. Done when ...
```

Agentic mode implies auto-pilot, replaces Tom's interview with an **evidential gate** against the task spec (low-stakes gaps become documented assumptions; scope-defining gaps halt the run), resolves every remaining gate without prompting, and ends in a **run report** (`_LOUIE-output/implementations/<feature>/run-report.md`) with a machine-readable status: `completed` / `needs-human` / `blocked`. It never merges, never creates a branch, and never runs `louie-setup` — a human reviews the report and diff afterward. Read `_LOUIE_/workflow/agentic-mode.md` for the full contract, including the task-shape routing table and how it composes with `louie-from-source`.

---

## Scenario 12: Building the Queue Unattended (One Fresh Session per Feature)

After `louie-setup` left several features `Planned`, you do not have to babysit each one — and you do not have to copy a "continue" prompt into a fresh chat after every phase. From the project root:

```
bash _LOUIE_/tools/louie-run.sh --once    # one session, see how it goes
bash _LOUIE_/tools/louie-run.sh           # the whole queue
```

The script starts a **new** non-interactive session of your AI tool, which runs `louie-continue --agentic`: pick the next ready feature, build it through Tom → Sophie → Leo → Nina → Max → Ava, commit, write a run report and `_LOUIE-output/run-status.md`, exit. The script reads the status file and starts the next session — a fresh context every time, because the files are the memory. A feature that needs you (a real decision, or operator facts such as a registry or target hardware) is parked while unrelated features keep building; the script stops when nothing else can proceed (`needs-human`, every parked question printed), on `blocked`, `done`, a crash, or the `--max-runs` cap. Max reviews at the project's review mode, raised to `auto-fix-all` when unset. Nothing is ever merged; you review the run reports and the diff afterwards. `--unit phase` makes each session finish one implementation phase instead of a whole feature when features are large. Contract and per-tool details: `_LOUIE_/workflow/agentic-mode.md` § Unattended loop.

**As a run task.** When the build covers a chosen set of features and needs steps around it, develop the idea with the AI and say "add this as a runner task that executes the sub-tasks" — or type `louie-spec-run`. That writes the run spec without building anything (`_LOUIE_/templates/run-template.md`) and, with a source adapter, files it as a `run` task whose description is the spec. Then open a new session:

```
louie-from-source 42         # or: louie-run _LOUIE-output/runs/<slug>.md
```

That session is the orchestrator: it does the `[human]` / `[agent]` steps before the build, starts the script with `--only <sub-tasks>`, waits, brings parked questions to you, does the steps after (live acceptance), and writes a resolution on every task. Every sub-task is built in its own fresh session; nothing is closed or merged. Details: `_LOUIE_/commands/louie-run.md`.

---

## All Commands

| Command | What it does |
|---------|-------------|
| `louie-setup` | Initialize a new project (Tom interviews, Sophie architects) |
| `louie-import` | Import an existing project (cold or v1 docs) into LOUIE |
| `louie-migrate` | Migrate an old-layout LOUIE project to per-feature folders |
| `louie-feature` | Add a new feature (full chain: Tom → Sophie → Leo → Nina → Max → Ava) |
| `louie-extend` | Extend an existing feature |
| `louie-update` | Quick change (< 50 lines, auto-escalates to `louie-extend`) |
| `louie-bugfix` | Diagnose and fix a bug |
| `louie-continue` | Resume in-progress work after a break (checkpoint-first, else reconstruct from artifacts + git) |
| `louie-status` | Read-only project snapshot — features by status, open questions, stale docs, recent fixes |
| `louie-review` | Code review by Max |
| `louie-review-doc` | Review + fix + update docs in one flow |
| `louie-evaluate` | Assess a whole codebase against LOUIE standards; persistent findings + optional step-by-step apply loop |
| `louie-review-mode` | View or change the project review mode (manual / auto-fix-critical / auto-fix-all) |
| `louie-branch-mode` | View or change the project branch mode (current / ask) |
| `louie-autopilot-mode` | View or change the per-command auto-pilot mode (run the chain unattended after plan approval) |
| `louie-language` | View or change the project language (conversation language + document language) |
| `louie-profile` | View or change the project profile (standard / game) |
| `louie-content` | Write story, dialogue, and level content (game profile only) |
| `louie-test` | Write or improve tests with Ava |
| `louie-doc` | Update documentation and generate a commit message |
| `louie-ideate` | Brainstorm ideas with Ivy |
| `louie-roadmap` | Capture bigger changes (epics) in `_LOUIE-output/roadmap.md`; promote one to a full feature when ready |
| `louie-roadmap-change` | Change a roadmap entry (status / notes / effort; defer / drop) |
| `louie-recipe` | Browse or load a reusable recipe (settings, auth, Docker, etc.) |
| `louie-update-framework` | Update LOUIE to the latest version |
| `louie-from-source` | Fetch a task from a source adapter and route it to the right command |
| `louie-run` | Execute a run spec: build its features unattended from one orchestrator session (steps before/after, fresh session per sub-task) |
| `louie-spec-run` | Write a run spec (run task) from the conversation — plans an unattended run, builds nothing |

Command definitions live in `_LOUIE_/commands/`.

---

## Workflow Diagram

```
New Requirement
      │
      ▼
Tom (Analyst) ─── interview ──→ requirements.md
      │
      ▼
Sophie (Architect) ─── evaluate ──→ architecture.md + tech-stack.md + runbook.md
      │                              (first run or update)
      ▼
  ┌─────────────────┐
  │ CONFIRMATION     │
  │ GATE             │
  │ User approves    │
  │ architecture     │
  └────────┬────────┘
           ▼
Create Feature Document (from template)
           │
           ▼
  ┌─────────────────┐
  │ CONFIRMATION     │
  │ GATE             │
  │ User approves    │
  │ feature doc      │
  └────────┬────────┘
           ▼
Leo (Designer) ─── if UI ──→ component design
           │
           ▼
Nina (Coder) ─── implement ──→ source code + updated feature doc
           │
           ▼
Max (Reviewer) ─── review ──→ feedback (loop back to Nina if needed)
           │
           ▼
Ava (Tester) ─── test ──→ test files + ship recommendation
           │
           ▼
        Done
```

---

## Documentation Structure

```
_LOUIE_/                          ← The framework (you are here)
├── agents/                       ← Agent definitions
├── templates/                    ← Output templates
├── guidelines/                   ← Coding rules
├── workflow/                     ← This document + handoff protocol
├── setup/                        ← Deployment & kickoff
└── tools/                        ← louie-run.sh — the unattended loop (one fresh session per feature)

_LOUIE-output/                    ← Agent-produced artifacts
├── architecture.md               ← Sophie's output (design)
├── tech-stack.md                 ← Sophie's output (build-time)
├── runbook.md                    ← Sophie's output (run-time); Nina appends
├── roadmap.md                    ← bigger changes / epics list; created at setup
├── run-status.md                 ← gitignored handoff written by --agentic runs, read by louie-run.sh
├── implementations/              ← One folder per feature + slim overview
│   ├── overview.md               ← slim index of all features
│   └── [feature]/
│       ├── feature.md            ← Nina's output (the implementation doc)
│       ├── requirements.md       ← Tom's output (requirements for this feature)
│       ├── decisions.md          ← feature-scoped ADRs; created when needed
│       └── bugfixes/
│           └── YYYY-MM-DD-<slug>.md   ← one file per per-feature bug fix
└── bugfixes/                     ← Cross-project bug-fix index + cross-cutting fixes
    ├── overview.md
    └── YYYY-MM-DD-<slug>.md      ← bug fixes touching multiple features
```

---

## Tips

### DO
- **Be specific:** "User login with email/password and OAuth" not "add auth"
- **Give context:** "This extends the existing dashboard" not "add a chart"
- **Trust the chain:** Let each agent do their job — don't skip steps
- **Review at gates:** The two confirmation gates exist to catch mistakes early

### DON'T
- **Don't skip Tom:** Even "simple" features benefit from clear requirements
- **Don't code without a feature doc:** This is the #1 rule
- **Don't bypass confirmation gates:** A few minutes of review saves hours of rework
- **Don't clutter the overview:** Only feature list + status in `overview.md` — details go in feature docs
