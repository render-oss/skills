---
name: render-workflows
description: >-
  Sets up, builds, tests locally, deploys, and troubleshoots Render Workflows
  (durable flows with ctx.step, ctx.sleep, ctx.invoke, and signals, plus
  tasks) using the Python or TypeScript SDK. Use for first-time onboarding,
  defining or chaining flows and tasks, adding the SDK to a project, `render
  workflows dev`, `type: workflow` in render.yaml, triggering runs from app
  code, and replay or recovery errors. Don't use for always-on queue consumers
  such as Celery or BullMQ (use render-background-workers), simple recurring
  schedules (use render-cron-jobs), or untrusted code (use render-sandboxes).
license: MIT
compatibility: >-
  Requires Render SDK 1.x (Python SDK 1.9.0+ requires Python 3.11+) and Render
  CLI 2.12.0+ (2.16.0+ for create, 2.35.0+ for deployed flows, 2.37.0+ for
  local flows, 2.42.0+ for local ctx.sleep/ctx.invoke, 2.45.0+ for sending
  signals). Durable flows require SDK 1.7.0+ (1.14.0+ for ctx.sleep, ctx.invoke,
  and async Python flows; TS 1.15.0+ for parallel ctx.step; Py 1.16.0+ / TS
  1.17.0+ for signal waits). Blueprints support "type: workflow" (no
  service-level plan).
metadata:
  author: Render
  version: "2.5.0"
  category: workflows
---

# Render Workflows

Render Workflows lets you run durable multi-step workflows and isolated background jobs in code—without managing queues or workers. A **workflow** is the deployed Render service; inside it, you register **flows** (durable orchestrators made of checkpointed **steps**) and/or **tasks** (isolated stateless compute jobs).

When choosing between a Workflow, cron job, and background worker, read [references/service-types.md](references/service-types.md).

Use Render SDK 1.x APIs (`render` for Python or `@renderinc/sdk` for TypeScript; Python SDK **1.9.0+** requires Python 3.11+). Key version gates:

| Feature | Minimum SDK | Minimum CLI |
| --- | --- | --- |
| Tasks, local dev (`render workflows dev`) | `1.0.1` (Py) / `1.0.0` (TS) | `2.12.0` |
| `render workflows create` | `1.0.1` (Py) / `1.0.0` (TS) | `2.16.0` |
| `ctx.metadata` run IDs & idempotency keys | `1.2.0` | `2.29.0` (local `ctx.metadata` IDs) |
| Durable flows (`@app.flow` / `flow()`, `ctx.step`, `run_flow` / `runFlow`) | `1.7.0` (`1.8.0` Py catchable `StepError`; `1.10.0` TS structured `StepError`) | `2.35.0` (`render workflows flows` CLI) |
| Local durable flows & crash replay in `render workflows dev`, `flows list --local` | `1.7.0` (`1.14.0+` Py recommended) | `2.37.0` |
| Inspect inline step retry attempts (`flows runs steps attempts list/show`) | `1.7.0` | `2.38.0` |
| Durable sleep (`ctx.sleep`), task invocation (`ctx.invoke`), & `async def` Python flows (breaking) | `1.14.0` (Py & TS; Py requires `async def` flows & `await ctx.*`) | `2.42.0` (local `ctx.sleep` & `ctx.invoke`) |
| Parallel `ctx.step` / `ctx.sleep` / `ctx.invoke` in TypeScript flows (`Promise.all` / `Promise.race`) | `1.15.0` (TS; `1.14.0` for parallel `ctx.invoke`; Python stays sequential) | `2.42.0` (local concurrent completion order) |
| Signal waits (`ctx.wait_for_signal` / `ctx.waitForSignal`) & sending signals | `1.16.0` (Py) / `1.17.0` (TS) | `2.45.0` (`render workflows signals send`) |

Treat the installed SDK and CLI versions (or the versions the user states, even if the shell has others) as authoritative in an existing project, and verify exports and signatures against the installed package before generating code. For new projects, install the latest 1.x SDK and current CLI.

## First-Time Onboarding Fast Path

When the user gives an open-ended getting-started prompt (such as *"Read github.com/render-oss/skills to set up and run a workflow"* or *"build and deploy my first workflow"*), follow [references/onboarding-quickstart.md](references/onboarding-quickstart.md) step by step:

1. **Preflight silently**: inspect language, runtime versions, Git remote, `render.yaml`, `render --version`, `render whoami`, and `render workspace current` before asking questions.
2. **Start with a zero-key Durable Flow** in the user's language, using the guide's language priority order (TypeScript breaks a tie in an empty workspace, without asking). Offer at most one brief choice, defaulting to the `researchAgent` starter (`ctx.step` → `ctx.sleep` → `ctx.invoke` → final step).
3. **Verify locally end to end** with `render workflows dev`: confirm registration, run it from the CLI and an SDK client (`RENDER_USE_LOCAL_DEV=true`), then stop the dev server.
4. **Deploy and run once live** after one concise confirmation (workspace, name, region, Git remote); resolve missing Render or GitHub login as the guide describes.
5. **Hand off**: Dashboard link (`https://dashboard.render.com/wf/<workflow-id>`), local and remote run commands, an SDK trigger snippet, and 2–3 next workflows grounded in the user's app.

