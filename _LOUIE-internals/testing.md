# Test Scope and Test Budget — Design

**What:** `_LOUIE_/guidelines/execution-guidelines.md` § Test Scope (which tests an agent runs), `_LOUIE_/guidelines/coding-guidelines.md` § Test Budget (which tests an agent writes), and `tech-stack.md` § Test Commands (the commands that make a narrow run possible). Source: ProjectWB task #595.

## The measurement behind it

darkdesires, 2026-12-04: 166 Vitest files, about 2,450 tests (1,776 unit, about 680 integration), 17 Playwright files; 49k lines of test code against 61k lines of source. Unit tests alone: 98 s serial, 15 s with file parallelism. `fileParallelism: false` was set for the whole suite because the integration tests share one test database. The framework told Nina (Step 3, every fix round), Ava and `louie-bugfix` to "run the tests" / "the suite" with no scope, so one chain ran everything at least three times.

Two separate costs, in order of size:

1. **Run scope and runner setup.** This is where the minutes go. Test count matters much less: 1,776 unit tests are 15 s when they run in parallel.
2. **Test count.** Mostly a writing and maintenance cost (tokens to write, tests to update on every change), and a run-time cost only for serial database and e2e tests.

## Why no full run at the end of every chain

The first plan was "scoped while working, full suite once per chain before handoff". Rejected: on a project with serial database tests that is still several minutes on every small extend or bugfix, which is the complaint. Typecheck and lint over the whole project plus the tests of direct consumers catch most cross-feature breakage.

What scoped runs miss is a break outside the consumer set. That risk is made visible instead of paid for every time:

- every final summary says which scope ran and that the full suite did not;
- step-by-step only, `louie-feature`, `louie-extend` and `louie-bugfix` offer the full run as a choice after the summary (its own response, two-turn gate);
- on auto-pilot there is no full run and no question. The user's decision (2026-12-04): auto-pilot exists to get through a chain without stops and waits, so it is always scoped. The first version asked on auto-pilot too and was rejected;
- `louie-setup` runs the full suite once at the end, auto-pilot or not: it is the first build, the suite is small, and the run proves the full-suite command works;
- `louie-update` and `louie-test` only state it, to keep the fast lane fast;
- cross-cutting changes (shared code, schema, config, test helpers, dependencies) run the full suite without asking.

## Unattended runs

Nobody can answer the choice. An `--agentic` session runs scoped tests and writes the scope into its run report. The `louie-run` orchestrator runs the full suite once after the last sub-task, because a run builds several features on one tree and their interaction is exactly what scoped runs do not see. Once per run, not once per sub-task. It reports failures in the handoff and does not fix them: a fix would be unreviewed work outside any chain.

## Why the commands live in tech-stack.md

A rule that says "run only the relevant tests" does nothing if the project has one `test` script and a flat test folder. Sophie therefore records a layout convention (one filter selects one feature) and a command per scope, and the runner must keep unit tests parallel. "Never switch parallelism off for the whole suite" is stated outright because that single config line was the largest part of the measured run time.

## The budget

`tester.md` described Ava as someone who enjoys finding edge cases, with six coverage priorities and no upper bound, and the guidelines asked for one assertion per test. Both push the count up. § Test Budget names what not to test (static rendering, pass-through code, what types or libraries guarantee, the same rule at a second layer) and asks for table-driven cases. "One logical assertion per test" became "one behaviour per test". There is deliberately no numeric cap or coverage target: a number would be gamed in either direction. Ava reports how many tests she added so the user can see the trend.

The rules live in `coding-guidelines.md` because Nina writes tests too; `tester.md` points there.

## Placement

No new guideline file, so the Key References block in the twelve init scripts did not change. Scope is a rule about how work runs (`execution-guidelines.md`); budget is a rule about what code to write (`coding-guidelines.md`).

## Open

- Existing projects get the rules through `louie-update-framework` but not the runner split or § Test Commands. Agents fall back to passing test paths. A one-time `louie-evaluate` finding ("parallelism off for the whole suite", "no scoped test commands") would close this.
- The bare unattended loop (`louie-run.sh` without a `louie-run` orchestrator, e.g. the remaining features after a setup task) never runs the full suite: its last session writes only `run-status.md` with `Status: done` and has no place for a result. Building a whole project that way should go through a run task.
- Whether the full-suite choice in step-by-step chains is asked too often is not yet known from use. If it is, a runbook setting (`Full suite at merge gate: ask / never / always`) is the natural slot.
- Pruning an existing oversized suite is not covered.
