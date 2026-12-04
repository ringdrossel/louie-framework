# louie-setup

When the user says **`louie-setup`**, follow this procedure to initialize the LOUIE workflow for a new project.

## Procedure

Throughout the chain: every stop that ends a turn closes with a **phase breadcrumb** in chat *and* refreshes `_LOUIE-output/checkpoint.md` (full overwrite, self-contained — record gates passed and chat-only decisions so a fresh session can resume via `louie-continue`). The final step deletes the checkpoint instead of writing one. Both rules: `_LOUIE_/guidelines/interaction-guidelines.md` § Phase breadcrumb and § Checkpoint.

1. **Read the framework context:**
   - Read `README.md` (project root) for an overview of LOUIE
   - Read `_LOUIE_/workflow/ai-workflow.md` for the full workflow
   - Read `_LOUIE_/workflow/agent-handoffs.md` for handoff protocol

2. **Greet the user and explain what's about to happen:**
   - Introduce the LOUIE framework briefly
   - Show the **setup itinerary** so the stops ahead are expected, not confusing — a compact numbered list of the whole run with the confirmation gates marked, e.g.:
     1. Tom (Analyst) interviews you → requirements per feature
     2. Sophie (Architect) drafts architecture, tech stack, runbook
     3. **Gate: you confirm the foundation docs**
     4. Feature doc for the first feature
     5. **Gate: you confirm the feature doc**
     6. Design (if UI) → code → review → tests for that first feature
     7. Remaining features ship one at a time via `louie-feature`
   - Make clear that at each gate a plain reply ("looks good" / "change X") moves things forward, and nothing is coded before both gates are confirmed
   - Mention that every stop is a safe exit: the user can leave (or deliberately switch to a fresh chat) and pick up right where they stopped by running `louie-continue` in the new session

