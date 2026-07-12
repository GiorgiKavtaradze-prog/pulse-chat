---
name: testsprite-verify
description: Use the TestSprite CLI to verify user-facing changes in a deployed environment before reporting work complete. Run an existing test when available, or create and execute a new one when the change is new or significant.
---

# TestSprite Verification Loop

Use this loop whenever a feature or fix changes user-visible behavior in a TestSprite-enabled repository. The goal is to verify the change in a real environment rather than relying on static review alone.

## When to Run
Run this loop after a meaningful change lands and before reporting that work is complete. Prefer an existing test that already covers the behavior; otherwise create a focused new test.

## When to Skip
Skip this workflow for documentation-only changes or configuration-only changes that do not alter user-facing behavior.

## Minimum Verification Requirement
At least one TestSprite run must reach a terminal verdict before the work is considered complete.

## Workflow
1. Confirm the CLI is available and credentials are configured.
2. Identify the relevant project.
3. Choose the right test scope.
4. Create or run the test.
5. Review the terminal verdict and any artifact output.

## Practical Guidance
- Prefer real, deployed URLs when running tests.
- Write tests that describe user intent rather than implementation details.
- Keep the scope focused on the changed behavior.

*Last updated: July 2026*
--project <projectId> --code-file <file>` three times with three Python files.

### (d) Refine an existing test

- **FE** — replace the steps, then re-run:
  ```bash
  testsprite test plan put <test-id> --steps refined.json
  ```
- **BE** — write updated Python and replace the code (optimistic concurrency):
  ```bash
  testsprite test code put <test-id> --code-file refined.py --expected-version <current-version>
  ```

## 4. Run

All variants use `--wait` for a synchronous verdict, `--target-url <env-url>` for
the deployment under test, and `--timeout 600` as a sane default.

```bash
# (a) existing test
testsprite test run <test-id> --target-url <env-url> --wait --timeout 600 --output json

# (a-rerun) cheap replay of an existing test. FE: replays the saved script (auto-heal on — more
# lenient than a fresh run; for strict verification of a new change prefer `test run`).
# BE: dispatches the WHOLE dependency closure — producers and teardowns run too, not just <test-id>,
# so expect their side effects (fixtures re-created, teardown deletes) and extra runs in history.
testsprite test rerun <test-id> --wait --timeout 600 --output json
testsprite test rerun <test-id> --skip-dependencies --wait --timeout 600   # BE: named test only

# (b-FE) new FE test from plan
testsprite test create --plan-from plan.json --run --wait --target-url <env-url> --timeout 600

# (b-BE) new BE test from Python (backend create needs --project)
testsprite test create --type backend --name "..." --project <projectId> --code-file foo.py --run --wait --target-url <env-url> --timeout 600

# (b-BE coverage set with dependencies) create each test without --run, then one wave-ordered batch
testsprite test run --all --project <projectId> --wait --timeout 600 --output json
testsprite test run --all --project <projectId> --filter <name-substr> --wait --timeout 600   # subset by name

# (c) FE coverage set — single-call create + run (FE-only)
testsprite test create-batch --plans plans.jsonl --run --wait \
  --target-url <env-url> --max-concurrency 3 --timeout 600 --output json
# Two-step alternative (inspect before running):
#   testsprite test create-batch --plans plans.jsonl --output json
#   then trigger each id: testsprite test run <test-id> --wait --target-url <env-url> --timeout 600

# (d-FE) refine + re-run
testsprite test plan put <test-id> --steps refined.json && \
testsprite test run <test-id> --target-url <env-url> --wait --timeout 600

