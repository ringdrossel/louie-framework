# louie-bugfix

When the user says **`louie-bugfix`**, follow this procedure to diagnose and fix a bug.

## Procedure

1. **Read project context:**
   - Read `_LOUIE_/templates/bugfix-prompt-template.md` — follow this structure
   - Read `_LOUIE_/templates/bugfix-template.md` — this is the output format for the bug-fix doc
   - Read `_LOUIE-output/architecture.md`, `_LOUIE-output/tech-stack.md`, and `_LOUIE-output/runbook.md`. Then read `_LOUIE-output/bugfixes/overview.md` and the relevant feature's `bugfixes/` folder — that's where prior detect/avoid knowledge lives (the runbook no longer carries a gotchas list).
   - Read `_LOUIE_/guidelines/coding-guidelines.md`
   - Read `_LOUIE-output/implementations/overview.md` and `_LOUIE-output/bugfixes/overview.md` — understand the feature landscape and prior bug history
   - **Resolve the project profile** from the runbook's `## Project Profile` section (absent = `standard`) and pass it to every agent invoked below. In a `standard` project, skip every step marked "Only if the profile is `game`".

2. **Identify the bug:**
   - If the user described the bug alongside the command, proceed
   - If not, ask:
     - "Which feature is affected? (Or is this cross-cutting — touching multiple features?)"
     - "What's the problem? (What happens vs. what should happen)"

3. **Scope check — is this actually a bug?**
   A bug is **unintended behavior that diverges from the feature's documented or implied intent**. One issue, one fix, one regression test. If the work in front of you doesn't match that shape, stop and route it correctly:
   - **Multiple unrelated issues bundled under one umbrella** (e.g. "Chat UX Fixes" covering an icon change, a layout tweak, and an error message): STOP. Each issue is its own bugfix doc, or — if any of them adds new behavior — its own `louie-update` / `louie-extend`. Do not create a single "Fixes" doc that aggregates them; bugfix docs are not feature buckets.
   - **The work adds new functionality, controls, fields, or surfaces** rather than restoring intended behavior: this is not a bugfix. Suggest `louie-update` (under 50 lines, contained) or `louie-extend` (larger or touches requirements).
   - **The "bug" is actually a missing feature**: route to `louie-feature`.
   - **Cosmetic polish requested by the user** that wasn't broken (e.g. "make the spacing nicer"): route to `louie-update`, not `louie-bugfix`.
   - **Only if the profile is `game`:** code that diverges from `mechanics.md` or `balancing.md` is a bug. Wanting a different rule or number is a design change (`louie-extend`, so Kai updates `mechanics.md`; or `louie-update` for a pure tuning value). An error inside story or level content (a wrong flag in a dialogue file, a typo, a broken branch) is fixed via `louie-content`.

   When in doubt, ask the user: "This looks more like [update/extend/feature] than a bugfix because [reason]. Want me to switch?" Mislabeled bugfix docs cause real downstream confusion — a future `louie-extend` against the affected area cannot tell whether the "bugfix" is a feature or a fix.

4. **Read the affected feature folder:**
   - Read `_LOUIE-output/implementations/[feature-name]/feature.md`
   - Skim `_LOUIE-output/implementations/[feature-name]/bugfixes/` for related prior fixes
   - **Only if the profile is `game`:** read `[feature-name]/mechanics.md` if it exists — it defines the intended behavior the fix restores.
   - For cross-cutting bugs, do this for every affected feature

