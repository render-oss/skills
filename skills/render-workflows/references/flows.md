# Flows

Define flow orchestration with `@app.flow` in Python (`async def` in SDK 1.14.0+) or `flow()` in TypeScript, and put work inside `ctx.step` calls (sequential in Python; sequential or parallel in TypeScript SDK 1.15.0+). Completed steps return their recorded results when the flow recovers.

## Availability

Python and TypeScript SDK **1.7.0+** expose durable flows (`@app.flow` / `flow()`), named inline steps (`ctx.step`), and flow-run client APIs (`start_flow`/`run_flow`, `startFlow`/`runFlow`). Later releases extend flow behavior and CLI tooling:

- **SDK 1.8.0+ (Python)**: a flow can catch `StepError` from an exhausted step and run fallback logic; replay preserves the recorded final attempt. (In Python SDK 1.7.0, an exhausted step remained fatal even if caught.)
- **SDK 1.9.0+**: adds `suspended` and `sleeping` status values on `FlowRunStatus`. **Breaking (Python)**: drops Python 3.10; requires **Python 3.11+**.
- **SDK 1.10.0+**: TypeScript `StepError` includes step name and original error type in its message (`stepName` and `originalMessage` preserve structured values); Python fixes lost completion-write races and interrupted steps resuming past retries.
- **SDK 1.14.0+ (Python)**: adds `await ctx.sleep(duration)` (5s–30d), `await ctx.invoke(task, *args)`, `async def` step functions (sharing an event loop within an attempt), and `FlowSuspended` (`BaseException`, let it propagate). **Breaking:** `@app.flow` now **requires `async def` flows and `await` on every `ctx` call** (`await ctx.step(...)`, `await ctx.sleep(...)`, `await ctx.invoke(...)`); sync `def` flows raise `ValueError`. Python flows still run one `ctx` call at a time (`asyncio.gather`, `asyncio.TaskGroup`, or `create_task` over `ctx.*` fails the run). *(Python SDK 1.7.0–1.13.0 required sync `def` flows and steps without `await`.)*
- **SDK 1.14.0+ (TypeScript)**: adds `ctx.sleep(duration)` (5s–30d) and `ctx.invoke(task, [args])` (starts the task immediately when called, allowing parallel `ctx.invoke` before awaiting).
- **SDK 1.15.0+ (TypeScript)**: enables parallel `ctx.step`, `Promise.all`, and `Promise.race` over `ctx.step`, `ctx.sleep`, and `ctx.invoke` inside a flow, replaying them in completion order.
- **SDK 1.16.0+ (Python)**: adds `await ctx.wait_for_signal(channel_name)`.
- **SDK 1.17.0+ (TypeScript)**: adds `ctx.waitForSignal(channelName)`.
- **CLI 2.35.0+**: adds `render workflows flows` commands (`list`, `get`, `runs start/list/show/cancel`, `runs steps list/show`).
- **CLI 2.36.0+**: `render workflows list` includes flows; `render workflows flows list` defaults to each workflow's default version (`--all-versions` for every version) and opens an interactive table in a terminal.
- **CLI 2.37.0+**: `render workflows dev` runs durable flows with inline `ctx.step` and detached tasks, logs step start/retry/complete/fail events, and replays a flow after its process crashes. Adds `render workflows flows list --local`; `render workflows tasks list --local` no longer lists flows.
- **CLI 2.38.0+**: adds `render workflows flows runs steps attempts list` and `show` to inspect inline step attempts and derived outcomes.
- **CLI 2.42.0+**: `render workflows dev` runs flows using `ctx.sleep` and `ctx.invoke` (reporting `paused` status while sleeping or waiting on child tasks) and records completion order for concurrent TypeScript steps on replay.
- **CLI 2.45.0+**: adds `render workflows signals send` to send a signal to a flow run.

SDK 1.5.0 does not expose flow entry points, and CLI versions before 2.37.0 do not run durable flows locally. An SDK upgrade alone does not establish deployed backend availability.