# (d-BE) refine BE code + re-run. NOTE: if you reach for `test rerun` here instead, a BE rerun
# dispatches the full producer/teardown closure — use --skip-dependencies while iterating on one
# script (producers already verified this round), then finish with a closure run before reporting.
testsprite test code put <test-id> --code-file refined.py --expected-version <current-version> && \
testsprite test run <test-id> --target-url <env-url> --wait --timeout 600
```

Key behaviors:

- `--target-url` must be an allowed project/environment URL. The CLI rejects
  `localhost` / RFC1918 / link-local — local-only changes can't be run here. If
  the feature is deployed only locally, say so and skip the run.
- `--wait` long-polls until terminal and handles its own backoff — don't wrap it
  in a retry loop.
- Exit codes: `0` = passed; `1` = failed / blocked / cancelled; `7` = timeout.
  Treat `7` as inconclusive (resume with `testsprite test wait <run-id>`), not a
  regression.
- Batch: `create-batch --run --wait` creates the tests (FE-only) and fans
  out triggers in one call (bounded by `--max-concurrency`), emitting
  `{ results: [...] }` that mirrors the single-test `test run --wait`
  envelope. Exit `0` if every run passed; `1` for any failed/blocked/
  cancelled or trigger error; `7` only when EVERY run timed out. Drop
  `--run` if you want to inspect the created tests before triggering.
- Run-trigger rate limit is 60/min/key, server-enforced; the CLI self-throttles
  to 50/min. `--max-concurrency` (default 50) does NOT raise the server cap —
  excess triggers return `RATE_LIMITED` (per-spec in batch JSON; exit 11 for
  single `test run`). The test row stays created, the run never started. A full
  `create-batch` (≤50 specs) fires all at once under the cap. The 50/min throttle
  is per-invocation — separate batches/processes don't share it — so for >50 specs
  in a minute you lean on the server's 60/min cap + `RATE_LIMITED` retries, not
  client queuing. Re-list and check `draft` rows — "tests created" is
  not the same as "runs triggered".
- **Backend execution is dependency-aware; frontend is not.** `test run --all
  --project <id>` triggers a fresh wave-ordered batch over the project's backend
  tests (producers → consumers → `teardown` last); FE tests in the project are
  skipped with an advisory, and everything not dispatched is enumerated
  (`conflicts` / `deferred` / `skippedFrontend`) so don't count `accepted[]`
  alone. `test rerun <be-id>` expands the producer/teardown closure by default —
  stderr summarizes `Reran N tests: 1 selected + P producer(s) + T teardown(s)`,
  and failed members surface as `closureFailures[]` without flipping the exit
  code. Pass `--skip-dependencies` only when this round already verified the
  producers and you're iterating fast on one script.
- `test code put` needs `--expected-version <codeVersion>`; stale etag → exit 6,
  re-fetch via `test get <id>` and retry. `--force` bypasses but is audit-logged.
- Idempotency: the CLI auto-mints an `Idempotency-Key`; replays within 24h return
  the original test/run.

## 4a. Read the result — plan, or product?

Don't take the verdict at face value. After a run, pull the steps
(`testsprite test steps <test-id> --output json`) and ask: **plan quality, or
actual product behavior?**

The plan is the problem (most common — check first) when:

- recorded action count < plan action count → steps the plan left ambiguous were
  skipped;
- assertions degraded to bare "Verify element is visible" with no subject;
- 5+ consecutive click attempts on similar targets with no progress.

The product/environment is the problem (believe these) when:

- `cause` / `error` names a concrete app observation ("the panel renders
  read-only", "page 404s");
- the trace blames infra (deploy lag, auth gate, missing fixture).

Scope step counts to the **current run** — `test steps` is cumulative across runs;
filter on the run-id before counting.

**Read the testing agent's failure summary skeptically — it can conflate two
failure phases.** When a flow produces an artifact that then runs against an external
target, "the backend returned an error" may mean the action endpoint itself
failed (feature broken) **or** the action succeeded and the produced artifact
failed later at runtime (orthogonal to your feature). Cross-check the step trace
and runtime output: if the runtime output references a literal you submitted
earlier in the plan, the action succeeded and the error is runtime-phase.

**BE closure runs: root-cause the earliest failed wave, not the selected test.**
When a rerun or `run --all` expanded a dependency closure and a **producer**
failed, every consumer downstream of it fails or blocks by starvation (missing
token / missing fixture). The selected test's red verdict does not implicate
your feature — report it as failed-downstream, pull the producer's artifact
first, and only blame the consumer once its producers pass in the same run.

If it's the plan: tighten via `test plan put` and re-run **once** (two runs total),
then stop. Don't grind. If it's the product/env: report the verdict with the
testing agent's observation; don't auto-fix on the recommendation alone. If you
genuinely can't tell: report `inconclusive` with the signal that triggered the
call and ask.

## 5. On failure → download the artifact

```bash
testsprite test artifact get <run-id> --out ./.testsprite/runs/<run-id>/
```

Inspect the failure bundle (result, failed step + neighbors, video, root-cause
hypothesis, recommended fix target) before deciding whether your change caused it.

## 6. Report

When you tell the user the feature is done, include:

- Which test(s) you ran — one line each: id, name, verdict. At least one terminal
  verdict is required; zero means the feature is **not** done — surface that.
- The verdict. Don't report `passed` if §4a's sanity check tripped — surface as
  `inconclusive` with the specific signal.
- If the user wants to inspect a test or run themselves, point them at the
  dashboard link from the CLI output (`dashboardUrl` in JSON; a `Dashboard:` line
  in text mode) — `test create` and `--wait` terminal output carry one.
- If failed, a one-line summary of the bundle's root-cause hypothesis and
  recommended fix target. **Don't auto-fix** on that alone — the recommendation
  can be wrong; the human should look.

*Last updated: July 2026*