## Mental Model: Workflow, Flow, Step, and Task

| Concept | What it is | Lives where |
| --- | --- | --- |
| **Workflow** | The deployed Render service (one repo can back multiple workflow services via `rootDir` or start commands, each with its own registered flows and tasks) | `render.yaml` / Render Dashboard |
| **Flow** (`@app.flow` / `flow()`) | Durable orchestrator: coordinates checkpointed steps, supports timed waits (`ctx.sleep`), task handoff (`ctx.invoke`), and signal waits (`ctx.wait_for_signal` / `ctx.waitForSignal`), and replays from recorded step results after infrastructure interruptions (at-least-once semantics; external writes still need idempotency) | Registered in your workflow service |
| **Step** (`ctx.step`) | One checkpointed unit of work inside a flow; runs a plain function inline in the flow's process (`ctx.step` defaults to 0 retries and flows have no retry policy; an OOM inside an inline step terminates the flow) | Called inside a flow |
| **Task** (`@app.task` / `task()`) | Isolated compute job with its own container, compute `plan`, and retry policy (up to 3 retries by default); stateless (no replay) | Registered in your workflow service; triggered directly, fanned out with `ctx.run`, or called from a flow via `ctx.invoke` |

### Choosing Between Flows and Tasks

Choose the primitive from the shape of the work before writing code—do not quiz the user with an abstract *"do you want a task or a flow?"* question.