5. **Invoke Nina (Coder) — diagnosis and fix:**
   - Read and follow `_LOUIE_/agents/coder.md`
   - Nina analyzes the problem in the context of the feature document and architecture
   - Nina implements the fix following coding guidelines
   - Nina runs the linter and the scoped tests to verify the fix (`_LOUIE_/guidelines/execution-guidelines.md` § Test Scope), not the whole suite
   - Nina creates the bug-fix doc using `_LOUIE_/templates/bugfix-template.md`:
     - **Per-feature fix:** `_LOUIE-output/implementations/[feature-name]/bugfixes/<YYYY-MM-DD>-<slug>.md`
     - **Cross-cutting fix:** `_LOUIE-output/bugfixes/<YYYY-MM-DD>-<slug>.md` (top-level)
   - Nina appends a row at the top of the appropriate table in `_LOUIE-output/bugfixes/overview.md` (Recent Fixes for per-feature; Cross-Cutting Fixes for multi-feature)
   - Nina updates `feature.md` Change History: `YYYY-MM-DD: Bug fix — [description] (see bugfixes/<file>.md)`
   - **Detect / avoid wording lives in the bugfix doc itself** (mandatory section — see `_LOUIE_/templates/bugfix-template.md`). If a future reader would need this knowledge while editing the affected code, also add a one-line `// WHY` comment next to it.
   - **Only update `runbook.md` if the fix changed operational surface** (a new env var the deploy now needs, a port behaviour change, a new first-check Debugging symptom). Most bugfixes don't — that's expected.

6. **Invoke Max (Reviewer) — review the fix:**
   - Read and follow `_LOUIE_/agents/reviewer.md`
   - Max reviews the fix for correctness, side effects, and guideline compliance
   - If changes are needed, Nina fixes them

7. **Invoke Ava (Tester) — verify and cover:**
   - Read and follow `_LOUIE_/agents/tester.md`
   - Ava verifies the fix with a targeted test
   - Ava adds a regression test to prevent the bug from returning
   - Ava runs the regression test and the scoped set around the fix, not the whole suite

8. **Final summary and full-suite choice:**
   - Summarize the fix and name the test scope that ran
   - Step-by-step only: in the next response, offer **Run the full suite now** / **Continue without it** (`_LOUIE_/guidelines/execution-guidelines.md` § Test Scope). On auto-pilot or under `--agentic`, do not offer it and do not run it; the summary (or run report) states the scope

## Auto-Pilot

Auto-pilot has **thin leverage here** — `louie-bugfix` has no plan-approval gate; Nina diagnoses and fixes, Max reviews, Ava covers. See `_LOUIE_/commands/louie-autopilot-mode.md`.

What the `bugfix:` toggle (or a `--auto`/`--manual` flag) does:
- Max's review (Step 6) runs the **`auto-fix-critical` loop** rather than stopping to ask — matching the auto-pilot review floor.
- **The Step 3 scope check still applies** as the deviation tripwire: if the work turns out not to be a bug (new functionality, bundled unrelated issues, a missing feature), pause and route it correctly even under auto-pilot. Don't let a mislabeled bugfix run unattended.
- The terminal **merge-to-main gate is unchanged** — auto-pilot never auto-merges.

Resolution order is the same as the other commands: `--auto`/`--manual` flag > `runbook.md` `## Auto-Pilot` `bugfix:` value (default `off`).

## Agentic

When invoked with `--agentic`, an autonomous agent is driving (full contract: `_LOUIE_/workflow/agentic-mode.md`). Thin here, like auto-pilot:

- Auto-pilot is implied `on` (Max runs the auto-fix loop at the project's review mode, raised to `auto-fix-all` when `manual`/unset — `_LOUIE_/workflow/agentic-mode.md`). `--agentic --manual` is a contradiction — stop.
- **The bug description must carry what Step 2 would ask** (affected feature or cross-cutting; what happens vs. what should happen). Missing → run report with `status: needs-human`, stop.
- **The Step 3 scope check halts instead of asking:** if the work isn't actually a bug (new functionality, bundled unrelated issues, a missing feature), write the run report with `status: needs-human` recommending the correct route (`louie-update` / `louie-extend` / `louie-feature`) and stop — never run a mislabeled bugfix unattended.
- On completion, write the run report (`status: completed`) next to the bugfix doc: `_LOUIE-output/implementations/<feature>/run-report.md` for per-feature fixes, `_LOUIE-output/bugfixes/<YYYY-MM-DD>-<slug>-run-report.md` for cross-cutting ones. Merge stays the human's decision.
- Last action of every agentic run: write `_LOUIE-output/run-status.md` (format: `_LOUIE_/workflow/agentic-mode.md` § Run status) — the unattended loop reads nothing else.

## Usage

```
louie-bugfix
```

or with context upfront:

```
louie-bugfix user-authentication
The password reset email link expires immediately instead of after 24 hours.
```
