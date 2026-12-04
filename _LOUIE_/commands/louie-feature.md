# louie-feature

When the user says **`louie-feature`**, follow this procedure to add a new feature to the project.

> **Auto-pilot:** before Step 4, resolve whether this run is unattended (see `## Auto-Pilot` at the bottom). It changes where the approval gate sits and whether Steps 5–12 stop for the user. The Procedure below is the **step-by-step (manual)** flow; the Auto-Pilot section describes how it reshapes.

> **Agentic:** invoked with `--agentic` (an autonomous agent is driving, no human can answer prompts)? Read `_LOUIE_/workflow/agentic-mode.md` first and see `## Agentic` at the bottom — auto-pilot is implied, gates resolve without prompting, and the run ends in a run report instead of a chat summary.

## Procedure

1. **Read project context:**
   - Read `_LOUIE-output/architecture.md`, `_LOUIE-output/tech-stack.md`, and `_LOUIE-output/runbook.md`
   - Read `_LOUIE-output/implementations/overview.md` if it exists
   - Read `_LOUIE_/workflow/ai-workflow.md` for the workflow
   - **Resolve the project profile** from the runbook's `## Project Profile` section (absent = `standard`) and pass it to every agent invoked below. In a `standard` project, skip every step marked "Only if the profile is `game`".

2. **Check prerequisites:**
   - If `_LOUIE-output/architecture.md` does not exist, tell the user: "No architecture defined yet. Run `louie-setup` first to set up the project foundation, or `louie-import` if this is an existing project with source code already in place."
   - Do not proceed without architecture and tech stack in place.
   - If `_LOUIE-output/runbook.md` is missing on a project that has architecture (legacy LOUIE project), suggest the user generate it via Sophie before proceeding — or proceed and ask Sophie to bootstrap one based on the existing architecture.

3. **Resolve the feature seed:**
   - If invoked with `--from-roadmap <id>` (or via `louie-roadmap promote <id>`): read `_LOUIE-output/roadmap.md`, locate the entry under `## Captured`, and use its Notes (plus Title) as the seed for Tom. If the ID doesn't exist or is already under `## Promoted`, stop and tell the user. Skip the "what feature?" question — the entry *is* the description.
   - Otherwise, if the user already provided a description alongside the command, proceed directly.
   - Otherwise, if `_LOUIE-output/roadmap.md` exists and has Captured entries, offer them: "There are N captured ideas in the roadmap — want to promote one? Run `louie-roadmap promote <id>`. Otherwise, what feature would you like to add?"
   - Otherwise, ask: "What feature would you like to add? A brief description is fine — Tom will dig into the details."

