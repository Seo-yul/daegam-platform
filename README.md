# Daegam

English | [한국어](README.ko.md)

Daegam is a console where a company turns its APIs into MCP Tools, puts them behind Gateways, and builds, runs and
governs the Agents that use them, on its own Kubernetes clusters.

The left menu follows the work. **Tools** holds the MCP Hub, Backend APIs, MCP Servers and Gateways. **Agents** holds
Agents, Skills, Knowledge Base and Database. **Admin** holds Tenant Settings, Audit, Usage, Clusters and Platform
Settings. The home screen is a chat with the Agents you deployed. The console is in Korean and English, and the
screens below come from a running installation.

![Chat with an Agent that answers from an MCP Tool](.github/readme/en/chat.webp)

An Agent answers with the dates it read through an MCP Tool. The line under the answer shows the tokens the turn used
and opens its trace.

## From an API to an MCP Tool

### Backend APIs

Upload or paste a WSDL, Swagger 2.0 or OpenAPI 3.x document. The console checks the document, shows the Tools that come
out of it and converts WSDL and Swagger 2.0 into OpenAPI 3.x that you can edit before saving. A Backend API keeps its
versions, each with a verify report of passed, warned and failed checks. It also keeps the Endpoint to call, the Auth
method and the name of the Kubernetes Secret that holds the credential. The platform stores only the name of the
Secret and never reads its value.

![A Backend API with its versions, connection and Tools](.github/readme/en/backend-api.webp)

### MCP Servers

An MCP Server pins a version of one or more Backend APIs and exposes only the Tools you select. A new version of the
Backend API does not change a server that is already running. Every save makes a revision. You compare two revisions,
deploy one to a cluster and deploy again after a change. Undeploying removes what runs in the cluster and keeps the
definition.

**Tool rules** decide who may call each Tool: members with a role (viewer, developer, tenant-admin), groups of your
identity provider, or the Agents you name. A Tool that writes nothing outside is marked read-only, and argument
conditions refuse a call before it reaches the backend.

![Tool rules and revisions of an MCP Server](.github/readme/en/mcp-server-rules.webp)

The other tabs show the in-cluster endpoint and the external address, readiness, the hub item and Gateways that use the
server, call metrics, and the cluster resources themselves with the fields the platform locks.

### MCP Hub

The hub is the tenant's list of Tool sources: MCP Servers you published, external MCP servers you registered by URL or
as a container image, the platform's own `web_fetch` and `web_search`, and Agents published as Tools. **Import from
catalog** lists the public MCP servers of the ToolHive catalog and fills the registration form. Container images are
accepted only from the registry and the signing keys set in Platform Settings.

![The MCP catalog that fills the registration of an external MCP server](.github/readme/en/hub-catalog.webp)

### Gateways

A Gateway puts several hub items behind one MCP endpoint. You choose how name conflicts between backends are resolved
and what happens when a backend fails. A Gateway has its own Tool rules, which apply on top of each server's rules, so
a call that a server refuses cannot be opened here. A Gateway can be published to the hub and used as a backend of
another Gateway.

When a Gateway is exposed through an Ingress, its Overview gives the settings to paste into Claude Code, Cursor,
VS Code and Codex. A client connects with sign-in, where it opens the browser for login and consent, or with a token.

![A Gateway with its addresses and the client connection settings](.github/readme/en/gateway.webp)

## Agents

### Build on a canvas

An Agent is a graph of nodes:

| Node | What you set |
|---|---|
| Chat trigger | Session TTL, turn limit, per-user rate limit, greeting |
| Agent | One main agent and its subagents; prompt, run limits, response format |
| Model | Provider and model, output tokens, reasoning effort, fallback model |
| MCP | The Tools of a Gateway or an MCP Server, approvals and timeouts per Tool |
| Memory | A Postgres or Redis checkpointer, session index, shared counters, per-user long-term memory |
| Guardrail | Maximum length, deny patterns, PII masking, a judge model |
| Knowledge | A Knowledge Base as a search Tool |

