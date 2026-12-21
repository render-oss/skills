# First-Time Onboarding Quickstart

Use this guide when a user gives an open-ended onboarding prompt — such as `"Read https://github.com/render-oss/skills/blob/main/skills/render-workflows/SKILL.md to set up and deploy a workflow."`, `"Read github.com/render-oss/skills/tree/main/skills/render-workflows to set up and run a workflow"`, `"Read github.com/render-oss/skills to set up and run a workflow"`, or *"deploy an example workflow to Render"*.

Goal: a fast, zero-key first win from local test to live Render deploy.

1. Inspect the environment silently before asking questions.
2. Match the user's language and scaffold a zero-key workflow (offering one brief choice between starter demos—defaulting to a Durable Flow with inline steps, durable sleep, and task invocation—or a custom workflow).
3. Verify it end-to-end locally (CLI + SDK client).
4. Confirm login/workspace and deploy to Render, then trigger one live run.
5. Hand back a Dashboard link, trigger commands, and concrete next workflows.

## Step 1: Silent Environment Preflight

Run read-only checks before asking the user anything (do **not** launch interactive login flows during preflight; defer auth until Step 4 once the user is ready to deploy). Keep stderr visible on auth checks so sandbox DNS or network errors are not mistaken for missing credentials:

```bash
ls -la
git status -sb 2>/dev/null || true
git remote 2>/dev/null || true
node --version 2>/dev/null || true
python3 --version 2>/dev/null || true
render --version 2>/dev/null || true
render whoami --output json || true
render workspace current --output json || true
gh auth status || true
```

Use the results to skip redundant questions and catch version mismatches early:

- **Language & runtime** — select the language in this order:
  1. **Explicit user preference** (always wins).
  2. **Detected repo or parent-repo language** (check the current directory and enclosing repo root if inside a subfolder): Python (`pyproject.toml`, `requirements.txt`, `uv.lock`, `poetry.lock`, `Pipfile`, `setup.py`, `.venv/`, `*.py`) when Python 3.11+ is available (Python SDK `1.9.0+` requires 3.11+); TypeScript (`package.json`, `tsconfig.json`, `pnpm-lock.yaml`, `yarn.lock`, `*.ts`/`*.js`) when Node 18+ is available. If the repo uses another language without a Workflows SDK (e.g., Go, Ruby, Rust), place the workflow in a `workflows/` subfolder using whichever supported runtime (TypeScript or Python) is installed.
  3. **Sole installed local runtime in an empty workspace**: if only Python 3.11+ (no Node 18+) is installed, use Python; if only Node 18+ (no Python 3.11+) is installed, use TypeScript.
  4. **Empty-workspace tie-breaker when both runtimes are installed**: default to **TypeScript** without asking a language-selection question (noting that Python is equally supported if they prefer it).
