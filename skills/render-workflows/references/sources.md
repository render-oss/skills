# Current Sources

Render Workflows and its SDKs change quickly. Use the source that matches the question, and check the installed versions first (see [SKILL.md](../SKILL.md#check-current-sources)).

## Documentation and Repositories

- [Python SDK reference](https://render.com/docs/workflows-sdk-python) for Python signatures and minimum versions
- [TypeScript SDK reference](https://render.com/docs/workflows-sdk-typescript) for TypeScript signatures and minimum versions
- [Render CLI reference](https://render.com/docs/cli-reference#workflows) for current commands and flags
- [Defining Workflow Tasks](https://render.com/docs/workflows-defining) for task behavior and run chaining
- [Limits and Pricing for Render Workflows](https://render.com/docs/workflows-limits) for compute plans, quotas, retention, and pricing
- [Python examples](https://github.com/render-examples/render-workflows-examples-python) and [TypeScript examples](https://github.com/render-examples/render-workflows-examples-ts) for current scaffolding patterns
- [Render SDK repository](https://github.com/render-oss/sdk) for the implementation and changelogs

## SDK Examples to Fetch Before Writing Code

Before generating task or client code, fetch the relevant SDK example to verify current API patterns:

| What | Python | TypeScript |
|------|--------|------------|
| Task definitions (subtasks, retry, fan-out) | [example/task/main.py](https://raw.githubusercontent.com/render-oss/sdk/main/python/example/task/main.py) | [examples/task/](https://github.com/render-oss/sdk/tree/main/typescript/examples/task) |
| Client (run, start, cancel, stream, list runs) | [example/client/main.py](https://raw.githubusercontent.com/render-oss/sdk/main/python/example/client/main.py) | [examples/client/](https://github.com/render-oss/sdk/tree/main/typescript/examples/client) |
| Async client | [example/client/async_main.py](https://raw.githubusercontent.com/render-oss/sdk/main/python/example/client/async_main.py) | — |

## SDK Upgrades

Do not silently upgrade an existing project's SDK major version. If an upgrade is part of the request, read the relevant SDK changelog and migrate all task definitions and callers together.
