# louie-extend

When the user says **`louie-extend`**, follow this procedure to extend an existing feature.

> **Reset context before you start.** Ignore any framing from prior work in this session (bugfix mode, update mode, etc.). You are extending a feature. Verify the target against the steps below — don't trust your prior mental model of what the target is.

> **Small extension?** Step 5a hands an extension under ~50 lines to the `louie-update` flow instead of the full chain.

> **Auto-pilot:** before Step 6, resolve whether this run is unattended (see `## Auto-Pilot` at the bottom). It moves the approval gate to Tom's playback and lets Steps 7–10 run without stopping. The Procedure below is the **step-by-step (manual)** flow.

> **Agentic:** invoked with `--agentic` (an autonomous agent is driving, no human can answer prompts)? Read `_LOUIE_/workflow/agentic-mode.md` first and see `## Agentic` at the bottom.

## Procedure

1. **Read project context:**
   - Read `_LOUIE-output/architecture.md`, `_LOUIE-output/tech-stack.md`, and `_LOUIE-output/runbook.md`
   - Read `_LOUIE-output/implementations/overview.md` to see existing features
   - **Resolve the project profile** from the runbook's `## Project Profile` section (absent = `standard`) and pass it to every agent invoked below. In a `standard` project, skip every step marked "Only if the profile is `game`".

2. **Identify the feature to extend:**
   - If the user specified which feature alongside the command, find its folder at `_LOUIE-output/implementations/[feature-name]/`
   - If not, show the list of existing features from `overview.md` and ask: "Which feature would you like to extend?"

3. **Precondition check — is this actually a feature?**
   - The target **must** be a feature folder containing `feature.md` at `_LOUIE-output/implementations/[feature-name]/feature.md`
   - If `feature.md` does not exist for the named target, STOP and do not improvise. Check what the name actually matches:
     - **Matches only a bugfix doc** (e.g. `_LOUIE-output/bugfixes/<date>-<name>.md` or `implementations/<other>/bugfixes/<date>-<name>.md`): tell the user **"Bugfixes are not extended."** Then offer three options:
       1. If this is new functionality → run `louie-feature` to create a proper feature
       2. If this restores intended behavior of an existing feature → run `louie-bugfix` against that feature
       3. If a real feature underlies the work but lacks a folder → run `louie-feature` first to give it one, then come back to `louie-extend` against it
     - **Matches nothing** (typo or genuinely missing): show the feature list from `overview.md` and ask the user to pick one
     - **Ambiguous** (multiple plausible matches): list them and ask the user to disambiguate
   - Do **not** create a feature folder on the fly inside `louie-extend`. Feature folders are owned by `louie-feature`.

4. **Read the existing feature folder:**
   - Read `_LOUIE-output/implementations/[feature-name]/feature.md` completely
   - Read `_LOUIE-output/implementations/[feature-name]/requirements.md` if it exists
   - Skim `_LOUIE-output/implementations/[feature-name]/decisions.md` and `bugfixes/` for context (prior ADRs, recent bug history)
   - **Only if the profile is `game`:** also read `[feature-name]/mechanics.md` if it exists.

5. **Ask what the extension should do:**
   - If the user already described the extension, proceed
   - If not, ask: "What would you like to add or change in this feature?"

5a. **Size check — a small extension runs the `louie-update` flow:**
   - Estimate the lines of code the extension affects. It is **small** when all of these hold:
     - likely **under 50 lines**
     - contained within this one feature
     - low risk and straightforward — no new architectural pattern, entity, or dependency, and no UI redesign
     - nothing is open that would change the scope. For an API change that means the exact response path and the affected endpoints are known (`_LOUIE_/commands/louie-update.md` Step 3); if that is the only gap, ask that one question first, then decide
     - **only if the profile is `game`:** no gameplay rule changes and no narrative data is needed (those need Kai / Mira, Steps 6b / 7b)
   - **Small →** say so in one line ("This is a small change, so I'm running it as a `louie-update`: slim Max review, scoped tests, one Change History line. Tell me if you want the full chain.") and continue with `_LOUIE_/commands/louie-update.md` from its Step 3, for this feature (read whatever its Step 1 lists that you have not read yet). From here the run **is** a `louie-update`: its Auto-Pilot, Agentic, and Escalation sections apply, and nothing further in this file runs — no Tom interview, no "Extension: <date>" section in `requirements.md`, no Sophie evaluation, no new phase in `feature.md`, no Step 9 gate, no Ava pass.
   - **Not small, or you are unsure →** continue with Step 6. When in doubt, stay on the full chain.
   - **Never hand off** when the user or the task text asks for the full chain, or when this run came here from `louie-update`'s Escalation Rule (the change already proved bigger than 50 lines — don't send it back).
   - If the update later grows past 50 lines, `louie-update`'s Escalation Rule sends it back here: resume at Step 6 with the full chain, keeping the work done so far.

