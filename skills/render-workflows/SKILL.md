---
name: render-workflows
description: >-
  Onboard first-time users, build, validate locally, deploy, and troubleshoot
  Render Workflows with the current Python or TypeScript SDK. Use for guided
  first-prompt setup (local testing, deploying an example agent workflow, and
  expanding to additional workflow use cases), defining or chaining tasks,
  integrating the SDK into an existing project, running tasks with the local
  development server, authoring "type: workflow" in render.yaml, triggering
  runs from application code, and releasing workflows, adopting durable steps,
  sleep, task invocation, signals, and recovery/replay.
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

Use Render SDK 1.x APIs (`render` for Python or `@renderinc/sdk` for TypeScript; Python SDK **1.9.0+** requires Python 3.11+). Prefer the latest compatible SDK and CLI releases. Key version gates:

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

Render Workflows and its SDKs evolve quickly. Treat the installed SDK and CLI versions (or the versions the user states, even if the shell has others) as authoritative for an existing project, and verify actual exports and signatures against the installed package before generating code. For new projects, install the latest 1.x SDK and current CLI.

## First-Time Onboarding Fast Path

When the user gives an open-ended getting-started prompt — such as *"Read https://github.com/render-oss/skills/blob/main/skills/render-workflows/SKILL.md to set up and deploy a workflow."*, *"Read github.com/render-oss/skills/tree/main/skills/render-workflows to set up and run a workflow"*, *"Read github.com/render-oss/skills to set up and run a workflow"*, or *"build and deploy my first workflow"* — follow [references/onboarding-quickstart.md](references/onboarding-quickstart.md):

