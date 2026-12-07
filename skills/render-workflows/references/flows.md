# Flows

Define flow orchestration with `@app.flow` in Python or `flow()` in TypeScript, and put work inside sequential `ctx.step` calls. Completed steps return their recorded results when the flow recovers.

## Availability

Python and TypeScript SDK **1.7.0+** expose durable flows (`@app.flow` / `flow()`), named inline steps (`ctx.step`), and flow-run client APIs (`start_flow`/`run_flow`, `startFlow`/`runFlow`). Later releases extend flow behavior and CLI tooling:

- **SDK 1.8.0+ (Python)**: a flow can catch `StepError` from an exhausted step and run fallback logic; replay preserves the recorded final attempt. (In Python SDK 1.7.0, an exhausted step remained fatal even if caught.)
- **SDK 1.9.0+**: adds `suspended` and `sleeping` status values on `FlowRunStatus`. **Breaking (Python)**: drops Python 3.10; requires **Python 3.11+**.
- **SDK 1.10.0+**: TypeScript `StepError` includes step name and original error type in its message (`stepName` and `originalMessage` preserve structured values); Python fixes lost completion-write races and interrupted steps resuming past retries.
- **CLI 2.35.0+**: adds `render workflows flows` commands (`list`, `get`, `runs start/list/show/cancel`, `runs steps list/show`).
- **CLI 2.36.0+**: `render workflows list` includes flows; `render workflows flows list` defaults to each workflow's default version (`--all-versions` for every version) and opens an interactive table in a terminal.
- **CLI 2.37.0+**: `render workflows dev` runs durable flows with inline `ctx.step` and detached tasks, logs step start/retry/complete/fail events, and replays a flow after its process crashes. Adds `render workflows flows list --local`; `render workflows tasks list --local` no longer lists flows.
- **CLI 2.38.0+**: adds `render workflows flows runs steps attempts list` and `show` to inspect inline step attempts and derived outcomes.

SDK 1.5.0 does not expose flow entry points, and CLI versions before 2.37.0 do not run durable flows locally. An SDK upgrade alone does not establish deployed backend availability.

Check Python and TypeScript independently. SDK 1.7.0+ uses Python `@app.flow` and exports TypeScript `flow` from `@renderinc/sdk/workflows`. Confirm these exports before generating code; do not infer the TypeScript import from the Python decorator or product terminology.