4. **Invoke Tom (Analyst):**
   - **Shortcut:** if a `requirements.md` for this feature already exists (typically because `louie-setup` captured it in the initial split), skip Tom entirely. Re-read it and confirm with the user that it's still accurate — this is a content-carrying gate: first present a compact digest of the requirements **in chat as a normal message** and end the turn; ask for confirmation only in the next response, skipping the dialog if the user's reply already decides (two-turn gate — see `_LOUIE_/guidelines/interaction-guidelines.md` § Content first, choice second). Never ask "still accurate?" about a document the user hasn't just seen. Then go to Step 5.
   - Otherwise: read and follow `_LOUIE_/agents/analyst.md`.
   - Tom interviews the user, then runs the **Scope Split Gate** (analyst.md § Step 4a). If the request actually covers multiple capabilities (e.g. "add login + profile editing + admin panel"), Tom splits it into multiple feature folders, each with its own `requirements.md` and its inter-feature dependency edges (recorded in the `Depends on` column + each `feature.md` Metadata `Dependencies:`).
   - **Which features to build now:** by default, confirm which single feature to take through Steps 5–12 first; the others stay `requirements.md`-only until the user runs `louie-feature` for them (today's behavior). **Batch option:** the user may approve the whole split to build in one run — see `## Batch Mode` below. On a capable runtime under auto-pilot, independent features then run concurrently; otherwise they run as a dependency-ordered queue.
   - Tom creates each feature folder `_LOUIE-output/implementations/<feature-name>/` and writes its `requirements.md`.

4b. **Only if the profile is `game` — invoke Kai (Game Designer) for features with gameplay rules:**
   - Skip for features without gameplay rules (e.g. a settings menu with no rule logic) and for content (content goes through `louie-content`, never through this command).
   - Read and follow `_LOUIE_/profiles/game/agents/game-designer.md` in **Mode B**. Kai proposes the rules and key numbers, then writes `_LOUIE-output/implementations/[feature-name]/mechanics.md` (and updates `game-design/balancing.md` / `systems/`) after the user approves. Sophie and the feature doc build on it.

5. **Invoke Sophie (Architect) — evaluation:**
   - Read and follow `_LOUIE_/agents/architect.md`
   - Sophie evaluates whether the new feature fits the existing architecture
   - If yes: Sophie writes a brief handoff note, no document changes needed
   - If no: Sophie proposes minimal updates, gets user confirmation, updates docs

5b. **Only if the profile is `game` — invoke Mira (Narrative Designer) when the feature needs narrative data:**
   - Only for features that consume story content (e.g. a support system, a codex, dialogue choices). Skip otherwise.
   - Read and follow `_LOUIE_/profiles/game/agents/narrative-designer.md` in **Mode B**. Mira defines the content schema (in `mechanics.md` § Content Schema, or a short section of `feature.md` when there is no `mechanics.md`) and registers the flags the feature reads and writes in `_LOUIE-output/story/flags.md`. She writes no scenes here — those come later via `louie-content`.

6. **Create feature document:**
   - Create `_LOUIE-output/implementations/[feature-name]/feature.md` using `_LOUIE_/templates/feature-template.md`
   - Fill in all sections based on `[feature-name]/requirements.md` and the architecture
   - **Only if the profile is `game`:** also base it on `[feature-name]/mechanics.md` if Kai wrote one — reference it from `## Requirements Reference`; don't copy its rules or numbers into `feature.md`.
   - **Annotate the Implementation Plan phases** with `[Depends: none|<phase-nrs> | Files: <globs>]` (template § Implementation Plan has the rules). Derive the `Files:` write scopes from the architecture's folder structure; keep the glob lists small. An integration phase that depends on several others is normal — don't contort the plan to avoid it. Nina validates these annotations before implementing.
   - Update `_LOUIE-output/implementations/overview.md` — add the feature to the **Features** table with `Status: Planned`. Document column links to `implementations/[feature-name]/feature.md`. (Tom may already have added it during setup; if so, leave it as `Planned`.)
   - **If this run was seeded `--from-roadmap <id>`:** move the entry from `## Captured` to `## Promoted` in `_LOUIE-output/roadmap.md`. Preserve the original `Created` and `Notes`. Set `Status: In Progress` and add `Promoted: YYYY-MM-DD → _LOUIE-output/implementations/[feature-name]/`. If the `## Promoted` section is showing the placeholder `_No ideas promoted yet._`, remove that line first. Update the `Last Updated:` line at the top of the roadmap file. (Equivalent to `louie-roadmap-change <id> status "In Progress"`.)

7. **Confirmation gate:**
   - Present the feature document and implementation plan **in chat as a normal message** — a compact digest (key sections, phases, scope), with a pointer to the full `feature.md`. The file write alone is **not** a presentation; its result renders collapsed.
   - **End the turn after presenting.** Ask for explicit confirmation (short, self-contained question) only in the next response — a structured-choice dialog hides anything sharing its response, even a short summary. Skip the dialog if the user's reply already decides (two-turn gate — see `_LOUIE_/guidelines/interaction-guidelines.md` § Content first, choice second). Wait before coding.
   - **Under auto-pilot this gate is already satisfied** at the plan-agreement gate (see `## Auto-Pilot`): the user approved the plan at Tom's playback, and `feature.md` is its faithful write-up. Don't re-ask — narrate that the plan was written and continue.

8. **Branch handling (branch mode):**
   - Read the `## Branch Mode` section of `_LOUIE-output/runbook.md`. If absent or unset, treat the mode as `current`.
   - `current` (default): stay on the current branch (including `main`). Do not create a branch and do not prompt.
   - `ask`: ask the user "Create a new `feature/<feature-name>` branch for this feature, or work on the current branch (`<current-branch>`)?" If they choose a branch, create and switch to `feature/<feature-name>`; otherwise continue on the current branch.
   - In **either** mode, if the user already asked for a branch (in their command or earlier in the conversation), create and switch to `feature/<feature-name>` without re-asking.
   - See `_LOUIE_/commands/louie-branch-mode.md` to change the project-wide setting.

9. **Invoke Leo (Designer) — if the feature has UI:**
   - Read and follow `_LOUIE_/agents/designer.md`
   - Leo first presents a lightweight UI proposal and discusses it with the user (Proposal & Discussion Gate, same as Sophie). He only writes the design into `feature.md` after explicit approval.
   - Skip this step for backend-only features

10. **Invoke Nina (Coder):**
    - Set the feature's row in `_LOUIE-output/implementations/overview.md` to `Status: In Development` before coding starts.
    - Read and follow `_LOUIE_/agents/coder.md`
    - Nina implements the feature and updates the feature document (including its `feature.md` Status checkboxes)
    - **On a capable runtime under auto-pilot**, independent work packages (plan phases with met `Depends:` and disjoint `Files:`) may run as concurrent Nina subagents per `_LOUIE_/guidelines/execution-guidelines.md` § Within-feature parallel runs. Manual mode and sequential runtimes: phases run in dependency order, exactly as written.

11. **Invoke Max (Reviewer):**
    - Read and follow `_LOUIE_/agents/reviewer.md`
    - If changes are needed, Nina fixes them before proceeding

12. **Invoke Ava (Tester):**
    - Read and follow `_LOUIE_/agents/tester.md`
    - Ava writes tests and gives a ship recommendation
    - Tests run in scope through the whole chain (`_LOUIE_/guidelines/execution-guidelines.md` § Test Scope). Step-by-step only: after the final summary, in the next response, offer **Run the full suite now** / **Continue without it**. On auto-pilot, do not offer it and do not run it
    - **Overlap (optional, auto-pilot + capable runtime):** Max (11) and Ava (12) may be dispatched together after Nina — Ava starts from `feature.md` + `requirements.md`, then folds Max's "Key concerns" into a top-up pass; if Max requires fixes, Ava's suite re-runs against the fixed code. See `_LOUIE_/guidelines/execution-guidelines.md` § Reviewer/Tester Overlap. Default and manual mode: serial, Max then Ava.

13. **Sync overview + roadmap status:**
    - **Overview:** set the feature's row in `_LOUIE-output/implementations/overview.md` to `Status: Tested` if Ava wrote tests and they pass, otherwise `Status: Implemented`. This must match the `feature.md` checkboxes Nina/Ava ticked — they are the source of truth; the overview Status mirrors them. Update the `Last Updated:` line.
    - **Roadmap (only if this feature came from a roadmap entry):** if this run was seeded `--from-roadmap <id>`, the epic may now be complete — but an epic can span several features. **Ask, don't assume** — present as a structured choice (structured-choice tool if available, else a lettered list; see `_LOUIE_/guidelines/interaction-guidelines.md`): "This feature is done. Is the roadmap epic `<id>` complete?" Options: "Complete — mark it Done" / "More features to come — keep it In Progress". On "complete," run `louie-roadmap-change <id> status Done`; otherwise leave it `In Progress`. Skip this bullet for features not linked to a roadmap entry.

## Batch Mode

When Tom's Scope Split produced several features, the user can approve the whole set to build in one run instead of re-invoking `louie-feature` per feature. Trigger: the user says so at the split (or passes `louie-feature --batch`).

- **Agreement:** the split playback *is* the batch plan-agreement gate — the user approves (or trims) the set in one sitting. Under auto-pilot that approval starts the run; in manual mode each feature's own gates still apply as its chain reaches them.
- **Ordering:** build features whose dependencies (`Depends on` column) are satisfied first. On a capable runtime under auto-pilot, independent features run **concurrently** as separate chain segments (Sophie → feature doc → Nina → Max → Ava each), per `_LOUIE_/guidelines/execution-guidelines.md` § Across-feature parallel runs; cap 3–4 in flight. Otherwise, a dependency-ordered queue — one feature at a time.
- **Per-feature Steps 5–13** run for each feature exactly as written (including the within-feature package loop at Step 10). Overview Status advances per feature.
- **Summaries:** one pre-merge summary per feature as its chain finishes (batch-grouped for whatever finished together). Merge stays a per-feature user gate (Critical Rule #3), never parallel — under `ask` branch mode, one branch per feature with sequential merges.
- **Sequential-runtime / manual fallback:** the dependency-ordered queue is the baseline; no feature blocks on an unrelated one, and nothing runs unattended that wouldn't under a single-feature run.

## Auto-Pilot

Auto-pilot lets the chain run unattended after the user approves the plan, stopping only at a final pre-merge summary. See `_LOUIE_/commands/louie-autopilot-mode.md` and `_LOUIE-internals/autopilot.md`.

**Resolve the mode at the start of the run** (resolution order):
1. **Per-call flag** — `louie-feature --auto` or `louie-feature --manual` wins for this run (doesn't change the stored setting).
2. **Persistent setting** — read `_LOUIE-output/runbook.md` `## Auto-Pilot`, the `feature:` value. If absent/unset, treat as `off`.
3. **Inline at the gate** — if `off` and no flag, the gate below offers the choice: for this one run, or for the whole project from now on (which writes the persistent setting, so the question is not asked again).

**The plan-agreement gate** (this is where the human checkpoint moves to):
- It sits at **Tom's playback confirmation in Step 4** — the moment the user says "looks good" to the agreed scope/approach, *before* `feature.md` is written. By then the plan is a faithful transcription of the discussion, so this is the approval; Step 7's gate is not a second one.
- **Auto-pilot off (default):** after Tom's playback is confirmed, present a structured choice in its own response (two-turn gate — the playback content was the prior turn): **Continue step-by-step** / **Auto-pilot the rest of this feature** / **Auto-pilot always in this project**. ("Revise" is already handled by Tom's playback loop.) On step-by-step, run the Procedure as written. On auto-pilot, engage the unattended run below for this one feature.
- **"Auto-pilot always in this project":** ask one follow-up structured choice for the scope — **All commands** (`feature`, `extend`, `update`, `bugfix`; listed first) / **Only feature and extend** (the chains with plan gates; `update` and `bugfix` keep their review prompt) / **Choose per command** (multi-select of the four). Set the chosen commands to `on` in `_LOUIE-output/runbook.md` `## Auto-Pilot`, leave the others as they are, and bump `Set:` to today (create the section if missing — placement as in `louie-autopilot-mode.md` step 3). Confirm in one line naming the result, e.g. `Auto-pilot is now on for this project: feature on, extend on, update off, bugfix off — change it anytime with louie-autopilot-mode.` Then engage the unattended run for this feature — also when the user left this command itself out of the selection (they chose auto-pilot for this run; the gate will ask again next time). For every command now `on`, the persistent setting applies and this choice is not offered again.
- **Auto-pilot on:** Tom's confirmed playback proceeds straight into the unattended run — no second confirmation (a re-confirm would re-introduce the gate auto-pilot removes).
- **Resolve branching here too:** if branch mode is `ask`, ask the branch question at this gate (alongside the step-by-step/auto-pilot choice, or as part of engaging auto-pilot) so the run has no mid-chain prompt. Auto-pilot never auto-creates a branch.

**The unattended run** (rest of Step 4 through Step 12, when auto-pilot is engaged):
- Tom finishes writing `requirements.md` (end of Step 4, right after the confirmed playback), then `feature.md` is written at Step 6 — both as automated steps, no separate approval. `feature.md` is never skipped — it's the source of truth later commands read.
- Sophie evaluates (Step 5): auto-applies minimal/mechanical changes and narrates; **pauses on a material architecture change** (see `architect.md` § Auto-Pilot).
- Leo (Step 9, if UI): picks and writes the recommended direction, narrates; **pauses on a fundamentally different UX** (see `designer.md` § Auto-Pilot).
- Only if the profile is `game` — Kai (Step 4b) and Mira (Step 5b) write what follows from the agreed requirements and narrate; **balance, feel, and creative forks always pause** (see their § Auto-Pilot in `_LOUIE_/profiles/game/agents/`). Under `--agentic` such a fork halts with `status: needs-human`.
- Nina (Step 10) implements — on capable runtimes, independent work packages run concurrently (see `_LOUIE_/guidelines/execution-guidelines.md`; a deviation-tripwire hit in one package pauses that package, siblings finish, no new dispatch until resolved). Max (Step 11) runs the **`auto-fix-critical`** loop (auto-pilot raises the floor — see `reviewer.md`). Ava (Step 12) tests.
- Each agent **narrates its output in chat** as it goes — auto-pilot suppresses *blocking*, not *visibility*.

**Hard stops that survive auto-pilot:**
- **The deviation tripwire** — if writing the plan, Sophie's eval, or the phase breakdown materially diverges from what was agreed (non-trivial arch change, an undiscussed phase, scope clearly larger than the conversation implied, a fundamentally different UX), **pause** and surface the fork (content-first, two-turn gate). It's a judgment call; when unsure, pause.
- **The merge-to-main gate** (Critical Rule #3). Auto-pilot **always stops before merge** with a final summary: what was built, Sophie's decision, Leo's direction (if any), Max's review outcome (rounds + deferred Suggestions), Ava's result + ship recommendation, the test scope that ran (and that the full suite did not), files changed, and the merge decision left to the user. Auto-pilot is always scoped: no full-suite run and no full-suite question (`_LOUIE_/guidelines/execution-guidelines.md` § Test Scope). Never auto-merge.
- Then complete Step 13 (sync overview + roadmap) as usual.

## Agentic

When invoked with `--agentic`, an autonomous agent is driving and nobody can answer a prompt mid-run. Full contract: `_LOUIE_/workflow/agentic-mode.md`. On top of the Auto-Pilot unattended run above:

- **Auto-pilot is implied `on`** for this run (per-run effective value; ignore the runbook setting and never offer the inline choice). `--agentic --manual` is a contradiction — stop and say so.
- **Max runs at the project's review mode, raised to `auto-fix-all` when it is `manual` or unset** (an explicit `auto-fix-critical` is honoured) — see `_LOUIE_/workflow/agentic-mode.md` § What happens during the run. The runbook setting is read, never edited.
- **Prerequisite check hardens:** if `architecture.md` / `tech-stack.md` are missing (Step 2), write a run report with `status: blocked` pointing at `louie-setup` / `louie-import` and stop — setup never runs agentically.
- **Tom runs the evidential gate** instead of an interview (see `analyst.md` § Agentic): checklist mapped against the task input; low-stakes gaps become `requirements.md` § Assumptions; scope-defining gaps end the run with `status: needs-human`. A scope split builds the first feature and lists the rest as follow-up tasks in the run report.
- **The deviation tripwire halts instead of pausing to ask:** write the fork into the run report (`status: needs-human`, `Pending decision:` filled), leave the work committed and resumable via `louie-continue`, and stop.
- **Branch mode `ask` resolves to `current`** — never create a branch unless the invocation explicitly requested one.
- **The terminal summary becomes a run report** at `_LOUIE-output/implementations/<feature>/run-report.md` (template: `_LOUIE_/templates/run-report-template.md`) with `status: completed`. Narrate in chat as usual too — chat is free; the file is the contract. The merge gate is unchanged: work stays unmerged, the decision is the human's.
- **`--unit phase` (set by the unattended loop) ends the run at the next unit boundary** — after `feature.md` is written, after one Implementation Plan phase is ticked and committed, or after Max + Ava — instead of running the whole chain. Unit definitions: `_LOUIE_/workflow/agentic-mode.md` § Unattended loop. Without the flag the run finishes the feature.
- **Last action of every agentic run: write `_LOUIE-output/run-status.md`** (`Status`, `Next`, `Report`, `Pending decision`, `Written` — format in `_LOUIE_/workflow/agentic-mode.md` § Run status), after the run report and the commit. The unattended loop reads nothing else.

## Usage

```
louie-feature
```

or unattended after the plan is agreed:

```
louie-feature --auto
```

or with a description upfront:

```
louie-feature
Add user authentication with email/password login, session management,
and a password reset flow.
```

or seeded from a roadmap entry:

```
louie-feature --from-roadmap R-007
```

or building a whole scope split in one run (see `## Batch Mode`):

```
louie-feature --batch
```

or driven by an autonomous agent (no human in the loop — see `_LOUIE_/workflow/agentic-mode.md`):

```
louie-feature --agentic
Add CSV export to the reports page. Users: account admins. Done when ...
```