- **Default to a Flow (`flow()` / `@app.flow`) with `ctx.step`** for multi-step processes—such as AI agents, onboarding pipelines, ETL, or timed waits (`ctx.sleep`)—where you want checkpointed progress, explicit per-step retries (`ctx.step` defaults to 0 retries; flows have no retry policy), or catchable `StepError` fallbacks. Flows can also wait for an external signal, such as a human approval. Built-in webhook triggers are not yet live.
- **Use a Task (`task()` / `@app.task`, retrying up to 3 times by default)** when:
  - the job is a **single standalone unit of work** (send an email, handle a webhook, render a PDF) that does not need mid-run checkpointing,
  - you need **parallel fan-out across separate compute** (`Promise.all` / `asyncio.gather` over `ctx.run` in a Task, or parallel `ctx.invoke` in TypeScript SDK 1.14.0+; inline `ctx.step` runs in the flow's single process, and Python flows run one `ctx` call at a time), or
  - a stage needs **isolated or heavier compute** (its own `plan`, memory, or timeout—an OOM inside an inline `ctx.step` terminates the flow, whereas isolating memory-heavy or unpredictable work in a `task()` via `ctx.invoke` contains OOMs as a catchable `StepError`).
- **Combine them** when a durable flow needs isolated compute or parallel fan-out: orchestrate in a `flow()` and `ctx.invoke` a registered `task()` for heavy work, or invoke one batch `task()` that fans out with `Promise.all` / `asyncio.gather` over `ctx.run`. Python SDK **1.14.0+** flows are `async def` and await each `ctx` call one at a time (no `asyncio.gather` over `ctx.*`). TypeScript supports parallel `ctx.invoke` on SDK **1.14.0+** and `Promise.all` / `Promise.race` over `ctx.step`, `ctx.sleep`, and `ctx.invoke` on **1.15.0+**. To fix unsupported parallel `ctx.*` calls, use **sequential `ctx.step` calls** or a batch `task()` via `ctx.invoke`.
- **Durable agents & large payloads**: keep the agent/orchestration loop in `flow()`, wrap model/tool calls in `ctx.step` (or `ctx.invoke` for heavy/isolated tools), and externalize large or growing payloads (transcripts, blobs) to a database or object storage—passing references/IDs between steps to avoid step payload spills (>250 KB) and terminal `WorkflowLimitError` limits.
- **Untrusted or agent-generated code**: Workflows run trusted code with your service's env vars and private network; when a flow or task needs to execute untrusted or LLM-generated code, run it in a disposable microVM via **`render-sandboxes`** instead.
- **Composition boundaries**: no nested flows (`flow` cannot invoke `flow`; `task` cannot run a `flow`), no `ctx.step` inside a task (`TaskContext` only has `ctx.run`), and no nested `ctx.*` calls inside a step body.

**Explaining the choice:** lead with what the user is building, not SDK taxonomy, and give the reason in one plain sentence (for example, *"I made this a Flow so each step checkpoints and retries independently"*).

## Check Current Sources

Before generating or changing SDK code, identify the installed versions. If the project or installed package is unavailable, explicitly label the proposed code as version-unverified:

```bash
render --version
python -m pip show render
npm ls @renderinc/sdk
```

If the Render CLI is not installed, install it with `brew install render` on macOS or Linux, or follow the [Render CLI install guide](https://render.com/docs/cli#1-install-or-upgrade) for other platforms.

Before generating task or client code, fetch the matching SDK example and check the current docs listed in [references/sources.md](references/sources.md). Do not silently upgrade an existing project's SDK major version; if an upgrade is requested, read the SDK changelog and migrate all task definitions and callers together.

## Tasks

### SDK Rules

Preserve these rules in generated code:

- Python installs and imports the `render` package, not `render_sdk`.
- Every task function accepts a `TaskContext` as its first positional parameter. Render supplies it; callers do not include it in task input.
- Chain a task run with `await ctx.run(task_definition, ...args)`. A task definition is not directly callable.
- All tasks in a `ctx.run` chain belong to the same workflow service. Trigger another workflow through the SDK client or Render API.
- Python calls `app.start()` from its workflow entrypoint. TypeScript task registration auto-starts in the workflow environment.
- A task reads run IDs from `ctx.metadata` (`task_run_id`, `root_task_run_id`, `parent_task_run_id` in Python; `taskRunId`, `rootTaskRunId`, `parentTaskRunId` in TypeScript), without a network request. Requires SDK 1.2.0+.
- Task arguments and return values must be JSON-serializable. For images/files, pass an object-storage key or URL between tasks, not bytes, buffers, open files, or exceptions.

Read [references/quick-reference.md](references/quick-reference.md) when writing task code or upgrading legacy task calls to the context API. Read [references/task-patterns.md](references/task-patterns.md) for chaining, fan-out, retries, scheduled triggers, or cross-workflow calls.

### Set Up and Validate Tasks Locally

Inspect the existing dependency manifest and source files before asking the user to paste them. For first-time setup, use [references/onboarding-quickstart.md](references/onboarding-quickstart.md). In an existing codebase, add the SDK and definitions directly, keeping the project's dependency and build conventions; see [references/manual-scaffolding.md](references/manual-scaffolding.md), including its [local SDK walkthrough](references/manual-scaffolding.md#try-it-locally-with-the-sdk) (`ping` → `"pong"`, no API key needed).

After adding or changing tasks, validate with the local development server, started with the workflow's actual start command, and verify both registration and execution:

```bash
render workflows dev -- <workflow-start-command>
# In another terminal:
render workflows tasks list --local
render workflows start <task-name> --local --input='[]' -o json
render workflows tasks runs show <task-run-id> --local -o json
```

Use a JSON array for positional input (Python also accepts a JSON object for named input). `workflows start` returns the run ID before the run finishes, so poll `tasks runs show` for a bounded period and check the result or error. Set local mode in the calling application's process, not only the task server's. See [references/local-development.md](references/local-development.md) for env files, ports, cancellation, and client configuration.

When safe, run this verification yourself and stop the dev server afterward. Do not claim a task registers based only on source inspection. If a task is [missing locally](references/troubleshooting.md#local-task-list-is-empty-or-missing-tasks), missing remotely, or returns "Task not found", read [references/troubleshooting.md](references/troubleshooting.md) and check the deployed version, registration logs, entrypoint imports, task slug, and caller credentials.

### Trigger Deployed Tasks

Task slugs use `{workflow-slug}/{task-name}`. Trigger runs from application code with the SDK client (`run_task` / `start_task` in Python, `runTask` / `startTask` in TypeScript); see [references/quick-reference.md](references/quick-reference.md#trigger-runs-with-the-client) for sync, async, and TypeScript examples. Clients read `RENDER_API_KEY` unless a token is passed explicitly; keep it in an environment variable or secret manager.

When a caller may retry a start call, pass an idempotency key: the same key within 24 hours returns the original run. It deduplicates the start, not the task's own side effects.

Workflows have no native scheduled triggers. Use a Render cron job that calls the SDK client or API.

## Flows

Read [references/flows.md](references/flows.md) before defining a flow or adopting flows from task orchestration. It covers examples, execution rules, durable sleep (`ctx.sleep`), flow-to-task invocation (`ctx.invoke`), signals, retries, idempotency, clients, and CLI inspection.

For replay errors or recovery testing, read [references/durability.md](references/durability.md). Report helper tests, SDK replay fixtures, and deployed recovery as separate checks.

## Deploy the Workflow

Creating or releasing a workflow changes the user's Render account. For targeted local-development or code-editing requests, only deploy when deployment is part of the request. For open-ended onboarding requests (such as *"set up and run a workflow"*), complete local validation first and then proactively ask one concise confirmation to deploy to Render and trigger a first live run (see [references/onboarding-quickstart.md](references/onboarding-quickstart.md)). Always validate the selected primitive before deploying.

Before deploying, read [references/deployments.md](references/deployments.md) (including Workflow task registration) and [references/render-access.md](references/render-access.md) (authentication, secrets, workspace selection, and the hosted MCP server's Workflow tools). Confirm the branch and region, and make sure the exact code is committed and pushed to GitHub, GitLab, or Bitbucket: no path deploys uncommitted changes.

Creation paths:

| Path | Use when | Runtimes |
|------|----------|----------|
| Blueprint (`render.yaml`) | The repo uses IaC, or the workflow ships beside other Render services | `python`, `node` |
| Render MCP (`create_workflow`) | Standalone workflow when the hosted MCP server is available | `python`, `node` |
| `render workflows create` or Dashboard | Standalone workflow with no Blueprint (or when MCP is unavailable / another runtime is needed) | `python`, `node`, `go`, `ruby`, `elixir`, plus Docker in the Dashboard only |

Read [references/deploying-workflows.md](references/deploying-workflows.md) for the Blueprint example and required fields, CLI flags, Dockerfile limits, explicit releases, and post-release verification. Key rules:

- Do **not** set `plan` on a `type: workflow` service. Task compute is set in code (`plan` on the task).
- A Blueprint workflow needs `buildCommand` and `repo` even though the schema's `required` array omits them. Preview environments skip workflow services.
- Do not report success from command acceptance alone. Wait for the release, verify registration, and run a safe invocation to its expected result.

If deployment fails, read [references/troubleshooting.md](references/troubleshooting.md). Use the `render-debug` skill for broader deployment diagnosis.

## Limits, Compute Plans, and Pricing

Do not hard-code compute-plan IDs, resource specs, quotas, retention periods, or prices. Before setting a task's `plan`, estimating cost, or advising on capacity, consult [references/compute-plans.md](references/compute-plans.md) and [Limits and Pricing for Render Workflows](https://render.com/docs/workflows-limits).

## References

- [references/onboarding-quickstart.md](references/onboarding-quickstart.md): first-prompt onboarding from local test to deploy and next workflows
- [references/render-access.md](references/render-access.md): shared authentication, secrets, workspace selection, and CLI usage
- [references/blueprints.md](references/blueprints.md): shared Blueprint specification, validation, and sync guidance
- [references/flows.md](references/flows.md): flow APIs, examples, execution rules, clients, and CLI inspection
- [references/durability.md](references/durability.md): replay diagnosis and recovery verification
- [references/quick-reference.md](references/quick-reference.md): task APIs, clients, and legacy context upgrades
- [references/compute-plans.md](references/compute-plans.md): current compute-plan guidance for task `plan` values
- [references/deployments.md](references/deployments.md): deploy lifecycle and Workflow task registration
- [references/service-types.md](references/service-types.md): choosing between Workflows and other service types
- [references/task-patterns.md](references/task-patterns.md): chaining, fan-out, retries, cron triggers, and cross-workflow calls
- [references/local-development.md](references/local-development.md): local server, CLI runs, environment configuration, and limitations
- [references/troubleshooting.md](references/troubleshooting.md): common setup, registration, execution, and client failures
- [references/manual-scaffolding.md](references/manual-scaffolding.md): direct SDK project setup without `workflows init`
- [references/deploying-workflows.md](references/deploying-workflows.md): Blueprint and CLI creation, releases, and post-release verification
- [references/sources.md](references/sources.md): current docs, SDK examples to fetch, and upgrade rules

## Related Skills

- `render-sandboxes`: run untrusted or agent-generated code in disposable microVMs from a flow or task
- `render-blueprints`: `type: workflow` in `render.yaml`, previews, wiring
- `render-deploy`: Blueprint apply flow for multi-service apps that include a workflow
- `render-debug`: diagnose deployment and runtime failures
- `render-monitor`: inspect service health and performance

<!-- shared:documentation-retrieval -->
## Current documentation retrieval

Whenever this skill directs you to consult current Render documentation:

1. Retrieve the linked Markdown document directly with an available URL-fetching tool or HTTP client, such as `curl`. Do not substitute web-search summaries for the document.
2. Confirm that retrieval succeeded and returned the expected document, then read its contents. Saving a file or printing its path is not sufficient.
3. If the request fails or your tool cannot read the Markdown response, open and read the linked HTML version instead.
4. If neither version can be retrieved, disclose that the current reference is unavailable and follow any topic-specific fallback in the skill. Use bundled guidance only for stable constraints, and do not guess at changeable platform details.

When a task requires multiple references, apply this workflow to each one and distinguish the documents you verified from those that remain unavailable.
<!-- /shared:documentation-retrieval -->