Check Python and TypeScript independently. SDK 1.7.0+ uses Python `@app.flow` and exports TypeScript `flow` from `@renderinc/sdk/workflows`. Confirm these exports before generating code; do not infer the TypeScript import from the Python decorator or product terminology.

| Capability | Behavior |
| --- | --- |
| TypeScript `flow()` / Python `@app.flow` | Durable entry point (SDK 1.7.0+; Python **1.14.0+** requires `async def` flows and `await ctx.*`) |
| `ctx.step` | Inline execution of plain or anonymous functions, with recorded results and per-step retries (SDK 1.7.0+; Python 1.14.0+ supports both sync `def` and `async def` step functions; TypeScript 1.15.0+ supports parallel `ctx.step`) |
| Catchable `StepError` fallback | Supported in TypeScript SDK 1.7.0+ (`stepName`/`originalMessage` in 1.10.0+) and Python SDK 1.8.0+ (`from render.workflows import StepError`) |
| Recovery and replay | Resume after infrastructure failure using recorded history |
| Local CLI durable flows & crash replay | Supported in `render workflows dev` with CLI 2.37.0+ (`render workflows flows list --local`) for inline steps, and CLI 2.42.0+ for `ctx.sleep`, `ctx.invoke`, and concurrent step replay; deployed recovery still requires backend verification |
| Deployed CLI flow & step inspection | Supported in CLI 2.35.0+ (`render workflows flows ...`); inline step attempts inspection in CLI 2.38.0+ (`... steps attempts list/show`) |
| Flow → task invocation (`ctx.invoke`) | Handoff to a registered task on separate compute with flow suspension (SDK 1.14.0+); replay reuses the recorded child run and result. See [invocation and suspension](#flow-to-task-invocation-and-suspension). |
| Durable sleep (`ctx.sleep`) | Suspend-and-resume timer from 5 seconds to 30 days per sleep (SDK 1.14.0+); releases compute while suspended and replays on wake. See [durable sleep](#durable-sleep). |
| Signal waits (`ctx.wait_for_signal` / `ctx.waitForSignal`) | Suspend until a signal arrives on a named channel (Python SDK 1.16.0+, TypeScript SDK 1.17.0+). See [signals](#signals). |
| Parallel durable calls | Supported in TypeScript SDK **1.14.0+** (`ctx.invoke`) and **1.15.0+** (`Promise.all` / `Promise.race` over `ctx.step`, `ctx.sleep`, `ctx.invoke`). **Not supported in Python** (one `ctx` call at a time; use a batch task via `await ctx.invoke(...)` for parallel `ctx.run` fan-out). |

Verify signatures against the installed SDK and the current SDK reference before adapting these examples to an existing project. In Python (and on TypeScript SDK < 1.14.0 for `ctx.invoke` / < 1.15.0 for `ctx.step`), parallel durable calls (`asyncio.gather`, `asyncio.TaskGroup`, `create_task`, or `Promise.all` over `ctx.*`) are not supported—ordinary-task `ctx.run` concurrency does not establish parallel durable calls.

```bash
python -c 'import render; from render import FlowContext, Workflows; print(render.__version__, hasattr(Workflows, "flow"))'
node -e 'import("@renderinc/sdk/workflows").then((m) => console.log(typeof m.flow, typeof m.StepError))'
```

The Python check prints the SDK version and `True` and the TypeScript check prints `function function` when flows are supported. When generating flow code for a project whose installed SDK you have not inspected, explicitly tell the user to run this check to confirm their installed SDK exports `flow` before relying on it. If the import fails, or the checks print `False` or `undefined`, the installed SDK predates flows. Do not upgrade the SDK unless the user asks. Read the SDK changelog first, and verify signatures against the installed package, because the flow API is still evolving.

## Durable Sleep

**How durable sleep works:** Durable sleep records the wait, suspends the flow (releasing its compute), and on wake starts a new execution attempt that replays recorded history—reusing completed step results without re-running them—and continues after the wait. A process-local `time.sleep`, `asyncio.sleep`, or JavaScript timer is not a durable substitute, even inside an inline step. Short waits may complete in-process, so do not promise that every sleep suspends the container.

Each sleep must be between **5 seconds and 30 days** (durations outside that range or in an unsupported format raise `ValueError` in Python / throw `RenderError` in TypeScript). Do not promise a longer single wait or present chained sleeps as a verified way around run-lifetime limits; check the current Workflows limits before implementing long waits.

- **Python (SDK 1.14.0+)**: `await ctx.sleep(duration)` where `duration` is a `datetime.timedelta` or a duration string with a whole number and one unit (`ms`, `s`, `m`, `h`, or `d`), such as `"30s"`, `"90m"`, or `"2d"`. When an attempt suspends, `ctx` calls raise `FlowSuspended` (a `BaseException`, so `except Exception` does not catch it); let it propagate.
- **TypeScript (SDK 1.14.0+)**: `await ctx.sleep(duration)` where `duration` is a `DurationString` (`"30s"`, `"90m"`, `"2d"`), a whole number of milliseconds, or a `Temporal.Duration` (in days or smaller units).

Call `ctx.sleep` directly from the flow function (outside inline steps) and preserve its duration and position across replay.

## Flow-to-task Invocation and Suspension

`ctx.invoke` hands work to a **registered task** with its own task run, compute, and retry policy. The flow records the child invocation and suspends while waiting for its result, then replays and continues when the child completes. This differs from `ctx.step`, which runs a plain helper inline in the flow's process.

- **Python (SDK 1.14.0+)**: `await ctx.invoke(task, *args)` — positional arguments only (keyword arguments raise `TypeError`). The task starts when `invoke` is called; await the result before making the next `ctx` call (Python allows one `ctx` call at a time). Raises `StepError` if the task fails for good.
- **TypeScript (SDK 1.14.0+)**: `await ctx.invoke(task, [args])` — pass arguments as an array. The task starts immediately and the flow waits only when it awaits the returned promise (so starting multiple `ctx.invoke` calls before awaiting runs them in parallel on TS 1.14.0+). Rejects with `StepError` if the task fails.

Replay reuses the recorded child run and result instead of starting a duplicate. Configure task retries on the registered task and retain idempotency for its external effects.

Do not replace durable invocation with an unrecorded SDK client call (`start_task`/`startTask`) inside a flow or pass a registered task to `ctx.step`—neither suspends the flow or preserves a recorded child run across replay. In Python (and for portable Python + TypeScript flows), do not run parallel `ctx.invoke`—instead invoke a single batch task via `await ctx.invoke(...)` that fans out over `ctx.run`.

For both capabilities, follow [recovery verification](durability.md#sleep-and-invocation-verification) before reporting live suspension or resumption as tested.

## Signals

`ctx.wait_for_signal` / `ctx.waitForSignal` pauses a flow until a signal is sent to the flow run on a named channel (for example, a human approval), and returns its JSON payload (`None` / `undefined` if sent without one). It follows the same suspend-and-replay pattern as [`ctx.invoke`](#flow-to-task-invocation-and-suspension), but has no deadline; in TypeScript, race it with `ctx.sleep` to time out.

- **Python (SDK 1.16.0+)**: `await ctx.wait_for_signal(channel_name)`
- **TypeScript (SDK 1.17.0+)**: `await ctx.waitForSignal<T>(channelName)`
- **Payloads are limited to 250 KB** of JSON. Pass large data by reference (an object key or database ID), not in the signal.
- A channel keeps its first signal: every wait on that channel, even one started after the signal was sent, returns the same payload. Use a distinct channel per event.

Send with `render workflows signals send <flow-run-id> <channel> --payload='{"approved": true}'` (CLI 2.45.0+) or `POST /v1/flow-runs/{flowRunId}/signals/{channelName}` with body `{"payload": ...}`. The sender needs the flow run ID (`ctx.metadata.flow_run_id` / `ctx.metadata.flowRunId`).

## Adopt Flows from Task Orchestration

Extract work into plain helpers, place external reads and side effects inside those helpers, and call them sequentially with named `ctx.step` calls and explicit step retries. Keep inputs and results JSON-serializable and pass stable operation identities into external writes. Retain task fan-out where parallel independent execution is required.

Verify flow registration and triggering with the selected SDK before switching callers, then follow [recovery verification](durability.md#recovery-verification). This changes execution behavior; replacing a decorator alone is insufficient. Existing runs keep their starting version and history.

## Inline functions versus registered tasks

`ctx.step` takes a plain or anonymous function, not a registered task. Every step needs an explicit, stable name as its first argument. Inline functions receive their own arguments, not a task context.

For shared logic, define a plain helper and wrap it in a registered task when task execution is needed. A flow can use the helper inline via `ctx.step`, or hand off to the registered task on isolated compute via `ctx.invoke` (do not emulate durable invocation with an unrecorded SDK client call).

## Python

In Python SDK **1.14.0+**, flows must be `async def` and await every `ctx` call (`await ctx.step(...)`, `await ctx.sleep(...)`, `await ctx.invoke(...)`). `@app.flow` raises `ValueError` for a synchronous `def` flow. Step functions can be either synchronous `def` or `async def` (async steps in one attempt share an event loop, so loop-bound clients can be reused across them). *(If maintaining a pinned Python SDK 1.7.0–1.13.0 project without upgrading, flows and steps were synchronous `def` without `await`.)*

Define plain functions (and any registered tasks you want to invoke on isolated compute), then call them with `await ctx.step`, `await ctx.sleep`, and `await ctx.invoke`:

```python
from render import FlowContext, Retry, TaskContext, Workflows

app = Workflows()


def normalize(text: str) -> str:
    return " ".join(text.split())


async def count_words(text: str) -> int:
    return len(text.split())


@app.task(retry=Retry(max_retries=2, wait_duration_ms=1000, backoff_scaling=2.0))
def summarize(_ctx: TaskContext, text: str, count: int) -> dict:
    return {"text": text, "word_count": count}


@app.flow
async def summarize_text(ctx: FlowContext, text: str) -> dict:
    retry = Retry(max_retries=3, wait_duration_ms=1000, backoff_scaling=2.0)
    normalized = await ctx.step("normalize", normalize, text, retry=retry)
    count = await ctx.step("count_words", count_words, normalized, retry=retry)
    await ctx.sleep("10s")
    return await ctx.invoke(summarize, normalized, count)


if __name__ == "__main__":
    app.start()
```

Pass the stable step name first, then the function and its positional arguments; `retry` is a keyword option. Use a named wrapper or `functools.partial` for helpers requiring keyword arguments. `ctx.invoke` takes a registered `@app.task` and positional arguments only. Keep explicit inputs visible rather than hiding changing data in a closure.

## TypeScript

SDK 1.7.0+ exports `flow` (`1.14.0+` adds `ctx.sleep` and `ctx.invoke`; `1.15.0+` adds parallel `ctx.step`). TypeScript steps return promises. Pass the stable step name first, then the function and its arguments in an array, put step options last, and await each step:

```typescript
import { flow, task, type TaskContext } from "@renderinc/sdk/workflows";

function normalize(text: string): string {
  return text.trim().split(/\s+/).filter(Boolean).join(" ");
}

function countWords(text: string): number {
  return text ? text.split(" ").length : 0;
}

const summarize = task(
  { name: "summarize", retry: { maxRetries: 2, waitDurationMs: 1000, backoffScaling: 2.0 } },
  (_ctx: TaskContext, text: string, count: number) => ({ text, word_count: count }),
);

flow({ name: "summarizeText" }, async (ctx, text: string) => {
  const retry = { maxRetries: 3, waitDurationMs: 1000, backoffScaling: 2.0 };
  const normalized = await ctx.step("normalize", normalize, [text], { retry });
  const count = await ctx.step("countWords", countWords, [normalized], { retry });
  await ctx.sleep("10s");
  return await ctx.invoke(summarize, [normalized, count]);
});
```

For an anonymous step, use `await ctx.step("stableName", () => value, { retry })`. Capture nondeterministic results in a step once; include inputs explicitly when they determine the result.

## API Reference

| Concept | Python | TypeScript |
|---|---|---|
| Imports | `from render import FlowContext, Retry, Workflows` | `import { flow } from "@renderinc/sdk/workflows"` |
| Register | `@app.flow` or `@app.flow(name=..., timeout_seconds=..., plan=...)` | `flow({ name, timeoutSeconds?, plan? }, fn)` |
| Flow function | `async def` required (SDK 1.14.0+; sync `def` raises `ValueError`; sync-only in 1.7.0–1.13.0) | Sync or async |
| Run a step | `await ctx.step(name, fn, *args, retry=None)` | `await ctx.step(name, fn, [args], { retry })` |
| Step name | Required first argument | Required first argument |
| Step function | Sync `def` or `async def` (SDK 1.14.0+; sync-only in 1.7.0–1.13.0) | Sync or async |
| Durable sleep | `await ctx.sleep(duration)` (`timedelta \| str`, 5s–30d, SDK 1.14.0+) | `await ctx.sleep(duration)` (`DurationString \| number \| Temporal.Duration`, 5s–30d, SDK 1.14.0+) |
| Invoke a task | `await ctx.invoke(task, *args)` (positional args only, SDK 1.14.0+) | `await ctx.invoke(task, [args])` (SDK 1.14.0+) |
| Wait for a signal | `await ctx.wait_for_signal(channel_name)` (payload or `None`, SDK 1.16.0+) | `await ctx.waitForSignal(channelName)` (payload or `undefined`, SDK 1.17.0+) |
| Parallel `ctx` calls | Not supported (one `ctx` call at a time) | `Promise.all` / `Promise.race` over `ctx.invoke` (1.14.0+) and `ctx.step` / `ctx.sleep` / `ctx.invoke` (1.15.0+) |
| Catch a failed step | `except StepError:` (`from render.workflows import StepError`, SDK 1.8.0+; fatal in SDK 1.7.0) | `catch (error)` with `error instanceof StepError` (`stepName`/`originalMessage` in SDK 1.10.0+) |
| Suspension signal | `FlowSuspended` (`BaseException`, SDK 1.14.0+; let it propagate) | Runtime-managed |
| Run ID | `ctx.metadata.flow_run_id` | `ctx.metadata.flowRunId` |
| Start the server | `app.start()` | Automatic in the workflow environment |

Python `ctx.step` reserves its keyword arguments for `retry`, and `ctx.invoke` accepts positional arguments only. Pass step/task arguments positionally, or bind keyword arguments with `functools.partial` for `ctx.step`.

Flows and tasks can be registered in the same workflow service. Python registers both on the same `Workflows` app.

## Rules for Flow Code

A new workflow attempt runs the orchestration function from the top. Completed steps return their saved result. Code outside steps executes again, so it must make the same durable calls in the same order with the same inputs.

Put clock reads, UUID generation, randomness, external reads, model calls, and side effects inside steps when they affect subsequent execution. Use stable ordering when iterating over inputs. Keep arguments and results JSON-serializable; do not rely on object identity, shared mutations, files, or memory surviving a restart.

### Concurrency and sequential calls

- **Python (SDK 1.14.0+)**: Only one `ctx` call can be active at a time. Await each `ctx.step`, `ctx.sleep`, or `ctx.invoke` before making the next `ctx` call; calling `asyncio.gather`, `asyncio.TaskGroup`, or `create_task` over `ctx.*` fails the run.
- **TypeScript (SDK 1.15.0+)**: A flow can start multiple `ctx.step`, `ctx.sleep`, and `ctx.invoke` calls before awaiting them (for example with `Promise.all` or `Promise.race`), and replay settles them in the order they finished (`1.14.0` added parallel `ctx.invoke`; earlier TS versions require awaiting `ctx` calls one at a time).
- **Flow + parallel fan-out across separate compute**: For Python flows (and portable cross-language flows), orchestrate in a `flow()`, call a single registered batch `task()` via `await ctx.invoke(...)`, and let that batch task fan out with `asyncio.gather` / `Promise.all` over `ctx.run`. In TypeScript 1.14.0+, a flow can also fan out directly across separate compute with `Promise.all(items.map((x) => ctx.invoke(workerTask, [x])))`.
- **Composition boundaries**: no nested flows (`flow` cannot invoke `flow`; `task` cannot run a `flow`), no `ctx.step` inside a task (`TaskContext` only has `ctx.run`), and no nested `ctx.*` calls inside a step body.

Step arguments and results are recorded as JSON, and `ctx.step` returns the decoded value on the first run as well as on replays. A TypeScript `Date` comes back as a string. A step whose arguments or result cannot be encoded fails without retrying.

For a divergent replay, follow [replay diagnosis](durability.md#diagnose-a-replay-mismatch).

### Durable agents and large payloads

For agentic or multi-turn workflows, keep the orchestration loop in `flow()` and wrap model or tool calls in `ctx.step` (or `ctx.invoke` for heavy/isolated tools). Externalize large or growing payloads (such as conversation transcripts or binary blobs) to a database or object storage and pass references/IDs between steps to avoid step payload spills (>250 KB) and terminal `WorkflowLimitError` limits.

## Retries, recovery, and side effects

For duplicate external effects, first reconcile step/attempt history with the provider’s transaction records. Explain the possible write-before-recording window as a hypothesis until those records establish the cause.

Recovery and step retries are separate mechanisms: infrastructure recovery replays the orchestration and reuses recorded results; a step retry policy controls whether an unfinished or failed step body can execute again. Flows do not accept a retry policy, and Python's `default_retry` does not apply to them. A step without `retry` defaults to 0 retries (runs once)—unlike `task()`, which retries up to 3 times by default. An infrastructure interruption during a step consumes that step's retry budget. Exhausted steps fail, and OOM kills are terminal, including an OOM inside an inline step (not recoverable via step retries). Isolating memory-heavy or unpredictable work in a registered `task()` via `ctx.invoke` contains child-container OOMs as a catchable `StepError` in the flow.

### Failed Steps

In TypeScript (SDK 1.7.0+), an exhausted step throws `StepError`, which the flow can catch before running a fallback step. Import it from `@renderinc/sdk/workflows`, catch only that error, and rethrow other errors. In TypeScript SDK **1.10.0+**, `StepError.message` includes the step name and original error type, while `error.stepName` and `error.originalMessage` preserve the structured fields.

In Python SDK **1.8.0+**, an exhausted step raises `StepError` (`from render.workflows import StepError`), which the flow can catch and handle before continuing; an uncaught `StepError` fails the run with the last step error, and replay preserves the recorded attempt. Python SDK **1.7.0** kept an exhausted step fatal even if caught — check the installed version before generating a Python `except StepError:` fallback.

A determinism error, a `WorkflowLimitError`, a context call from inside a step, or a canceled run is terminal and stops the run even when flow code catches the error.

### External side effects

- **At-least-once semantics apply to every step body**: recorded memoization reuses completed results on replay, but steps still have **at-least-once** execution semantics. An external write can succeed before its completion is recorded, so recovery may repeat it. **Even a UUID- or key-generating step body can run again if interrupted before recording**—never claim any step body executes exactly once.
- **Deduplicate external writes with a stable business-operation key**: use an idempotency key derived from the business operation (or a database uniqueness constraint/transaction), reused across retries and replay; generating a new UUID on every retry attempt defeats deduplication. Show that identity flowing into the actual write (for example, `document_id` into an upsert); a comment saying “make this idempotent” or a save helper that only returns a dictionary does not implement persistence. Recorded outputs alone do not guarantee exactly-once business effects.
- **Investigate duplicate effects before retrying or refunding**: (1) **inspect workflow step and attempt history** (`render workflows flows runs steps list` / `attempts list`), **and** (2) **reconcile against the payment or external provider's transaction records** (and the idempotency keys actually received). Treat the write-before-recording window as a hypothesis until both records establish the cause.

## Current Limitations

No nested flows (`flow` cannot invoke `flow`; `task` cannot run a `flow` through `ctx.run`—start flows with the SDK client, CLI, or API), no `ctx.step` inside a task (`TaskContext` only has `ctx.run`), and no nested `ctx.*` calls inside a step body. Built-in webhook triggers are not supported; do not invent context methods. In Python flows (and TypeScript SDK < 1.14.0 for `ctx.invoke` / < 1.15.0 for `ctx.step`), parallel `ctx.*` calls (`asyncio.gather`, `asyncio.TaskGroup`, `create_task`) are not supported—run one `ctx` call at a time or delegate fan-out to a batch task via `ctx.invoke`.

## Start Flow Runs

Flow slugs use `{workflow-slug}/{flow-name}`. Append `:version` to run a specific version; otherwise the latest version runs.

Python (SDK 1.6.0+ includes non-blocking `start_flow()`; SDK 1.7.0+ adds `run_flow()`, which polls until terminal state and raises `FlowRunError` on failure/cancellation):

```python
from render import Render

render = Render()

# Start without waiting (deduplicates caller retries for 24 hours):
started = render.workflows.start_flow(
    "my-workflow/summarize_text",
    ["hello world"],
    idempotency_key="summarize-document-123",
)

# Or start and wait for completion:
details = render.workflows.run_flow(
    "my-workflow/summarize_text",
    ["hello world"],
    idempotency_key="summarize-document-123",
)
print(details.status, details.results)
```

TypeScript (SDK 1.7.0+):

```typescript
import { Render } from "@renderinc/sdk";

const render = new Render();

// Start without waiting:
const started = await render.workflows.startFlow(
  "my-workflow/summarizeText",
  ["hello world"],
  { idempotencyKey: "summarize-document-123" },
);

// Or start and wait for completion:
const details = await render.workflows.runFlow(
  "my-workflow/summarizeText",
  ["hello world"],
  { idempotencyKey: "summarize-document-123" },
);
console.log(details.status, details.results);
```

| Operation | Python `Render` / `RenderAsync` | TypeScript `Render` |
|---|---|---|
| Start without waiting | `start_flow()` (SDK 1.6.0+) | `startFlow()` (SDK 1.7.0+) |
| Start and wait | `run_flow()` (SDK 1.7.0+) | `runFlow()` (SDK 1.7.0+) |
| Get details | `get_flow_run()` | `getFlowRun()` |
| List runs | `list_flow_runs()` | `listFlowRuns()` |
| Cancel a run | `cancel_flow_run()` | `cancelFlowRun()` |

A flow run finishes as `succeeded`, `failed`, or `canceled` (`FlowRunStatus` also accepts `suspended` and `sleeping` in SDK 1.9.0+). Use a JSON array for positional input. Python flows also accept a JSON object for named input. Note: Python `run_flow()` raises `FlowRunError` when the run fails or is canceled, whereas TypeScript `runFlow()` resolves with the terminal `FlowRunDetails` (check `details.status`).

## Inspect Deployed Flows with the CLI

CLI **2.35.0+** provides `render workflows flows` commands (and CLI **2.36.0+** adds flows to the interactive `render workflows list` menu and defaults `flows list` to each workflow's default version — pass `--all-versions` to include older versions). CLI **2.38.0+** adds inline step attempt inspection (`... steps attempts list` and `show`). Run `render --version` if a subcommand is missing.

```bash
render workflows flows list
render workflows flows list --workflow my-workflow --all-versions
render workflows flows get <flow-id>
render workflows flows runs start my-workflow/summarize_text --input='["hello world"]' -o json
render workflows flows runs list --flow-slug my-workflow/summarize_text -o text
render workflows flows runs show <flow-run-id> -o json
render workflows flows runs steps list <flow-run-id>
render workflows flows runs steps show <flow-run-id> <step-seq>
render workflows flows runs steps attempts list <flow-run-id> <step-seq>
render workflows flows runs steps attempts show <flow-run-id> <step-seq> <attempt>
render workflows flows runs cancel <flow-run-id>
```

`flows runs start` accepts `--input-file` and `--idempotency-key`. `steps attempts` numbers attempts starting from `1` and accepts `--step-key` when narrowing to a specific step key. Use the step and attempt commands to see each recorded step, its retry attempts, and its error when a run fails.

## Local Development

CLI **2.37.0+** runs durable flows locally in `render workflows dev` for inline `ctx.step` calls and detached tasks: it logs step starts, retries, completions, and failures, and replays a flow if its subprocess crashes. CLI **2.42.0+** adds local `ctx.sleep` and `ctx.invoke` execution (reporting `paused` while sleeping or waiting on child tasks) and records completion order for concurrent TypeScript steps on replay.

- List registered local flows with `render workflows flows list --local` (starting in CLI **2.37.0**, `render workflows tasks list --local` no longer includes flows).
- Run a local flow interactively from `render workflows flows list --local`, or non-interactively through the local dev server's task-run route: `render workflows start <flow-name> --local --input='[...]' -o json` and `render workflows tasks runs show <run-id> --local -o json` (or `RENDER_USE_LOCAL_DEV=true` with `runTask`/`run_task`). Note that local `tasks runs show --local` reports terminal success as `"completed"`, whereas deployed `flows runs show` reports `"succeeded"`. Deployed flows use `render workflows flows runs ...` and `runFlow`/`run_flow`.
- Older CLI versions (< 2.37.0) do not support local flow execution or replay; upgrade the CLI (`brew upgrade render`) or test plain helpers locally and validate on a deployed workflow.

Local dev replay does not replace deployed backend verification. Follow [recovery verification](durability.md#recovery-verification) to distinguish local dev testing from deployed recovery and replay verification.

## API sources

- [Render SDK releases](https://github.com/render-oss/sdk/releases) (flows introduced in `v1.7.0`, Python catchable `StepError` in `v1.8.0`, Python 3.11+ requirement in `v1.9.0`, TS structured `StepError` in `v1.10.0`, `ctx.sleep` & `ctx.invoke` plus breaking Python `async def` flows in `v1.14.0`, TS parallel `ctx.step` in `v1.15.0`, Python `ctx.wait_for_signal` in `v1.16.0`, TS `ctx.waitForSignal` in `v1.17.0`)
- [Render CLI releases](https://github.com/render-oss/cli/releases) (`flows` CLI in `v2.35.0`, default-version filtering & TUI in `v2.36.0`, local durable flows & `flows list --local` in `v2.37.0`, `steps attempts` in `v2.38.0`, local `ctx.sleep`/`ctx.invoke` & concurrent step replay in `v2.42.0`, `signals send` in `v2.45.0`)
- Durable context source: [Python `durable_context.py`](https://github.com/render-oss/sdk/blob/main/python/render/workflows/durable_context.py) and [TypeScript `durable/context.ts`](https://github.com/render-oss/sdk/blob/main/typescript/src/workflows/durable/context.ts)