3. **Ask for their idea:**
   - If the user already provided an idea alongside the command, proceed directly
   - If not, ask: "What's the project or feature you'd like to build? A sentence or two is enough — Tom will ask follow-up questions."
   - **Resolve the project profile** (see `_LOUIE_/commands/louie-profile.md`): the profile is `standard` — do not ask about it — unless the idea clearly describes a game (a game genre, levels or maps, playable characters, a game engine). Only then ask once, as a structured choice: "This sounds like a game — enable LOUIE's game profile (game-design and narrative agents, game-specific reviews and tests)?" Options: `game` / `standard`. Hold the answer for the rest of the run (record it in the checkpoint's chat-only decisions), pass it to every agent invoked below, and write it to the runbook in step 5g.

4. **Invoke Tom (Analyst):**
   - Read and follow `_LOUIE_/agents/analyst.md`
   - Tom interviews the user, then runs the **Scope Split Gate** (analyst.md § Step 4a). For a project-from-scratch this almost always produces multiple features (e.g. `auth`, `books-core`, `shelf-ui`, `csv-import`, …) — not one giant `mvp` folder.
   - For **each** approved feature, Tom creates `_LOUIE-output/implementations/<feature-name>/` and writes its own `requirements.md` using `_LOUIE_/templates/requirements-template.md`.
   - Tom also updates `_LOUIE-output/implementations/overview.md` with the project context (name, goal, status) and adds **every** new feature to the Features table with `Status: Planned`, in implementation order — the `Depends on` column carries the inter-feature edges from the scope split (feature slugs, or `—`), and the Document column links to `implementations/<feature-name>/feature.md`.

4b. **Only if the profile is `game`: invoke Kai, then Mira (project bootstrap):**
   - Tell the user the itinerary gains two stops before Sophie: Kai (game design) and Mira (story bible).
   - Read and follow `_LOUIE_/profiles/game/agents/game-designer.md` in **Mode A** — Kai proposes, then writes `_LOUIE-output/game-design/gdd.md` (pillars, core loop, platforms and input, scope) after the user approves.
   - Read and follow `_LOUIE_/profiles/game/agents/narrative-designer.md` in **Mode A** — Mira writes only a stub of `_LOUIE-output/story/story-bible.md` (premise, tone, rating and content boundaries, in-game text language).
   - Each agent's proposal is a mid-chain stop (phase breadcrumb + checkpoint). Content work Tom split off goes into the overviews as `Planned` rows and is produced later with `louie-content`.

5. **Invoke Sophie (Architect):**
   - Read and follow `_LOUIE_/agents/architect.md`
   - Sophie reads **all** of Tom's `requirements.md` files (one per feature folder) and produces a single set of project-wide foundation docs:
     - `_LOUIE-output/architecture.md` — system architecture with mermaid diagram, layers, patterns, folder structure, security model
     - `_LOUIE-output/tech-stack.md` — every technology choice with rationale
     - `_LOUIE-output/runbook.md` — deployment model, ports, common commands, env vars, external services (operational reference only; no gotchas/learnings section). If a source adapter is installed (`~/.louie/adapters/<name>/`), add the one-line **Task source** entry under External Services (see the template).
   - These three docs cover the **whole project**, not per-feature. Per-feature design lives in each feature folder's `feature.md` (Step 7).
   - Use templates from `_LOUIE_/templates/architecture-template.md`, `_LOUIE_/templates/tech-stack-template.md`, and `_LOUIE_/templates/runbook-template.md`

5b. **Ask the user to choose a review mode:**
   - This controls how `louie-review` behaves project-wide. See `_LOUIE_/commands/louie-review-mode.md` for the full description.
   - **Present this as a structured choice** — use your runtime's structured-choice tool if it has one, otherwise a lettered list (see `_LOUIE_/guidelines/interaction-guidelines.md`). Question: "How should code reviews behave on this project?" Options:
     - `manual` — Max presents findings and asks before fixing anything. Safe default. *(recommended)*
     - `auto-fix-critical` — Max auto-hands Critical + Should-Fix items to Nina in a loop, surfaces Suggestions at the end for approval. Less friction on trusted projects.
     - `auto-fix-all` — same loop, but Suggestions are also auto-applied. Heavy-handed; solo or throwaway projects only.
   - Note alongside the choice: changeable anytime with `louie-review-mode`, or per-call with `louie-review manual` / `louie-review auto`. Default if skipped: `manual`.
   - Wait for the answer. Accept the mode name, the option letter, or "skip" / "default" (→ `manual`).
   - Update `_LOUIE-output/runbook.md` § Review Mode in place: set `Mode:` to the chosen value, `Set:` to today's date, leave `Loop cap:` at the default `3`.

5c. **Set the branch mode (no question — default):**
   - Branch mode controls whether `louie-feature` creates a branch per feature. The default is `current` (work on the current branch, including `main`; never auto-branch, never prompt) — do **not** ask the user about this at setup.
   - Update `_LOUIE-output/runbook.md` § Branch Mode in place: set `Mode:` to `current`, `Set:` to today's date.
   - Add a one-line note: "Branch mode is `current` (work on the current branch). Switch to `ask` anytime with `louie-branch-mode` if you'd rather be prompted to branch per feature."

5d. **Create the roadmap file:**
   - Copy `_LOUIE_/templates/roadmap-template.md` to `_LOUIE-output/roadmap.md` if it doesn't already exist. Set the `Last Updated` line to today; leave the Captured / Promoted placeholders in place.
   - The roadmap holds **bigger changes / epics** (not every feature — that's `implementations/overview.md`). Creating it here means it always exists, so `louie-roadmap`, `louie-roadmap-change`, and `louie-feature --from-roadmap` never hit "not found."

5e. **Set the auto-pilot mode (no question — default):**
   - Auto-pilot controls how far each command runs unattended after the plan is approved. The default is `off` for every command (`feature` / `extend` / `update` / `bugfix`) — do **not** ask the user about this at setup.
   - Update `_LOUIE-output/runbook.md` § Auto-Pilot in place: set all four commands to `off`, `Set:` to today's date.
   - Add a one-line note: "Auto-pilot is `off` for all commands (every gate stops for you). Turn it on per command anytime with `louie-autopilot-mode`, or per run with `louie-feature --auto`."

5f. **Set the language (no question — defaults):**
   - Language controls which natural language LOUIE talks in (Conversation) and writes documents in (Documents). The defaults are Conversation `auto` (reply in whatever language the user writes in; ask and remember if ambiguous) and Documents `English` — do **not** ask the user about this at setup.
   - Update `_LOUIE-output/runbook.md` § Language in place: set `Conversation:` to `auto`, `Documents:` to `English`, `Set:` to today's date.
   - Add a one-line note: "Language is `auto` for conversation (I'll match the language you write in) and `English` for documents. Change either anytime with `louie-language`."

5g. **Record the project profile (no question here — resolved in step 3):**
   - Update `_LOUIE-output/runbook.md` § Project Profile in place: set `Profile:` to the profile resolved in step 3 (`standard` unless the user chose `game`), `Set:` to today's date. No note for `standard`.
   - **Only if the profile is `game`:** seed the remaining game artifacts and install the game agents exactly as `_LOUIE_/commands/louie-profile.md` steps 4–5 describe (copy missing skeletons only — Kai's `gdd.md` and Mira's `story-bible.md` from step 4b are kept; re-run `claude-init` if `.claude/` exists). Add a one-line note: "Game profile is on — Kai and Mira are part of the team; produce story and level content with `louie-content`. Switch anytime with `louie-profile`."

6. **Confirmation gate (architecture):**
   - Present the requirements, architecture, tech stack, and runbook **in chat as a normal message** — a compact digest per document, not just the file writes (collapsed results are not a presentation)
   - Walk through the key decisions and their rationale
   - **End the turn after presenting**, closing with a phase breadcrumb (see `_LOUIE_/guidelines/interaction-guidelines.md` § Phase breadcrumb) — e.g. "Phase 3/7 (foundation docs) — next I draft the feature doc for `auth`. Reply 'looks good' to continue, or tell me what to change." Ask for explicit confirmation only in the next response — a structured-choice dialog hides anything sharing its response. Skip the dialog if the user's reply already decides (two-turn gate — see § Content first, choice second in the same file). Wait before proceeding.
   - If the user wants changes, update the documents and re-present

7. **Create feature document for the FIRST feature only:**
   - Tom typically produced multiple feature folders in Step 4. Pick the **first** `Planned` feature in the Features table (the foundational feature — usually `auth` or whichever has no dependencies) and create just its `feature.md` using `_LOUIE_/templates/feature-template.md`.
   - Fill in all sections based on that feature's `requirements.md` and Sophie's architecture.
   - The remaining feature folders stay as `requirements.md`-only until the user runs `louie-feature` for each one in turn (Steps 8–12 below cover only the first feature). This keeps the per-feature loop tight and prevents the bundle-everything-up-front anti-pattern.

8. **Confirmation gate (feature doc):**
   - Present the feature document and implementation plan **in chat as a normal message** (compact digest + pointer to the file)
   - **End the turn after presenting**, closing with a phase breadcrumb naming what approval unlocks (e.g. "Phase 5/7 (feature doc) — on your go, implementation starts. Reply 'looks good' to continue, or tell me what to change."), then ask for explicit confirmation in the next response — skip the dialog if the user's reply already decides (two-turn gate; see `_LOUIE_/guidelines/interaction-guidelines.md` § Content first, choice second and § Phase breadcrumb). Wait before coding.

9. **Invoke Leo (Designer) — if the feature has UI:**
   - Read and follow `_LOUIE_/agents/designer.md`
   - Skip this step for backend-only features

10. **Invoke Nina (Coder):**
    - Read and follow `_LOUIE_/agents/coder.md`
    - Nina implements **this one feature** and updates its feature document. She does not pre-implement the other planned features — they get their own pass via `louie-feature` later.

11. **Invoke Max (Reviewer):**
    - Read and follow `_LOUIE_/agents/reviewer.md`
    - If changes are needed, Nina fixes them before proceeding

12. **Invoke Ava (Tester):**
    - Read and follow `_LOUIE_/agents/tester.md`
    - Ava writes tests and gives a ship recommendation

12b. **Run the full test suite once.** Setup is the first build of the project, so the whole suite runs here, with or without auto-pilot (`_LOUIE_/guidelines/execution-guidelines.md` § Test Scope). It also proves that the full-suite command in `tech-stack.md` § Test Commands works. A failure goes back to Max and Nina before step 13.

13. **Hand off to the next feature:**
    - Tell the user which features remain `Planned` in the Features table and that the next one ships by running `louie-feature` (which will go straight to creating the `feature.md` from the already-captured `requirements.md`).
    - Add one line: the remaining features can also be built unattended, one fresh session each, with `bash _LOUIE_/tools/louie-run.sh` from the project root (`--once` for a first trial) — see `_LOUIE_/workflow/agentic-mode.md` § Unattended loop. Merging stays the user's call either way.
   - **Only if the profile is `game`:** also name the `Planned` content rows in `_LOUIE-output/story/overview.md` and `_LOUIE-output/game-design/overview.md`, produced with `louie-content`.
    - **Delete `_LOUIE-output/checkpoint.md`** if present — the setup chain is complete; the remaining features start fresh via `louie-feature`, not a resume. A finished chain leaves no checkpoint behind.

## Usage

```
louie-setup
```

or with an idea upfront:

```
louie-setup
I want to build a recipe manager where I can save recipes from URLs,
organize them by tags, and plan weekly meals.
```

## Tips for a Good Initial Idea

You don't need to be detailed — Tom will interview you. But a good starting point includes:

- **What** the project does in 1-2 sentences
- **Who** it's for (even roughly: "for me", "for a small team", "public-facing")
- **Any hard constraints** you already know (must be mobile-friendly, needs to work offline, etc.)
