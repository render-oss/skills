# Replay Diagnosis and Recovery Verification

Read [flows.md](flows.md) for flow APIs, execution rules, retry behavior, and external-write idempotency. Use this reference to investigate recorded history or verify recovery.

## Diagnose a replay mismatch

A replay mismatch is a terminal error that fails the run. Preserve the history and investigate before proposing a repair:

1. Locate the first divergent call in recorded history and compare **all three** between the recorded and replayed calls:
   - **Step order / position**
   - **Step name**
   - **Serialized step inputs**
2. Trace those differences to non-deterministic orchestration outside steps: clock reads, randomness, external reads, or unstable iteration.
3. Reproduce the divergence with an isolated recorded-history fixture.

Runs retain their starting image/version: redeploying alone neither changes their replay code nor repairs/tests a mismatch. Do not discard history to bypass the error.

## Recovery verification

**Distinguish three verification tiers** (and state explicitly when generated code was not executed): (1) **plain-helper unit tests**, (2) **SDK fake-backend replay fixtures** (`python/render/workflows/tests/test_flow.py` / `typescript/src/workflows/durable/flow.test.ts`), and (3) **end-to-end recovery against a compatible deployed backend** (a local process exit is not a substitute for node loss).

Run the SDK replay unit tests from an isolated SDK checkout with its declared dependencies to check the local implementation. Passing fake-backend tests does not establish CLI or deployed recovery support.

For the internal staging harness, use the smoke apps in `internal-examples/durability` and `internal-examples/durability-typescript` from `feature/durability`, pinned to the same commit. `smoke_inline_retry` verifies inline retry; `smoke_replay` verifies completed-step reuse after node loss. Replay requires deployed step-history REST readers and explicit permission to terminate the staging node, which can affect other workloads. A process exit is terminal in this runtime and is not a substitute for node loss.

Use a disposable development workflow and test data. Verify the backend supports recovery; do not kill production processes as a test.

1. Unit-test plain helpers and run the complete workflow once. Confirm expected output and ordered step history.
2. With the environment's supported fault-injection mechanism, interrupt after a completed step has been recorded and before the next finishes. A user cancellation or thrown business error is not a substitute for infrastructure failure.
3. Confirm recovery belongs to the same logical run and uses the original code version. Previously completed bodies must not execute again. Use recorded history and external invocation counters, not only final output.
4. Interrupt a step mid-attempt and verify retry counts continue across recovery and respect the configured limit. Test the exhausted-budget outcome.
5. Test a write that succeeds before its completion is recorded. Verify the business operation is deduplicated even if its body executes again.
6. In an isolated replay fixture or supported test harness, change a recorded step's name/input/order and verify a terminal determinism failure. Deploying new code is not a reliable mismatch test because existing runs retain their original version.
7. Verify registered tasks passed to `ctx.step` (and nested `ctx.*` calls inside a step body) are rejected, and verify concurrency behavior for the selected SDK (Python flows reject concurrent `ctx.*` calls; TypeScript SDK 1.15.0+ replays parallel `ctx.step` / `ctx.sleep` / `ctx.invoke` in completion order).

If fault injection or durable runtime access is unavailable, report the untested cases explicitly. Function tests, static checks, fixture replay, and deployed recovery tests provide different evidence; do not collapse them into “durability verified.”

## Sleep and Invocation Verification

Run these checks in a disposable development environment. A successful inline-step run does not establish sleep or child-task invocation behavior on its own.

- **Sleep:** Record a completed step before a bounded sleep and an observable step after it. Confirm the same logical run resumes, the earlier step body is not repeated, and the after-sleep step runs after the recorded wake time. For a wait long enough to suspend, verify suspension and a new attempt rather than inferring released compute from elapsed time. Check cancellation while sleeping and duration validation, including rejection above the currently supported maximum, without waiting 30 days.
- **Invocation:** Record the child task-run ID and verify its result reaches the resumed parent. Check the child task's retry and terminal-failure behavior. Replay the parent while it waits and confirm it reuses that child run rather than starting another. Distinguish task execution, parent suspension, and parent resumption in the observed history.

Report SDK-only fixtures, backend execution, and actual suspension/resumption separately. Do not report a feature-branch implementation or a pending release milestone as live verification.
