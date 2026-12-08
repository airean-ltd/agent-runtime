# @eankhbayar/agent-runtime

Runtimes for running coding agents inside a sandbox and streaming what they do as a stable event log. Two runtimes today: `pi`, and `pi-durable` (experimental).

Contracts and detailed specifications live in the `AGENT` space in [AIREAN HQ](https://airean-hq.vercel.app) (run `hq sync` in this repo to mirror them to `.hq/docs/agent/`).

## Install

Releases are git tags that carry their built `dist/`. The repo is public, so installing one needs no credentials:

```json
{ "dependencies": { "@eankhbayar/agent-runtime": "github:airean-ltd/agent-runtime#v0.15.0" } }
```

Peer dependencies are optional and needed only where a runner is imported:

- `./pi/runner`: `@earendil-works/pi-coding-agent` (`>=0.85.1 <2`) and `typebox` (`^1.3.30`, which takes in 1.4; tests run against typebox 1.4).
- `./pi-durable/runner`: `@earendil-works/pi-durable`, `@earendil-works/chord`, `@earendil-works/pi-schema` and `@earendil-works/pi-coding-agent`, all pinned at `1.5.1`.
- `./models`: needs no AI SDK package; apps pass in the `@ai-sdk/*` factories they already import.

## Tour

Each directory under `src/` is imported by its subpath, e.g. `@eankhbayar/agent-runtime/providers/docker`:

| Area | What it provides | Spec |
|---|---|---|
| `src/contract/` | `RunEvent` schema, JSON-lines emitter/parser, `foldRunEvents` (no Node APIs) | [Run events and the fold](https://airean-hq.vercel.app/docs/agent/contract) |
| `src/core/` | Host `executeRun`, `EventSink`, `SandboxProvider`, `RunStore`, `SessionStore`, reaper, `createPipelineEvents`, `printRunEvent` | [Host runtime, stores and pipeline events](https://airean-hq.vercel.app/docs/agent/core) |
| `gateway/` & `src/core/gateway*` | Egress gateway image and `createInProcessGateway` (Anthropic Messages & OpenAI Chat Completions) | [Egress gateway](https://airean-hq.vercel.app/docs/agent/gateway) |
| `src/models/` | `callModel`, normalized errors/usage/cost, route digests, AI SDK adapter (no Node APIs) | [Models, usage, routes and AI SDK](https://airean-hq.vercel.app/docs/agent/models) |
| `src/job/` | `runJob`: claim, heartbeat, shutdown/release and finish for one job execution | [Job harness](https://airean-hq.vercel.app/docs/agent/job) |
| `src/data/` | Read-only project data commands, `/data` gateway routes and `agent-data` CLI (definitions node-free) | [Data commands](https://airean-hq.vercel.app/docs/agent/data) |
| `src/dispatch/cloud-run/` & `infra/cloud-run/` | Keyless Workload Identity tokens, Cloud Run Job dispatch, redispatch policy, deploy scripts (dispatch node-free) | [Cloud Run dispatch and infrastructure](https://airean-hq.vercel.app/docs/agent/dispatch-cloud-run) |
| `src/providers/docker/` | `DockerSandboxProvider`, `createGateway`, `docker stats` sampling | [Docker sandbox provider](https://airean-hq.vercel.app/docs/agent/provider-docker) |
| `src/providers/cloud-run/` & `smoke/cloud-run/` | In-job gVisor `CloudRunSandboxProvider`, stdio bridge and Cloud Run smoke test | [Cloud Run sandbox provider](https://airean-hq.vercel.app/docs/agent/provider-cloud-run) |
| `src/pi/runner/` | In-sandbox `runAgent`, custom model config, `save_output`, data tools | [Pi runner](https://airean-hq.vercel.app/docs/agent/pi-runner) |
| `src/pi-durable/runner/` | Experimental in-sandbox `runDurableAgent` with SQLite checkpointing | [Pi-durable runner](https://airean-hq.vercel.app/docs/agent/pi-durable-runner) |
| `src/testing/` | `FakeSandboxProvider`, `FakeSink`, `FakeRunStore`, fake `sandbox` CLI and fake model upstream | [Testing doubles](https://airean-hq.vercel.app/docs/agent/testing) |

### In the sandbox

A project builds its own sandbox image (Node 24+, tools the agent needs, peer deps, and this package copied from the host's `node_modules`) and runs a small entrypoint:

```ts
import { createSaveOutputTool, runAgent } from "@eankhbayar/agent-runtime/pi/runner";

await runAgent({
  defaultModel: { provider: "kimi-coding", model: "kimi-for-coding" },
  systemPrompt: ({ outputsDir }) => `You analyse … Write results to ${outputsDir}.`,
  customTools: ({ outputsDir, emit }) => [
    createSaveOutputTool({ outputsDir, emit, kinds: ["table", "chart", "report"] }),
  ],
});
```

Run `--check` against the image to validate setup without calling a model.

### On the host

Build the gateway image (`docker build -t myproject-egress-gateway node_modules/@eankhbayar/agent-runtime/gateway`) and drive runs through `executeRun`:

```ts
import { executeRun } from "@eankhbayar/agent-runtime/core";
import { createGateway, DockerSandboxProvider, sampleUsage } from "@eankhbayar/agent-runtime/providers/docker";

const gateway = createGateway({ container: "myproject-egress-gateway" });
await gateway.ensure({ image: "myproject-egress-gateway", llm });
const provider = new DockerSandboxProvider({
  namespace: "myproject",
  gatewayContainer: gateway.container,
  gatewayAlias: gateway.alias,
});

const outcome = await executeRun({
  provider,
  sink,
  tokens: gateway,
  runId,
  prompt,
  command: ["node", "/opt/runner/runner.js"],
  image: "myproject-runner",
  limits: { wallClockMs: 15 * 60_000, cpus: 1.5, memoryMb: 1536 },
  mounts: [{ localDir, remoteDir: "/data", verify: { "data.duckdb": sha256 } }],
  env: { LLM_PROVIDER: llm.provider, LLM_MODEL: llm.model, LLM_BASE_URL: gateway.url },
  usage: sampleUsage,
  keepSandbox: true,
});
```

On Cloud Run Jobs, swap in `CloudRunSandboxProvider`, `createInProcessGateway`, `DirectorySessionStore` and `runJob` — see the specs above.

## Develop & Release

```bash
pnpm ready      # format/lint check, typecheck, test, build
```

To release, bump `version` in `package.json` in the PR. When it merges, the Release workflow runs `pnpm ready`, tags `v<version>` with its built `dist/` and pushes the tag. A merge that leaves the version alone releases nothing, so two version bumps merged one after the other each get their tag. `pnpm release` does the same from a clean `main` on your machine, should the workflow be down.
