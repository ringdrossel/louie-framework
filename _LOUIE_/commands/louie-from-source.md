# louie-from-source

Fetch a task from the configured source adapter and hand it off to the correct LOUIE command. Works with **any** adapter that implements `_LOUIE_/adapters/louie-source-adapter.md` — it names no specific source system.

## Usage

```
louie-from-source          — fetch the next Ready task
louie-from-source 42       — fetch task with ID 42
```

## Steps

1. **Determine which adapter is active:**
   Adapters live only in `~/.louie/adapters/` (machine-global, shared by all projects) — list it directly; never look in the project or search the repo for one. Use the adapter directory containing an `adapter.md`, or — if multiple exist — ask the user which to use (present as a structured choice; see `_LOUIE_/guidelines/interaction-guidelines.md`). If there is none, tell the user no source adapter is configured (install one to `~/.louie/adapters/<name>/adapter.md`) and stop.

2. **Read the adapter instructions:**
   Load `~/.louie/adapters/{adapter}/adapter.md` (the adapter chosen in step 1) and follow its operation definitions (endpoints, auth, request/response shapes).

3. **Fetch the task:**
   - If an ID was provided: call `fetch_task(id)`
   - If no ID: call `fetch_next_task()`
   - If no Ready task is found: inform the user and stop

4. **Mark it picked up:** call `update_status(id, "In LOUIE")` on the source system.

5. **Route by louie_type** (per the adapter's routing table), passing the concept as input context:
   - `setup`   → run `louie-setup`
   - `feature` → run `louie-feature`
   - `extend`  → run `louie-extend`
   - `update`  → run `louie-update`
   - `bugfix`  → run `louie-bugfix`
   - `run`     → run `louie-run`; the task's **description is the run spec** (`_LOUIE_/templates/run-template.md`). Skip step 6 — a run task is not interviewed; `louie-run` checks the spec instead.
   - Unknown `louie_type` → stop and report it; don't guess a command.

6. **Concept handoff:**
   - If a concept is present: start with Tom (Analyst) in **concept-intake mode** (see `_LOUIE_/agents/analyst.md`, Step 0): Tom narrates what he understood from the concept ("Here is what I understood so far…"), asks any open questions and confirms the answers, then asks for explicit approval before handing over to Sophie (setup/feature/extend). For bugfix, the routed command runs the same gate itself — summarize the concept, confirm, then start diagnosis. The concept is the initial context document.
   - If a concept is absent: start the full chain from Tom (full interview).
   - **No Tom intake for `update`, or for an `extend` that its size check hands to the update flow.** For `extend`, run `louie-extend` Steps 1–5a first; Tom's intake happens at its Step 6 only when the size check keeps the full chain. On the update flow the task text and concept are the request, and the command asks only what it still needs (for an API change: the exact response path and endpoints).
   - Either way, the routed command's normal confirmation gates still apply (architecture/tech-stack confirmed before feature work; feature doc approved before coding).

7. **Resolution at handoff, "Done" on merge (not before).** The routed command ends at the merge-to-main gate, which is always the user's decision (Critical Rule #3).
   - **At handoff** — when the work is ready for the user's review — write the task's **resolution** with `update_task(id, resolution)` if the adapter implements it: what was done, the outcome (review and test results), assumptions made, and follow-ups. Markdown, a few short sections.
   - **Do not call `update_status(id, "Done")` when the chain finishes** — Ava shipping, tests passing, and a commit landing are not completion. Report that the work is ready and leave the task at "In LOUIE". If the user ends the session without saying more, the task stays "In LOUIE" — that is the correct resting state, not an oversight.
   - **Close only once the user has merged or explicitly said to close it — and never without a resolution.** Before `update_status(id, "Done")`, make sure the task has a current resolution: write it now if handoff did not, refresh it if the work changed since. The one exception is a **rejected** task — the user decided not to do it: close it without a resolution (a one-line reason is welcome, never required).

## Notes

- This command is the public, tool-agnostic entry point. All source-specific behaviour (endpoints, auth, payloads) lives in a private adapter (`~/.louie/adapters/<name>/adapter.md`, machine-global), never in `_LOUIE_/` or the project.
- If any adapter call fails (auth, network, unexpected shape), surface the error and stop — don't silently continue or fabricate a task.
- **Agentic composition:** when an autonomous agent (not a human) is driving this command, run the routed command with `--agentic` — the concept becomes the task spec for Tom's evidential gate, and the run ends in a run report instead of chat gates. Mirror the run-report `Status` back via `update_status` — an agentic run never merges either, so `completed` maps to your review/handoff state (leave it at "In LOUIE" if you have none), never "Done"; `needs-human` / `blocked` → your escalation state. See `_LOUIE_/workflow/agentic-mode.md`.