| Capability | Behavior |
| --- | --- |
| TypeScript `flow()` / Python `@app.flow` | Durable entry point (SDK 1.7.0+) |
| `ctx.step` | Sequential inline execution of plain or anonymous functions, with recorded results and per-step retries (SDK 1.7.0+) |
| Catchable `StepError` fallback | Supported in TypeScript SDK 1.7.0+ (`stepName`/`originalMessage` in 1.10.0+) and Python SDK 1.8.0+ (`from render.workflows import StepError`) |
| Recovery and replay | Resume after infrastructure failure using recorded history |
| Local CLI durable flows & crash replay | Supported in `render workflows dev` with CLI 2.37.0+ (`render workflows flows list --local`) for inline steps; deployed recovery still requires backend verification |
| Deployed CLI flow & step inspection | Supported in CLI 2.35.0+ (`render workflows flows ...`); inline step attempts inspection in CLI 2.38.0+ (`... steps attempts list/show`) |
| Flow → task invocation (`ctx.invoke`) | Handoff to a registered task on separate compute with flow suspension; replay reuses the recorded child run and result. See [invocation and suspension](#flow-to-task-invocation-and-suspension). |
| Durable sleep (`ctx.sleep`) | Suspend-and-resume timer capped at 30 days per sleep; releases compute while suspended and replays on wake. See [durable sleep](#durable-sleep). |
| Signal waits | Verify an explicit signal API and backend support before use |
| Parallel durable steps | Unsupported by the sequential implementation described here; verify separately if targeting a different implementation |

Verify signatures against the installed SDK and the current SDK reference before adapting these examples to an existing project. External signal waits and parallel durable calls (`Promise.all` / `asyncio.gather` over `ctx.step` or `ctx.invoke`) are not supported; ordinary-task `ctx.run` concurrency does not establish parallel durable calls.

```bash
python -c 'import render; from render import FlowContext, Workflows; print(render.__version__, hasattr(Workflows, "flow"))'
node -e 'import("@renderinc/sdk/workflows").then((m) => console.log(typeof m.flow, typeof m.StepError))'
```

The Python check prints the SDK version and `True` and the TypeScript check prints `function function` when flows are supported. When generating flow code for a project whose installed SDK you have not inspected, explicitly tell the user to run this check to confirm their installed SDK exports `flow` before relying on it. If the import fails, or the checks print `False` or `undefined`, the installed SDK predates flows. Do not upgrade the SDK unless the user asks. Read the SDK changelog first, and verify signatures against the installed package, because the flow API is still evolving.

## Durable Sleep

**How durable sleep works:** Durable sleep records the wait, suspends the flow (releasing its compute), and on wake starts a new execution attempt that replays recorded history—reusing completed step results without re-running them—and continues after the wait. A process-local `time.sleep`, `asyncio.sleep`, or JavaScript timer is not a durable substitute, even inside an inline step. Short waits may complete in-process, so do not promise that every sleep suspends the container.

Each sleep is capped at **30 days**. Do not promise a longer single wait or present chained sleeps as a verified way around run-lifetime limits; check the current Workflows limits and the selected SDK/backend's duration bounds before implementing long waits.

Call `ctx.sleep` directly from the flow function (outside inline steps) and preserve its duration and position across replay. Check the installed SDK's `FlowContext.sleep` signature and accepted duration types/units for the target language before generating code.

## Flow-to-task Invocation and Suspension

`ctx.invoke` hands work to a **registered task** with its own task run, compute, and retry policy. The flow records the child invocation and suspends while waiting for its result, then replays and continues when the child completes. This differs from `ctx.step`, which runs a plain helper inline in the flow's process.

Check the language-specific `FlowContext.invoke` signature and start/wait contract in the installed SDK (do not assume Python and TypeScript return or await the result identically). Replay reuses the recorded child run and result instead of starting a duplicate. Configure task retries on the registered task and retain idempotency for its external effects.

Do not replace durable invocation with an unrecorded SDK client call (`start_task`/`startTask`) inside a flow or pass a registered task to `ctx.step`—neither suspends the flow or preserves a recorded child run across replay. Invocation and suspension do not imply support for external signals or parallel durable calls (do not run parallel `ctx.invoke` or `ctx.step`; for flow + parallel fan-out, invoke a single batch task via `ctx.invoke` that fans out over `ctx.run`).

For both capabilities, follow [recovery verification](durability.md#sleep-and-invocation-verification) before reporting live suspension or resumption as tested.

## Adopt Flows from Task Orchestration

Extract work into plain helpers, place external reads and side effects inside those helpers, and call them sequentially with named `ctx.step` calls and explicit step retries. Keep inputs and results JSON-serializable and pass stable operation identities into external writes. Retain task fan-out where parallel independent execution is required.

Verify flow registration and triggering with the selected SDK before switching callers, then follow [recovery verification](durability.md#recovery-verification). This changes execution behavior; replacing a decorator alone is insufficient. Existing runs keep their starting version and history.

## Inline functions versus registered tasks

`ctx.step` takes a plain or anonymous function, not a registered task. Every step needs an explicit, stable name as its first argument. Inline functions receive their own arguments, not a task context.

For shared logic, define a plain helper and wrap it in a registered task when task execution is needed. A flow can use the helper inline via `ctx.step`, or hand off to the registered task on isolated compute via `ctx.invoke` (do not emulate durable invocation with an unrecorded SDK client call).

## Python

Use synchronous workflow definitions and synchronous step functions in Python. `ctx.step` returns the result directly.

Define plain functions, then call them as steps with an explicit retry policy:

```python
from render import FlowContext, Retry, Workflows

app = Workflows()


def normalize(text: str) -> str:
    return " ".join(text.split())


def count_words(text: str) -> int:
    return len(text.split())


def summarize(text: str, count: int) -> dict:
    return {"text": text, "word_count": count}


@app.flow
def summarize_text(ctx: FlowContext, text: str) -> dict:
    retry = Retry(max_retries=3, wait_duration_ms=1000, backoff_scaling=2.0)
    normalized = ctx.step("normalize", normalize, text, retry=retry)
    count = ctx.step("count_words", count_words, normalized, retry=retry)
    return ctx.step("summarize", summarize, normalized, count, retry=retry)


if __name__ == "__main__":
    app.start()
```

Pass the stable step name first, then the function and its positional arguments; `retry` is a keyword option. Use a named wrapper for helpers requiring keyword arguments. Keep explicit inputs visible rather than hiding changing data in a closure.

## TypeScript

SDK 1.7.0 exports `flow`; SDK 1.5.0 exports neither this durable entry point nor `workflow`. TypeScript steps return promises. Pass the stable step name first, then the function and its arguments in an array, put step options last, and await each step:

```typescript
import { flow } from "@renderinc/sdk/workflows";

function normalize(text: string): string {
  return text.trim().split(/\s+/).filter(Boolean).join(" ");
}

function countWords(text: string): number {
  return text ? text.split(" ").length : 0;
}

function summarize(text: string, count: number) {
  return { text, word_count: count };
}

flow({ name: "summarizeText" }, async (ctx, text: string) => {
  const retry = { maxRetries: 3, waitDurationMs: 1000, backoffScaling: 2.0 };
  const normalized = await ctx.step("normalize", normalize, [text], { retry });
  const count = await ctx.step("countWords", countWords, [normalized], { retry });
  return await ctx.step("summarize", summarize, [normalized, count], { retry });
});
```

For an anonymous step, use `await ctx.step("stableName", () => value, { retry })`. Capture nondeterministic results in a step once; include inputs explicitly when they determine the result.

## API Reference

| Concept | Python | TypeScript |
|---|---|---|
| Imports | `from render import FlowContext, Retry, Workflows` | `import { flow } from "@renderinc/sdk/workflows"` |
| Register | `@app.flow` or `@app.flow(name=..., timeout_seconds=..., plan=...)` | `flow({ name, timeoutSeconds?, plan? }, fn)` |
| Flow function | Sync only | Sync or async |
| Run a step | `ctx.step(name, fn, *args, retry=None)` | `await ctx.step(name, fn, [args], { retry })` |
| Step name | Required first argument | Required first argument |
| Step function | Sync only | Sync or async |
| Catch a failed step | `except StepError:` (`from render.workflows import StepError`, SDK 1.8.0+; fatal in SDK 1.7.0) | `catch (error)` with `error instanceof StepError` (`stepName`/`originalMessage` in SDK 1.10.0+) |
| Run ID | `ctx.metadata.flow_run_id` | `ctx.metadata.flowRunId` |
| Start the server | `app.start()` | Automatic in the workflow environment |

Python `ctx.step` reserves its keyword arguments for `retry`. Pass the step function's arguments positionally, or bind keyword arguments with `functools.partial`.

Flows and tasks can be registered in the same workflow service. Python registers both on the same `Workflows` app.

## Rules for Flow Code

A new workflow attempt runs the orchestration function from the top. Completed steps return their saved result. Code outside steps executes again, so it must make the same durable calls in the same order with the same inputs.

Put clock reads, UUID generation, randomness, external reads, model calls, and side effects inside steps when they affect subsequent execution. Use stable ordering when iterating over inputs. Keep arguments and results JSON-serializable; do not rely on object identity, shared mutations, files, or memory surviving a restart.

### Sequential calls

Only one durable context call can be active at a time. Await TypeScript steps sequentially; follow the verified Python contract. `Promise.all` or `asyncio.gather` over durable steps is not supported by the sequential execution model. When correcting parallel durable code, explain the alternative explicitly: tasks can fan out with concurrent `ctx.run` calls on separate compute; durable flows use sequential inline `ctx.step` calls and recorded replay. Choose based on whether the caller needs parallel independent tasks or durable orchestration.

- **Flow + parallel fan-out pattern**: when a durable flow needs parallel fan-out across separate compute, orchestrate in a `flow()`, call a single registered batch `task()` via `ctx.invoke`, and let that batch task fan out with `Promise.all` / `asyncio.gather` over `ctx.run` (do not run parallel `ctx.invoke`). For a few lightweight, repeatable HTTP calls, `Promise.all` inside one `ctx.step` avoids separate task overhead.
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

No nested flows (`flow` cannot invoke `flow`; `task` cannot run a `flow` through `ctx.run`—start flows with the SDK client, CLI, or API), no `ctx.step` inside a task (`TaskContext` only has `ctx.run`), and no nested `ctx.*` calls inside a step body. External signals/webhooks and parallel durable calls (`Promise.all` / `asyncio.gather` over `ctx.step` or `ctx.invoke`) are not supported; do not infer them from task `ctx.run` APIs or invent context methods.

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

CLI **2.37.0+** runs durable flows locally in `render workflows dev` for inline `ctx.step` calls and detached tasks: it logs step starts, retries, completions, and failures, and replays a flow if its subprocess crashes.

- List registered local flows with `render workflows flows list --local` (starting in CLI **2.37.0**, `render workflows tasks list --local` no longer includes flows).
- Run a local flow interactively from `render workflows flows list --local`, or non-interactively through the local dev server's task-run route: `render workflows start <flow-name> --local --input='[...]' -o json` and `render workflows tasks runs show <run-id> --local -o json` (or `RENDER_USE_LOCAL_DEV=true` with `runTask`/`run_task`). Note that local `tasks runs show --local` reports terminal success as `"completed"`, whereas deployed `flows runs show` reports `"succeeded"`. Deployed flows use `render workflows flows runs ...` and `runFlow`/`run_flow`.
- Older CLI versions (< 2.37.0) do not support local flow execution or replay; upgrade the CLI (`brew upgrade render`) or test plain helpers locally and validate on a deployed workflow.

Local dev replay does not replace deployed backend verification. Follow [recovery verification](durability.md#recovery-verification) to distinguish local dev testing from deployed recovery and replay verification.

## API sources

- [Render SDK releases](https://github.com/render-oss/sdk/releases) (flows introduced in `v1.7.0`, Python catchable `StepError` in `v1.8.0`, Python 3.11+ requirement in `v1.9.0`, TS structured `StepError` in `v1.10.0`)
- [Render CLI releases](https://github.com/render-oss/cli/releases) (`flows` CLI in `v2.35.0`, default-version filtering & TUI in `v2.36.0`, local durable flows & `flows list --local` in `v2.37.0`, `steps attempts` in `v2.38.0`)
- Durable context source: [Python `durable_context.py`](https://github.com/render-oss/sdk/blob/main/python/render/workflows/durable_context.py) and [TypeScript `durable/context.ts`](https://github.com/render-oss/sdk/blob/main/typescript/src/workflows/durable/context.ts)