6. **Invoke Tom (Analyst) — Light Mode recommended:**
   - Read and follow `_LOUIE_/agents/analyst.md`
   - Tom interviews about the extension (Light Mode is usually sufficient for extensions)
   - Tom appends an "Extension: <date>" section to `_LOUIE-output/implementations/[feature-name]/requirements.md` rather than creating a new file. This keeps all requirements for one feature in one document.

6b. **Only if the profile is `game` — invoke Kai when the extension touches gameplay rules:**
   - Read and follow `_LOUIE_/profiles/game/agents/game-designer.md` in **Mode B**. Kai proposes the rule changes, then appends an "Extension: <date>" section to `[feature-name]/mechanics.md` (creating it from the template if the feature has none yet) and updates `game-design/balancing.md` after the user approves.

7. **Invoke Sophie (Architect) — evaluation:**
   - Read and follow `_LOUIE_/agents/architect.md`
   - Sophie evaluates if the extension fits the existing architecture
   - If changes are needed, get user confirmation before updating docs

7b. **Only if the profile is `game` — invoke Mira when the extension needs narrative data:**
   - Read and follow `_LOUIE_/profiles/game/agents/narrative-designer.md` in **Mode B**: she extends the content schema and registers new flags in `_LOUIE-output/story/flags.md`. Scenes themselves go through `louie-content`.

8. **Update the feature document:**
   - Add a new implementation phase to `_LOUIE-output/implementations/[feature-name]/feature.md`, annotated with `[Depends: … | Files: …]` (see `_LOUIE_/templates/feature-template.md` § Implementation Plan; an extension phase typically depends on the existing phases it builds on). **On a legacy plan without annotations, annotate only the phase you're adding — never rewrite the existing phases** (completed work is never retro-annotated; unannotated phases stay valid and run in written order).
   - Add a Change History entry
   - If a new ADR was made for the extension, append it to `_LOUIE-output/implementations/[feature-name]/decisions.md` (create from template if absent)
   - Update the feature's `Status` column in `_LOUIE-output/implementations/overview.md` if the status changed (mirror the `feature.md` checkboxes)

9. **Confirmation gate:**
   - Present the updated feature document and extension plan **in chat as a normal message** (compact digest + pointer to the file) — the file write alone is not a presentation
   - **End the turn after presenting.** Ask for explicit confirmation only in the next response — a structured-choice dialog hides anything sharing its response. Skip the dialog if the user's reply already decides (two-turn gate — see `_LOUIE_/guidelines/interaction-guidelines.md` § Content first, choice second). Wait before coding.
   - **Under auto-pilot this gate is already satisfied** at the plan-agreement gate (see `## Auto-Pilot`): the user approved the extension at Tom's playback (Step 6). Narrate that the plan was written and continue.

10. **Continue the chain:**
   - Leo (Designer) if the extension has UI changes
   - Nina (Coder) implements (on a capable runtime under auto-pilot, independent work packages may run concurrently — see `_LOUIE_/guidelines/execution-guidelines.md` § Within-feature parallel runs)
   - Max (Reviewer) reviews
   - Ava (Tester) tests
   - Tests run in scope through the whole chain (`_LOUIE_/guidelines/execution-guidelines.md` § Test Scope). Step-by-step only: after the final summary, in the next response, offer **Run the full suite now** / **Continue without it**. On auto-pilot, do not offer it and do not run it