- **Versions**: install the latest `1.x` SDK for new projects; check feature minimums in [SKILL.md](../SKILL.md) (SDK `1.14.0+` for `ctx.sleep`, `ctx.invoke`, and async Python flows; TS `1.15.0+` for parallel `ctx.step`; CLI `2.16.0+` for `create`, `2.35.0+` for deployed `flows` commands, `2.37.0+` for local flows in `render workflows dev`, `2.42.0+` for local `ctx.sleep`/`ctx.invoke`). If `render` is missing, install it using [SKILL.md](../SKILL.md#check-current-sources) (`brew install render`, or the [Render CLI install guide](https://render.com/docs/cli#1-install-or-upgrade) on other platforms).
- **Project layout**:
  - **Empty directory (standalone)**: put files at the repo root (`src/main.ts`, `package.json`, `tsconfig.json`, `.gitignore` — or `main.py`, `requirements.txt`, `.gitignore`) and omit `--root-directory` when deploying.
  - **Existing repo**: place the workflow under `workflows/` (pass `--root-directory workflows` when deploying) or add a dedicated `workflows:start` script without altering unrelated app startup. Note any slow handler/job as a migration option. See [manual-scaffolding.md](manual-scaffolding.md) for minimal existing-repo integration patterns.

## Step 2: Pick a Zero-Key Starter (or Customize Your Own)

If the user did not specify what to build, ask **at most one brief question** framed around the **use case** (not SDK taxonomy)—giving them a quick choice between starter demos and customizing their own workflow, with a clear default so they can reply `"go"`:

1. **AI Research Agent (recommended default)** — durable `flow()` with a checkpointed search step (`ctx.step`), a bounded durable sleep (`ctx.sleep`), isolated analysis via a registered `task()` (`ctx.invoke`), and a final synthesis step. Demonstrates step retries and catchable `StepError` fallback. Works with **zero API keys** and upgrades cleanly once an LLM key is added.
2. **Parallel Batch Fan-Out** — registered `task()` / `@app.task` functions running concurrently with `Promise.all` / `asyncio.gather` over `ctx.run` on separate compute with retries.
3. **User Onboarding Pipeline** — durable `flow()` (`onboardUser`: `createAccount` -> `sendWelcome` -> `seedSampleData`) with checkpointed `ctx.step` calls.
4. **Resilient ETL Pipeline** — durable `flow()` (`syncOrders`: `extractOrders` -> `transformBatch` -> `loadWarehouse`) with per-step retry/backoff.
5. **Custom — describe your own workflow** — tell me the job or multi-step process you want to automate and I will scaffold it with the right primitive (Flow + `ctx.step` or Task).
6. *(Inside an existing repo)* **Move `<detected job>` into a Render Workflow** (pick Flow + `ctx.step` for multi-step work, or Task for a standalone/parallel job, and explain why in one sentence).

If the user asks you to build right away without picking an example (or in a single-turn/unattended run), proceed directly with the recommended `researchAgent` default and note they can customize it or switch starters afterward.

Never block a first run on external API keys — ship a deterministic zero-key fallback first, then explain where to add `OPENAI_API_KEY` or `ANTHROPIC_API_KEY` after the first live deploy.

### Default Starter: Durable Flow with Sleep and Invocation (`researchAgent`)

Use the language selected in Step 1 (explicit choice → detected repo/parent-repo language → sole installed local runtime → TypeScript tie-breaker in an empty workspace when both runtimes are installed, with a matching SDK client). Use sample data without external API keys.

The default sequence is a recorded search step → short durable sleep (`await ctx.sleep("10s")`) → invoke a registered analysis task (`await ctx.invoke(analyze_sources, topic, docs)` in Python or `await ctx.invoke(analyzeSources, [topic, docs])` in TypeScript) → recorded synthesis step. Keep `ctx.sleep` and `ctx.invoke` in the flow body, outside inline steps, and configure retries on the step/task that does the work. Requires SDK `1.14.0+` (Python flows must be `async def` and await every `ctx` call) and CLI `2.42.0+` for local `ctx.sleep`/`ctx.invoke` execution.

When presenting this demo to the user, explain the boundary in one plain sentence—for example: *"`researchAgent` is a **Flow** that checkpoints each `ctx.step` and pauses with `ctx.sleep`, while the analysis stage is a **Task** called via `ctx.invoke` so it runs on its own isolated compute."*

### Inline-Only Starter Variant (`researchAgent`)

Requires SDK `1.7.0+` (`1.14.0+` Python for `async def` flows shown below; `1.8.0+` Python for catchable `StepError`) and CLI `2.37.0+` for local replay. Install the latest `1.x` SDK (`npm install @renderinc/sdk` or `pip install render`) and include a `.gitignore` (`node_modules/`, `dist/`, `.venv/`, `.env`) before pushing.

#### TypeScript (standalone root; prefix with `workflows/` inside an existing repo)

`package.json`:

```json
{
  "name": "research-agent-workflow",
  "private": true,
  "type": "module",
  "scripts": {
    "build": "tsc",
    "typecheck": "tsc --noEmit",
    "workflows:start": "node dist/main.js"
  },
  "dependencies": {
    "@renderinc/sdk": "^1.15.0"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "tsx": "^4.20.2",
    "typescript": "^5.0.0"
  }
}
```

`tsconfig.json` (do **not** set `"noEmit": true` here so `npm run build` emits `dist/main.js`):

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rootDir": "src",
    "outDir": "dist",
    "strict": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

`src/main.ts`:

```typescript
import { flow, StepError } from "@renderinc/sdk/workflows";

const retry = { maxRetries: 2, waitDurationMs: 500, backoffScaling: 2 };

function searchDocs(topic: string) {
  return [
    { source: "docs", note: `Core concepts for ${topic}` },
    { source: "benchmarks", note: `Latency and replay profile for ${topic}` },
  ];
}

function analyzeResults(topic: string, docs: { source: string; note: string }[]) {
  return docs.map((d) => `[${d.source}] ${d.note} (${topic})`);
}

function synthesize(topic: string, points: string[]) {
  const hasModelKey = Boolean(process.env.OPENAI_API_KEY || process.env.ANTHROPIC_API_KEY);
  // Replace with an LLM API call once OPENAI_API_KEY or ANTHROPIC_API_KEY is configured.
  return {
    topic,
    mode: hasModelKey ? "model-ready" : "zero-key-demo",
    summary: `Brief for "${topic}":\n${points.map((p) => `- ${p}`).join("\n")}`,
  };
}

flow({ name: "researchAgent" }, async (ctx, topic: string) => {
  const docs = await ctx.step("searchDocs", searchDocs, [topic], { retry });
  let points: string[];
  try {
    points = await ctx.step("analyzeResults", analyzeResults, [topic, docs], { retry });
  } catch (error) {
    if (!(error instanceof StepError)) throw error;
    points = await ctx.step("fallbackAnalysis", () => [`Fallback notes for ${topic}`]);
  }
  return await ctx.step("synthesize", synthesize, [topic, points]);
});
```

`src/client.ts` (uses `runTask` against `render workflows dev`, and `runFlow` against deployed workflows):

```typescript
import { Render } from "@renderinc/sdk";

const topic = process.argv[2] ?? "render workflows";
const render = new Render();

if (process.env.RENDER_USE_LOCAL_DEV === "true") {
  const run = await render.workflows.runTask("researchAgent", [topic]);
  console.log(JSON.stringify(run, null, 2));
} else {
  const slug = process.env.WORKFLOW_SLUG ?? "research-agent-workflow";
  const run = await render.workflows.runFlow(`${slug}/researchAgent`, [topic]);
  console.log(JSON.stringify(run, null, 2));
}
```

#### Python (explicit request, existing Python project, or Python-only runtime)

`main.py` + `client.py`, `async def` flow (`await ctx.step(...)`; step functions may be sync `def` or `async def`).

`requirements.txt`: `render>=1.14.0` (requires Python 3.11+).

`main.py`:

```python
import os
from render import FlowContext, Retry, Workflows
from render.workflows import StepError

app = Workflows()
RETRY = Retry(max_retries=2, wait_duration_ms=500, backoff_scaling=2.0)


def search_docs(topic: str) -> list[dict]:
    return [
        {"source": "docs", "note": f"Core concepts for {topic}"},
        {"source": "benchmarks", "note": f"Latency and replay profile for {topic}"},
    ]


def analyze_results(topic: str, docs: list[dict]) -> list[str]:
    return [f"[{d['source']}] {d['note']} ({topic})" for d in docs]


def synthesize(topic: str, points: list[str]) -> dict:
    has_key = bool(os.environ.get("OPENAI_API_KEY") or os.environ.get("ANTHROPIC_API_KEY"))
    bullets = "\n".join(f"- {p}" for p in points)
    return {
        "topic": topic,
        "mode": "model-ready" if has_key else "zero-key-demo",
        "summary": f'Brief for "{topic}":\n{bullets}',
    }


@app.flow
async def research_agent(ctx: FlowContext, topic: str) -> dict:
    docs = await ctx.step("search_docs", search_docs, topic, retry=RETRY)
    try:
        points = await ctx.step("analyze_results", analyze_results, topic, docs, retry=RETRY)
    except StepError:
        points = await ctx.step("fallback_analysis", lambda t: [f"Fallback notes for {t}"], topic)
    return await ctx.step("synthesize", synthesize, topic, points)


if __name__ == "__main__":
    app.start()
```

`client.py`:

```python
import json, os, sys
from render import Render

topic = sys.argv[1] if len(sys.argv) > 1 else "render workflows"
render = Render()

if os.environ.get("RENDER_USE_LOCAL_DEV") == "true":
    run = render.workflows.run_task("research_agent", [topic])
else:
    slug = os.environ.get("WORKFLOW_SLUG", "research-agent-workflow")
    run = render.workflows.run_flow(f"{slug}/research_agent", [topic])
print(json.dumps(run.results, indent=2))
```

### Alternative Starter: Parallel Tasks (`researchAgent`)

Use tasks when the user wants parallel fan-out across separate compute (`Promise.all` / `asyncio.gather` over `ctx.run`):

```typescript
// src/main.ts
import { task, type TaskContext } from "@renderinc/sdk/workflows";

const fetchSource = task(
  { name: "fetchSource", retry: { maxRetries: 3, waitDurationMs: 1000, backoffScaling: 2 } },
  async (ctx: TaskContext, topic: string, source: string) => ({
    source,
    summary: `Key findings on "${topic}" from ${source}`,
    runId: ctx.metadata.taskRunId,
  }),
);

task(
  { name: "researchAgent" },
  async (
    ctx: TaskContext,
    topic: string,
    sources: string[] = ["docs", "benchmarks", "case-studies"],
  ) => {
    const findings = await Promise.all(sources.map((s) => ctx.run(fetchSource, topic, s)));
    return { topic, findings };
  },
);
```

For Python parallel tasks, define `@app.task` helpers with `TaskContext` first and fan out with `await asyncio.gather(*(ctx.run(fetch_source, topic, s) for s in sources))` inside an `async def` parent task, ending with `app.start()`.

For task-only starters, update the deployed branch of `src/client.ts` / `client.py` to call `runTask` / `run_task` instead of `runFlow` / `run_flow` (e.g., ``render.workflows.runTask(`${slug}/researchAgent`, [topic])`` or `render.workflows.run_task(f"{slug}/research_agent", [topic])`).

## Step 3: Validate Locally First

Confirm registration for each flow and/or task in the workflow; for starters or custom workflows that use `ctx.sleep` or `ctx.invoke`, also follow [sleep and invocation verification](durability.md#sleep-and-invocation-verification).
1. Run `npm run typecheck && npm run build` (TypeScript) and start the local dev server (if default port `8120` is occupied, pass `--port <free-port>` to `render workflows dev` and all local CLI commands, and set `RENDER_LOCAL_DEV_URL=http://localhost:<free-port>` for the SDK client):
   ```bash
   # TypeScript (dev or compiled prod entrypoint)
   render workflows dev -- npx tsx src/main.ts
   # Python
   render workflows dev -- .venv/bin/python main.py
   ```
2. Confirm registration and execute a real run in a second terminal (use `researchAgent` for TypeScript or `research_agent` for Python):
   ```bash
   # Flows (CLI 2.37.0+; tasks list --local does not list flows):
   render workflows flows list --local -o text
   render workflows start researchAgent --local --input='["render workflows"]' -o json   # Python: research_agent
   render workflows tasks runs show <run-id> --local -o json   # terminal success status is "completed"

   # Tasks:
   render workflows tasks list --local -o text
   render workflows start researchAgent --local --input='["render workflows"]' -o json   # Python: research_agent
   render workflows tasks runs show <task-run-id> --local -o json

   # SDK client check (no RENDER_API_KEY needed locally):
   RENDER_USE_LOCAL_DEV=true npx tsx src/client.ts "render workflows"
   # Python:
   RENDER_USE_LOCAL_DEV=true .venv/bin/python client.py "render workflows"
   ```
3. Stop the dev server after verification succeeds, and give the user the two commands to re-test locally after edits.

## Step 4: Deploy to Render and Trigger One Live Run

Once local validation passes, prepare deployment cleanly:

- **Check auth with network access first**: before diagnosing a Render or GitHub login failure, verify the check ran with network access (do not swallow stderr); sandbox DNS or connection errors do not establish that credentials are invalid.
- **Missing Render or GitHub authentication** (only once the user is ready to deploy and you have an interactive terminal with a user who can complete browser auth):
  - **Render CLI**: if `render whoami --output json` confirms you are logged out (and `RENDER_API_KEY` is not set), start `render login` yourself in an interactive terminal session, surface any verification URL or code, keep the session open while the user completes browser auth, then re-run `render whoami --output json` and `render workspace current --output json` and resume automatically.
  - **Git / GitHub**: only when no working Git remote/push auth exists and the user is deploying via GitHub with `gh` installed, start `gh auth login --web --hostname github.com --git-protocol https` in an interactive terminal, show the verification URL and one-time device code, and keep the session open until `gh auth status` succeeds. If a GitHub remote is already configured, retry pushing to that remote first (avoiding creating a duplicate repo when expired credentials were the only issue); otherwise offer `gh repo create <name> --private --source=. --push`. If `gh` is unavailable or the user prefers SSH, GitLab, or Bitbucket, ask for an empty repo URL, add `origin`, commit (with `.gitignore`), and push.
  - **Fallback & security**: if you cannot run an interactive terminal or the browser callback cannot reach the user's machine (e.g., headless/remote/non-TTY environments), ask the user to run the login command locally instead of hanging. Never request passwords, API keys, or tokens in chat.
- **Ask one concise confirmation** before creating any Render resource, naming the active workspace, service name, region, branch, root directory (omit for standalone repos; `workflows` inside an existing repo), and method (`render.yaml` Blueprint if the repo uses Blueprints, else `render workflows create`).

For TypeScript on `--runtime node`, pass `--include=dev` during build (`npm install --include=dev && npm run build`) because `NODE_ENV=production` skips `devDependencies` (including `typescript` and `@types/node`):

```bash
# Omit --root-directory for a standalone repo; add --root-directory workflows inside an existing app repo
render workflows create \
  --name research-agent-workflow \
  --repo . \
  --branch <branch> \
  --region oregon \
  --runtime node \
  --build-command "npm install --include=dev && npm run build" \
  --run-command "npm run workflows:start" \
  --confirm \
  -o json
```

Wait for the release to reach `ready`, verify registration, and run one live execution to completion (use `researchAgent` for TypeScript or `research_agent` for Python):

```bash
render workflows versions list <workflow-id> -o text

# Durable Flow (CLI 2.35.0+, step attempts in 2.38.0+; deployed terminal success status is "succeeded"):
render workflows flows list --workflow <workflow-slug> -o text
render workflows flows runs start <workflow-slug>/researchAgent --input='["render workflows"]' -o json   # Python: <workflow-slug>/research_agent
render workflows flows runs show <flow-run-id> -o json
render workflows flows runs steps list <flow-run-id>
render workflows flows runs steps attempts list <flow-run-id> 0

# Task:
render workflows tasks list <ready-workflow-version-id> -o text
render workflows start <workflow-slug>/researchAgent --input='["render workflows"]' -o json   # Python: <workflow-slug>/research_agent
render workflows tasks runs show <task-run-id> -o json
```

Poll `flows runs show` / `tasks runs show` for a bounded period and report the actual output (or diagnose errors with [troubleshooting.md](troubleshooting.md)).

## Step 5: Handoff and Next-Workflow Expansion

Once the live run succeeds, return a concise handoff:

1. **Dashboard link**: `https://dashboard.render.com/wf/<workflow-id>` (noting that run `<flow-run-id>` / `<task-run-id>` is already visible with its steps and logs, and briefly orienting them on what appears in **Tasks & Flows**—for example, `researchAgent` listed as a **Flow** whose run shows each checkpointed step, alongside any invoked child listed as a **Task**).
2. **What the demo verified**: report the observed step/task results—and for workflows using `ctx.sleep` or `ctx.invoke`, report recorded sleep/wake history and the child task run ID/result (claim suspension only when observed).
3. **How to iterate & trigger**: local dev command, remote CLI trigger, a 3-line app SDK snippet (`runFlow`/`run_flow` or `runTask`/`run_task` with `RENDER_API_KEY`), and where to set `OPENAI_API_KEY` / `ANTHROPIC_API_KEY` to upgrade out of `zero-key-demo` mode.
4. **Recommend the next workflow**: use the app context and code already inspected to suggest 2–3 specific jobs worth trying as workflows (for example, a slow request handler, document processing, webhook retries, or data sync). Name the relevant handler/file when available, why it fits, and one useful test such as retrying a transient failure or resuming after a wait. Recommend the most relevant first experiment. If app context is missing, ask what the app does or offer to inspect its repo instead of inventing app-specific recommendations.
5. **Close with a specific invitation**: for example, “Your PDF export handler looks like a good first candidate: it blocks requests and calls a flaky API. Want me to turn it into a workflow and test retries?” Recommend only; wait for the user to choose before implementing another workflow.