The canvas validates the graph while you edit, and a template gives a working Agent to start from. A saved revision can
be tried in the test chat and then deployed with its replicas, resources and external exposure. With scale to zero, the
pods stop while nobody talks to the Agent and start again at the next conversation or run.

![The Agent canvas with the Tools of a Gateway](.github/readme/en/agent-canvas.webp)

An Agent can also get more than MCP Tools:

- **Code execution.** Each conversation gets an isolated workspace where the Agent runs Python and shell commands and
  makes files. The workspace has no network and is removed after 30 minutes without use or when the conversation
  closes.
- **Skills.** A Skill is a procedure written as `SKILL.md`. The Agent reads the Skill that fits the request and follows
  it.
- **Knowledge Base and Database.** A Database is a Postgres or Redis you register once. A Knowledge Base indexes
  documents into it with an embedding model, and the Agent searches it.
- **Other Agents.** An Agent published to the hub is a Tool that the other Agents of the tenant call.
- **Budgets.** A token budget per session and per day stops an Agent that spends too much.

### Approvals

For each Tool you choose the decisions a person makes before it runs: approve, edit, reject or respond. The chat stops
at the call, shows its arguments and waits. The person can have a choice remembered for 30 days, and the Approvals tab
of an Agent lists what is waiting.

![A Tool call that waits for approval in the chat](.github/readme/en/approval.webp)

### Traces, metrics and evaluation

Each turn has a trace of its model calls and Tool calls with the time each took. With body recording on, the trace also
keeps the arguments and results.

![The trace of a turn with a Tool call opened](.github/readme/en/trace.webp)

The Metrics tab counts sessions, finished turns, tokens, latency and cost, and breaks the model calls and Tool runs
down with their errors. Answers collect thumbs-up and thumbs-down feedback, which you copy into evaluation sets. An
Agent also runs without a person: on a cron schedule or from a webhook trigger of another system.

![Metrics of an Agent](.github/readme/en/agent-metrics.webp)

## Steward

Steward is the assistant in the panel on the right. You ask in plain words, such as "Create an MCP Server from the
Petstore spec", and it does the steps through the platform's API. Steward acts with the permissions of the signed-in
user, so what the user cannot do, Steward cannot do either. Deploying, deleting and changing settings wait for the
user's approval, and the audit log can show only what Steward did.

![Steward made an MCP Server and waits for approval to deploy it](.github/readme/en/steward.webp)

## Running it for a company

### Tenants, roles and sign-in

Every resource belongs to a tenant, and a tenant has its own namespace, members and roles. Tenant Settings holds the
default cluster and the clusters the tenant may use, the namespace's ResourceQuota, and service accounts for programs
such as CI that call MCP without a person. People sign in with local accounts or through OIDC, where Group Mappings
connect the groups of the identity provider to tenants and roles.

### Audit

The audit log has two parts. **Platform API** records who changed what in the console. **MCP proxy** records every
Tool call with the Tool, the backend, the caller and the component it passed, so a call from an Agent through a
Gateway to an MCP Server shows at each hop.

![The MCP proxy audit log filtered to Tool calls](.github/readme/en/audit.webp)

### Usage and cost

Usage shows the tokens and the cost of LLM calls and web searches for a tenant, and Platform Usage shows them across
tenants, both with a CSV download. Prices come from a table per model that an administrator can override. With the LLM
gateway on, Agents and Steward call the gateway and not the provider, only the gateway holds the provider keys, and
token limits per minute apply to each tenant and each provider.

### Clusters

Daegam deploys to the cluster it runs in and to the clusters you register. The preflight of a cluster checks the
Kubernetes and ToolHive versions, whether NetworkPolicy is enforced, and every permission the platform needs there.
Code execution opens on a cluster only after its isolation check passes, and the page shows how many workspaces the
cluster holds at once.