## Auto-Pilot

Auto-pilot lets the extension chain run unattended after the user approves the plan, stopping only at a final pre-merge summary. See `_LOUIE_/commands/louie-autopilot-mode.md`.

**Resolve the mode** (order): `--auto`/`--manual` flag > `runbook.md` `## Auto-Pilot` `extend:` value (default `off`) > inline choice at the gate.

**Plan-agreement gate** — sits at **Tom's playback in Step 6** (the moment the user confirms the extension scope, before Step 8 writes the new phase into `feature.md`):
- *Off (default):* after Tom's playback is confirmed, present a structured choice in its own response — **Continue step-by-step** / **Auto-pilot the rest** / **Auto-pilot always in this project**. On auto-pilot, engage the unattended run. On "always", ask the scope follow-up (**All commands** / **Only feature and extend** / **Choose per command**), set the chosen commands to `on` in `runbook.md` `## Auto-Pilot` (exactly as in `louie-feature.md` § Auto-Pilot), confirm in one line, then engage the unattended run — the choice is not offered again for commands that are now `on`.
- *On:* the confirmed playback proceeds straight into the unattended run — no second confirmation.

**Unattended run** (Steps 7–10): Sophie auto-applies minimal changes + narrates (pauses on material arch change); the feature-doc update + Step 9 gate are pre-approved (narrate, don't re-ask); Leo auto-applies the recommended UI direction + narrates (pauses on a fundamentally different UX); Nina implements; Max runs the `auto-fix-critical` loop; Ava tests. Each agent narrates as it goes. Only if the profile is `game`: Kai (6b) and Mira (7b) write what follows from the agreed extension and narrate, but **balance, feel, and creative forks always pause** (under `--agentic` they halt with `status: needs-human`).

**Hard stops that survive auto-pilot:** the **deviation tripwire** (pause if the write-up / Sophie's eval materially diverges from what was agreed — non-trivial arch change, undiscussed scope) and the **merge-to-main gate** (always stop before merge with a final summary that names the test scope that ran; auto-pilot is always scoped, so no full-suite run and no full-suite question; never auto-merge, never auto-branch). See `_LOUIE-internals/autopilot.md` for the full model.

## Agentic

When invoked with `--agentic`, an autonomous agent is driving. Full contract: `_LOUIE_/workflow/agentic-mode.md`. On top of the Auto-Pilot unattended run:

- **Auto-pilot is implied `on`** (per-run; ignore the runbook setting, never offer the inline choice; `--agentic --manual` is a contradiction — stop). Max runs at the project's review mode, raised to `auto-fix-all` when `manual`/unset (`_LOUIE_/workflow/agentic-mode.md`).
- **The target feature must resolve without a prompt.** If the invocation doesn't name an existing feature folder unambiguously (Step 2/3), write a run report with `status: needs-human` naming the candidates and stop — never guess the target and never create a folder.
- **The size check (Step 5a) runs without a prompt.** A small extension continues as `louie-update --agentic`; the run report names the hand-off and the line estimate. A missing API response path is not asked for — it stops the run with `status: needs-human` (`louie-update.md` § Agentic).
- **Tom runs the evidential gate** against the task input instead of the extension interview (see `analyst.md` § Agentic): low-stakes gaps → documented assumptions appended with the "Extension: <date>" section; scope-defining gaps → `status: needs-human`.
- **The deviation tripwire halts instead of pausing to ask** — fork into the run report, work stays resumable via `louie-continue`.
- **The terminal summary becomes a run report** at `_LOUIE-output/implementations/<feature>/run-report.md` with `status: completed`. Merge stays the human's decision.
- **Last action of every agentic run: write `_LOUIE-output/run-status.md`** (format: `_LOUIE_/workflow/agentic-mode.md` § Run status), after the run report and the commit — the unattended loop reads nothing else.

## Usage

```
louie-extend
```

or unattended after the plan is agreed:

```
louie-extend --auto user-authentication
```

or with context upfront:

```
louie-extend user-authentication
Add OAuth2 support for Google and GitHub login alongside the existing
email/password authentication.
```