1. **Preflight silently first**: inspect workspace language, Python/Node runtime versions (Python 3.11+ for SDK 1.9.0+), Git remote, existing `render.yaml`, `render --version`, `render whoami --output json`, and `render workspace current --output json` before asking questions.
2. **Match the user's language and start with a zero-key Durable Flow**: pick the language using the 4-step priority order in the onboarding guide (explicit choice → detected repo/parent-repo language → sole installed local runtime → TypeScript tie-breaker in an empty workspace when both runtimes are installed, without asking a language-selection question). Offer at most one brief choice—recommended `researchAgent` default (`ctx.step` → `ctx.sleep` → `ctx.invoke` → final step, with retries and fallback), another starter demo, or a custom workflow—and proceed straight to the recommended default if the user asks to build right away. Follow [references/onboarding-quickstart.md](references/onboarding-quickstart.md) for starter code and local verification.
3. **Verify locally end-to-end**: run `render workflows dev`, confirm registration (`flows list --local` for flows on CLI 2.37.0+, `tasks list --local` for tasks), execute a real run via CLI and a companion SDK client script (`RENDER_USE_LOCAL_DEV=true`), verify sleep/wake and the invoked child result for starters/workflows that use them, stop the dev server, and show how to re-test locally.
4. **Deploy to Render and run once live**: ask one concise confirmation (workspace, name, region, Git remote), help resolve missing Render or GitHub login interactively once ready to deploy (see [references/onboarding-quickstart.md](references/onboarding-quickstart.md#step-4-deploy-to-render-and-trigger-one-live-run)), create the workflow (Blueprint if the repo uses `render.yaml`, else `render workflows create`), wait for `ready`, verify registration, and trigger one live run to completion.
5. **Close the loop and expand**: return the Dashboard link (`https://dashboard.render.com/wf/<workflow-id>`), local/remote run commands, SDK trigger snippet (`runFlow`/`run_flow` or `runTask`/`run_task`), and 2–3 workflow candidates grounded in the user's app. Recommend the best first experiment and offer to build it; see the onboarding guide.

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
- **Combine them** when a durable flow needs isolated compute or parallel fan-out: orchestrate in a `flow()` with `ctx.step`, invoke a registered `task()` via `ctx.invoke` for isolated/heavy work—or invoke a single batch `task()` that fans out with `Promise.all` / `asyncio.gather` over `ctx.run`. In Python SDK **1.14.0+**, flows must be `async def` and await each `ctx` call one at a time (do not use `asyncio.gather` over `ctx.*`). In TypeScript, SDK **1.14.0+** supports parallel `ctx.invoke`, and SDK **1.15.0+** supports `Promise.all` / `Promise.race` over `ctx.step`, `ctx.sleep`, and `ctx.invoke` (when fixing unsupported parallel `ctx.*` calls in Python—or on TypeScript SDK < 1.15.0 for `ctx.step` / < 1.14.0 for `ctx.invoke`—replace them with **sequential `ctx.step` calls** or delegate fan-out to a batch `task()` via `ctx.invoke`).
- **Durable agents & large payloads**: keep the agent/orchestration loop in `flow()`, wrap model/tool calls in `ctx.step` (or `ctx.invoke` for heavy/isolated tools), and externalize large or growing payloads (transcripts, blobs) to a database or object storage—passing references/IDs between steps to avoid step payload spills (>250 KB) and terminal `WorkflowLimitError` limits.
- **Untrusted or agent-generated code**: Workflows run trusted code with your service's env vars and private network; when a flow or task needs to execute untrusted or LLM-generated code, run it in a disposable microVM via **`render-sandboxes`** instead.
- **Composition boundaries**: no nested flows (`flow` cannot invoke `flow`; `task` cannot run a `flow`), no `ctx.step` inside a task (`TaskContext` only has `ctx.run`), and no nested `ctx.*` calls inside a step body.

**Explaining the choice to users:** Lead with what they are building, not SDK taxonomy. State why you chose a flow, a task, or both in one plain sentence (for example, *"I made this a Flow so each step checkpoints and retries independently"* or *"I made this a Task so each item fans out in parallel on its own compute"*).

Follow **Tasks** below for task setup, local validation, and clients. For flow code, adoption from tasks, durable sleep, task invocation, or recovery testing, follow **Flows** below. Deployment and workspace configuration are shared.

## Check Current Sources

Before generating or changing SDK code, identify the installed versions. If the project or installed package is unavailable, explicitly label the proposed code as version-unverified:

```bash
render --version
python -m pip show render
npm ls @renderinc/sdk
```

If the Render CLI is not installed:

- macOS: `brew install render`
- Linux/macOS: `curl -fsSL https://raw.githubusercontent.com/render-oss/cli/main/bin/install.sh | sh` (installs to `~/.local/bin/render`; add `export PATH="$HOME/.local/bin:$PATH"` if `render` is not on `PATH`)
- Windows: download the executable from the [CLI releases page](https://github.com/render-oss/cli/releases/)

Use the source that matches the question:

- [Python SDK reference](https://render.com/docs/workflows-sdk-python) for Python signatures and minimum versions
- [TypeScript SDK reference](https://render.com/docs/workflows-sdk-typescript) for TypeScript signatures and minimum versions
- [Render CLI reference](https://render.com/docs/cli-reference#workflows) for current commands and flags
- [Defining Workflow Tasks](https://render.com/docs/workflows-defining) for task behavior and run chaining
- [Limits and Pricing for Render Workflows](https://render.com/docs/workflows-limits) for compute plans, quotas, retention, and pricing
- [Python examples](https://github.com/render-examples/render-workflows-examples-python) and [TypeScript examples](https://github.com/render-examples/render-workflows-examples-ts) for current scaffolding patterns
- [Render SDK repository](https://github.com/render-oss/sdk) for the implementation and changelogs

Before generating task or client code, fetch the relevant SDK example to verify current API patterns:

| What | Python | TypeScript |
|------|--------|------------|
| Task definitions (subtasks, retry, fan-out) | [example/task/main.py](https://raw.githubusercontent.com/render-oss/sdk/main/python/example/task/main.py) | [examples/task/](https://github.com/render-oss/sdk/tree/main/typescript/examples/task) |
| Client (run, start, cancel, stream, list runs) | [example/client/main.py](https://raw.githubusercontent.com/render-oss/sdk/main/python/example/client/main.py) | [examples/client/](https://github.com/render-oss/sdk/tree/main/typescript/examples/client) |
| Async client | [example/client/async_main.py](https://raw.githubusercontent.com/render-oss/sdk/main/python/example/client/async_main.py) | — |

Do not silently upgrade an existing project's SDK major version. If an upgrade is part of the request, read the relevant SDK changelog and migrate all task definitions and callers together.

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

### Set Up a Task Project

Inspect the existing dependency manifest and source files before asking the user to paste them. If the files are unavailable, provide a concrete integration outline and clearly identify what remains unverified.

For first-time setup, use [references/onboarding-quickstart.md](references/onboarding-quickstart.md). In an existing codebase, add the SDK and definitions directly—preserving the project's dependency and build conventions—and validate with `render workflows dev`; see [references/manual-scaffolding.md](references/manual-scaffolding.md) (including flags if the user explicitly asks for `render workflows init`).

### Validate Tasks Locally

For a first integration, follow the runnable Python or TypeScript [local SDK walkthrough](references/manual-scaffolding.md#try-it-locally-with-the-sdk): define `ping`, start the local task server, invoke it from a separate client script, and verify the returned `"pong"`. No `init`, deployment, or Render API key is needed for this local example. Set local mode in the calling application process, not only in the task server's environment.

After adding or changing SDK task definitions, use the local development server as the primary validation loop. Start it with the workflow's actual start command:

```bash
render workflows dev -- <workflow-start-command>
```

Verify both registration and execution. In another terminal, list and run tasks against the local server:

```bash
render workflows tasks list --local
render workflows start <task-name> --local --input='[]' -o json
render workflows tasks runs show <task-run-id> --local -o json
```

If a task doesn't appear in the local task list, see [Troubleshooting > Local task list is empty or missing tasks](references/troubleshooting.md#local-task-list-is-empty-or-missing-tasks).

Use a JSON array for positional input. Python tasks can also receive a JSON object for named input. Read [references/local-development.md](references/local-development.md) for environment files, custom ports, run inspection, cancellation, and application-client configuration.

In non-interactive mode, `workflows start` returns the new task run ID before the run necessarily finishes. Use that ID with `tasks runs show`, polling for a bounded period until the run completes, fails, or is canceled. Verify the result or error, not only that the run was created.

When safe and practical, run this verification yourself and stop the dev server afterward. Do not claim a task registers successfully based only on source inspection.

### Troubleshoot Missing Tasks

For tasks that work locally but are missing remotely, or client “Task not found” errors, read [references/troubleshooting.md](references/troubleshooting.md). Check the deployed version and registration logs, synchronous entrypoint imports, exact task slug, and credentials on the calling service before concluding the cause.

### Trigger Deployed Tasks

Task slugs use `{workflow-slug}/{task-name}`.

Python, synchronous:

```python
from render import Render

render = Render()
result = render.workflows.run_task("my-workflow/hello", ["world"])
print(result.results)
```

Python, asynchronous:

```python
from render import RenderAsync

render = RenderAsync()
started = await render.workflows.start_task("my-workflow/hello", ["world"])
finished = await started
print(finished.results)
```

TypeScript:

```typescript
import { Render } from "@renderinc/sdk";

const render = new Render();
const started = await render.workflows.startTask("my-workflow/hello", ["world"]);
const finished = await started.get();
console.log(finished.results);
```

These clients use `RENDER_API_KEY` unless a token is passed explicitly. Prefer environment variables or a secret manager over hard-coded credentials.

When the caller may retry a start call, for example after a timeout, pass an idempotency key. Repeating a call with the same key within 24 hours returns the run that the first call started instead of starting another one. Keys are scoped to the workflow, so they hold across deploys.

```python
render.workflows.start_task("my-workflow/charge", [order_id], idempotency_key=f"charge-{order_id}")
```

```typescript
await render.workflows.startTask("my-workflow/charge", [orderId], { idempotencyKey: `charge-${orderId}` });
```

An idempotency key deduplicates starting a run. It does not make the task's own side effects safe to retry.

Workflows do not currently provide native scheduled triggers. Use a Render cron job that invokes the SDK client or API when scheduling is required.

## Flows

Read [references/flows.md](references/flows.md) before defining a flow or adopting flows from task orchestration. It covers examples, execution rules, durable sleep (`ctx.sleep`), flow-to-task invocation (`ctx.invoke`), signals, retries, idempotency, clients, and CLI inspection.

For replay errors or recovery testing, read [references/durability.md](references/durability.md). Report helper tests, SDK replay fixtures, and deployed recovery as separate checks.

## Deploy the Workflow

Creating or releasing a workflow changes the user's Render account. For targeted local-development or code-editing requests, only deploy when deployment is part of the request. For open-ended onboarding requests (such as *"set up and run a workflow"*), complete local validation first and then proactively ask one concise confirmation to deploy to Render and trigger a first live run (see [references/onboarding-quickstart.md](references/onboarding-quickstart.md)). Always validate the selected primitive before deploying.

Before deploying or interpreting deploy status, read [references/deployments.md](references/deployments.md), including its Workflow-specific task-registration behavior.

Before accessing deployed resources, follow [references/render-access.md](references/render-access.md) for authentication, secrets, and workspace selection.

Confirm the intended branch and region, and ensure the exact code to deploy is committed and pushed to GitHub, GitLab, or Bitbucket. None of these paths deploy uncommitted local changes.

Creation paths (Render's hosted MCP server supports Workflows—including `create_workflow` for `node`/`python`, versions, and flow runs/inspection—when available; see [references/render-access.md](references/render-access.md)):

| Path | Use when | Runtimes |
|------|----------|----------|
| Blueprint (`render.yaml`) | The repo uses IaC, or the workflow ships beside other Render services | `python`, `node` |
| Render MCP (`create_workflow`) | Standalone workflow when the hosted MCP server is available | `python`, `node` |
| `render workflows create` or Dashboard | Standalone workflow with no Blueprint (or when MCP is unavailable / another runtime is needed) | `python`, `node`, `go`, `ruby`, `elixir`, plus Docker in the Dashboard only |

### Deploy with a Blueprint (preferred)

Read [references/blueprints.md](references/blueprints.md) for the current specification, remote-source requirements, validation, and sync behavior. Apply the Workflow-specific constraints below.

Do **not** set `plan` on a workflow service. Task compute is configured in code (`plan` on the task), not on the service.

```yaml
services:
  - type: workflow
    name: my-workflow
    runtime: python
    region: oregon
    repo: https://github.com/render-examples/render-workflows-examples-python
    branch: main
    rootDir: hello-world
    buildCommand: pip install -r requirements.txt
    startCommand: python main.py
    envVars:
      - key: RENDER_API_KEY
        sync: false
```

TypeScript variant: `runtime: node`, `buildCommand: npm install`, and a `startCommand` that runs the project's workflow entrypoint. The TypeScript starter uses `npm start` (`tsx src/main.ts`); the manual setup in [references/manual-scaffolding.md](references/manual-scaffolding.md) uses `npm run workflows:start`. Match both commands to the scripts in `package.json`. Use `npm run build` and `node dist/main.js` only if the project defines a `build` script that emits `dist/main.js`.

Required: `type`, `name`, `runtime`, `region`, `startCommand`, plus `buildCommand` and `repo`. Optional: `branch`, `rootDir`, `buildFilter`, `autoDeployTrigger`, `envVars` (applied to every task run).

The schema's `required` array lists only the first five. Do not treat it as the complete set: the validator also rejects a workflow missing `buildCommand` or `repo`.

- `buildCommand is required for non-docker workflows`. Only Docker-based workflows omit a build command, and those cannot appear in a Blueprint, so a Blueprint workflow always needs one.
- `repo is required for git-based services`. This fires even when validating from inside that repository with an `origin` remote, which is not how `web` and other Git-based types behave.

Caveats:

- Preview environments skip workflow services. Other Blueprint resources still replicate.
- Render rejects a Blueprint that would create a workflow with the same name as an existing Blueprint-managed workflow in the workspace.
- The [Workflows intro FAQ](https://render.com/docs/workflows) may still say Blueprints cannot manage workflows. That is stale. Follow the [changelog](https://render.com/changelog/added-blueprint-support-for-render-workflows) and `https://render.com/schema/render.yaml.json`.

A passing validate is not proof a runtime is supported. `render blueprints validate` currently accepts `runtime: docker` on a workflow even though the schema rejects it.

Pair with **render-blueprints** for wiring and **render-deploy** for the apply/deeplink flow.

### Create with the CLI or Dashboard

Use this for a standalone workflow with no Blueprint. Interactive mode prompts for configuration:

```bash
render workflows create
```

Non-interactive, using the build and run commands from the starter template or the project's existing configuration:

```bash
render workflows create \
  --name my-workflow \
  --repo . \
  --branch <branch> \
  --region <region> \
  --runtime python \
  --build-command "pip install -r requirements.txt" \
  --run-command "python main.py"
```

`--repo .` resolves the repository's remote. For a workflow in a subdirectory, add `--root-directory`. Environment variables can be supplied with repeatable `--env-file` and `--env-var` flags. Never expose secrets in commands or output.

A workflow can build from a Dockerfile, but only through the Dashboard (**New > Workflow**): [the CLI and API cannot create one](https://render.com/docs/workflows-tutorial#docker-specific-limitations), and neither can a Blueprint. Docker-based workflows take no build command and cannot run against the local task server. No creation path can pull a prebuilt registry image.

For later explicit releases, use:

```bash
render workflows versions release <workflow-id> \
  --commit <pushed-commit-sha> \
  --wait
```

Do not report deployment success from command acceptance alone. Wait for the release, verify registration, and run a safe invocation through to its expected result. For tasks:

```bash
render workflows versions list <workflow-id> -o text
render workflows tasks list <ready-workflow-version-id> -o text
render workflows start <workflow-slug>/<task-name> --input='[]' -o json
render workflows tasks runs show <task-run-id> -o json
```

Poll `tasks runs show` for a bounded period if the run is still queued or running. Stop and report the release or task error instead of retrying an external mutation indefinitely.

If deployment fails, read [references/troubleshooting.md](references/troubleshooting.md). Use the `render-debug` skill for broader Render deployment diagnosis when it is available.

## Limits, Compute Plans, and Pricing

Do not hard-code compute-plan IDs, resource specifications, quotas, retention periods, or prices in this skill or its references.

Before setting a task's `plan`, estimating cost, or advising on capacity, consult [references/compute-plans.md](references/compute-plans.md) and [Limits and Pricing for Render Workflows](https://render.com/docs/workflows-limits). Keep only API-shape constraints needed to write correct code in the skill.

## References

- [references/onboarding-quickstart.md](references/onboarding-quickstart.md): guided first-prompt onboarding from zero-key local test to Render deploy and next-workflow expansion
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