![A cluster with its preflight and the code execution isolation check](.github/readme/en/cluster.webp)

### Platform Settings

Platform Settings holds what applies to every tenant: the default images, model and cluster, OIDC, Steward, the LLM
providers, the LLM gateway and its token limits, the OTLP export of Agent traces to an outside backend, the registry
and signing keys of hub images, the price table, the web Tools with their rate limits, and a CA bundle for private
networks. An API key typed here goes into a Kubernetes Secret and is not shown again.

## How it runs on Kubernetes

Upload a WSDL, Swagger 2.0 or OpenAPI 3.x document and [spec2openapi](https://github.com/Seo-yul/spec2openapi) converts
it into OpenAPI that FastMCP can read and checks it. An MCP Server picks tools from that spec and deploys as an `MCPServer`
CR of the [ToolHive](https://github.com/stacklok/toolhive) operator, whose pods run the fixed runtime image `mcp-runtime`
(FastMCP). A Gateway that combines several MCP servers is a ToolHive `VirtualMCPServer`. An Agent is a canvas graph that
runs as a Deployment of the fixed image `agent-runtime` (LangChain deepagents). The platform never creates pods itself:
it applies the CRs, and for an Agent its Deployment, and reads their status.

```
Backend API ──▶ MCP Server (MCPServer CR, mcp-runtime pod)
                    │  published by hand
                    ▼
                 MCP Hub ──▶ Gateway (VirtualMCPServer CR)

Agent (canvas graph; Deployment, agent-runtime pod)
   tools = MCP Servers or Gateways, knowledge = Knowledge Bases, memory = a Database (Postgres or Redis)

Exposure (optional): an Ingress in front of an MCP Server (through a front MCPRemoteProxy), a Gateway or an Agent
```

MCP Servers, Gateways and Agents each keep the definition and the deployment in one document. Creating one saves a
`draft`; deploying puts its CRs or pods in a cluster; undeploying removes only what is in the cluster and keeps the
definition and its revisions.

## Repository layout

| Path | Content |
|---|---|
| `platform/` | The control plane, FastAPI and MongoDB. `daegam/api` (routers) → `daegam/services` (domain) → `daegam/store` (Mongo) and `daegam/k8s` (cluster clients, CR templates), with `daegam/auth`, `daegam/audit`, `daegam/pipeline` (spec conversion) and `daegam/documents` (document text extraction, run as the `daegam-docparse` service) |
| `ui/` | React 19 and Vite, served by the `daegam-ui` nginx image. Page files follow [ui/src/pages/README.md](ui/src/pages/README.md); `src/api/schema.d.ts` is generated from the server's OpenAPI |
| `mcp-runtime/` | The fixed image of MCP Server pods. The init container fetches the spec and `profile.json`, and the runtime serves them with FastMCP |
| `agent-runtime/` | The fixed image of Agent pods. It builds a deepagents graph from `/config/agent.json` and serves SSE chat ([agent-runtime/README.md](agent-runtime/README.md)) |
| `sandbox/` | The image of the per-session code execution sandbox: a small server on the standard library that runs an Agent's commands in its session workspace and proves its own isolation, with the data tools the image ships |
| `web-tools/` | The image of the platform's `web_fetch` server, run as a clone in each Gateway namespace that uses it. Its address rules are a byte copy of the platform's `urlfetch.py`, and `schema/` holds the tool contract and the shared result samples |
| `charts/daegam/` | The Helm chart that installs Daegam: the platform, the document parser, the UI, the Ingress, their configuration, Secrets and RBAC, and optionally a MongoDB and the LLM gateway's namespace; with `target: remote`, the account and rights the platform uses on a remote cluster ([charts/daegam/README.md](charts/daegam/README.md)) |
| `deploy/` | Values and development pieces: `install.env.example` (the install values described below), `cosign.pub` (the public key image signatures are checked against), `toolhive/` (the ToolHive operator's values), `dev/` (`values-local.yaml`, the chart's values for a local development cluster; the lab backends in [dev/lab](deploy/dev/lab/README.md), mock-oidc and other local helpers) |
| `scripts/` | The e2e gates (`e2e_*.sh`) and their library `scripts/lib/`, the build, push, deploy and verify scripts the `Makefile` calls, and `resolve-images.sh`, which pins the images to their digests before an install |
| `security/` | The accepted vulnerability list for image reports |

## Installing

Daegam installs from the Helm chart in `charts/daegam`, straight from this source tree: build the images, push them to
your own registry, write a values file with the host and the registry, and run `helm upgrade --install`. The
[chart's README](charts/daegam/README.md) covers the prerequisites, the values, the Secrets, upgrades and the order of an
uninstall. `scripts/resolve-images.sh` pins the images you pushed to their digests for your nodes' architecture,
checks their signatures and writes a values file to pass to `helm upgrade` with `-f`.

For development, `make deploy-local` installs the same chart on a local cluster with `deploy/dev/values-local.yaml`:
header authentication, which trusts every request and is for a cluster only you can reach, the locally built images, a
bundled MongoDB and Secrets the chart generates. `make deploy-ui-local` rolls only the UI, and `make undeploy-local`
removes the release with its namespace and data.

## Building and testing

The `Makefile` lists its targets in the comment at its top. `make verify` runs the lint and unit tests of the
Python packages and the UI, and checks the generated API types and the lock files. It needs
[uv](https://docs.astral.sh/uv/), Node.js with the UI's packages (`make ui-install`), shellcheck and Docker. The tests
that need MongoDB, Postgres or Redis run only when their test database addresses (`DAEGAM_TEST_MONGO_URL`,
`DAEGAM_TEST_PG_DSN`, `DAEGAM_TEST_REDIS_URL`) are set: `scripts/local-test-dbs.sh up` starts local stores with
Homebrew and `eval "$(scripts/local-test-dbs.sh env)"` sets the addresses. The e2e gates (`make e2e-*`) need a
cluster, and the images and the lab (`make image`, `make lab-up`) need a checkout of
[spec2openapi](https://github.com/Seo-yul/spec2openapi) at its `v0.5.0` tag in `../spec2openapi` (`SPEC2OPENAPI_DIR`
names another place).

The gates against an installed instance (`make e2e-install` and the `E2E_TARGET=install` branches) and the image
scripts read its install values (the platform host, the registry, the kubeconfig context and the e2e account) from a
copy of `deploy/install.env.example` at `~/.config/daegam/install.env`, or at the path in `INSTALL_ENV_FILE`.

## Built on

- [stacklok/toolhive](https://github.com/stacklok/toolhive): the operator that runs and manages MCP servers
  (Apache-2.0, Go).
- [Seo-yul/spec2openapi](https://github.com/Seo-yul/spec2openapi): converts legacy specs into OpenAPI for FastMCP
  (Apache-2.0, Python).
- [FastMCP](https://github.com/jlowin/fastmcp): the MCP server framework of mcp-runtime.
- [LangChain deepagents](https://github.com/langchain-ai/deepagents): the agent harness of agent-runtime.

The pinned versions are in `platform/pyproject.toml` (spec2openapi, FastMCP), the `Makefile` (`TOOLHIVE_VERSION`) and
`agent-runtime/pyproject.toml` (deepagents).

## License

Daegam is source-available, not open source. It is licensed under the [PolyForm Strict License 1.0.0](LICENSE): you may
use it for noncommercial purposes only, and you may not distribute it or make changes or new works based on it. For any
other use, such as commercial use or a modified version, ask the owner ([Seo-yul](https://github.com/Seo-yul),
janglab15@gmail.com). GitHub's terms of service still let anyone view the repository and fork it on GitHub, but a fork
stays under this license, so changing or distributing it still needs the owner's permission. Third-party material keeps
its own license ([NOTICE](NOTICE)), and security reports go through [SECURITY.md](SECURITY.md).
