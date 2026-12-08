# AgentForge as a Secure Software Factory

> Part of the [AgentForge documentation](README.md).
>
> Proposed architecture, open-source evaluation, recommendation and release plan for aligning
> AgentForge with the [Agent Baseline controls](https://github.com/agentbaseline/agentbaseline/blob/main/whitepaper/CONTROLS.md)
> (1.0-draft, 35 controls) and the
> [Secure Software Factory reference architecture](https://github.com/agentbaseline/agentbaseline/tree/main/software-factory)
> (version 1, 13 October 2026). **Target: Level 3, the agent-orchestrated factory.**

Status: proposal. Assessed against AgentForge v0.3.1 (`7121edd`). Open-source facts were checked on
8 December 2026 from licence files, package registries and release tags; anything that could not be
confirmed from a primary source is marked *unverified*. Vendor documentation sites were not
reachable during the review, so a few feature claims rest on project READMEs and search results and
are marked as such.

## Contents

1. [Summary](#1-summary)
2. [Where AgentForge stands today](#2-where-agentforge-stands-today)
3. [Design principles](#3-design-principles)
4. [Proposed architecture](#4-proposed-architecture)
5. [Open-source evaluation](#5-open-source-evaluation)
6. [Recommendation](#6-recommendation)
7. [Release plan: six vertical slices](#7-release-plan-six-vertical-slices)
8. [Control coverage by release](#8-control-coverage-by-release)
9. [Conformance tests](#9-conformance-tests)
10. [Risks, limits and open decisions](#10-risks-limits-and-open-decisions)
11. [Sources](#11-sources)

---

## 1. Summary

The reference architecture says a factory needs two things that do not depend on the agent's own
judgment: **loops** that decide whether the software is acceptable, and **boundaries** that decide
what the agent may do. AgentForge already has the loops (the harness model, validate steps, the
test-fix loop, human gates). It has almost none of the boundaries: agents run on the host with the
operator's credentials, there is no authentication, and no policy sits between an agent and the
systems it can reach.

The proposal is to turn AgentForge's control plane into the paper's **trusted enforcement plane**
and move everything an agent runs into a per-task sandbox:

- **Keep the model loop in the trusted worker and run only the tools in the sandbox.** The model
  key then never enters the sandbox, and the sandbox needs no model access at all.
- **The agent never pushes.** The control plane seeds the workspace, collects the diff, verifies it
  outside the sandbox that produced it, and opens the pull request itself.
- **Put every external capability behind an AgentForge port** (sandbox, egress, authorization,
  secrets, evidence, queue) with a laptop adapter and a production adapter. Several of the best
  open-source options are under a year old, so none should be hard-wired.
- **Expose the control plane as a small MCP server** (list profiles, propose task, status, result,
  stop, feedback). An orchestrator agent, AgentForge's own or an external one such as Hermes,
  drives the factory through that surface and can propose but never grant.

Recommended open-source stack, in one line per boundary:

| Area | Laptop / Docker Compose | Shared / Kubernetes |
|---|---|---|
| Sandbox | Hardened per-task container (dockerode), Gondolin microVM for untrusted work | kubernetes-sigs/agent-sandbox with Kata or gVisor |
| Network | Internal-only Docker network; egress gateway with credential injection (iron-proxy) | Same gateway, forced by NetworkPolicy or Cilium FQDN rules |
| Supply chain | Verdaccio with release-age filter; cosign and in-toto; Syft, Grype, Betterleaks, Opengrep | Same |
| Identity and access | OIDC login (`openid-client`), per-run tokens (`jose`), Cedar in-process, GitHub App tokens | Keycloak, SPIRE, the same Cedar policies behind an AuthZEN endpoint, OpenBao |
| Inference and MCP | agentgateway | agentgateway |
| Execution | Leased queue and step table in SQLite | pg-boss on Postgres |
| Observability | OpenTelemetry GenAI spans to a Collector; hash-chained evidence log | Langfuse plus Prometheus and Grafana; evidence checkpoints in object-lock storage |
| Evaluation | promptfoo | promptfoo, Inspect AI |

Delivery is six releases. Each one is a complete end-to-end flow that a user can run and that
proves its own invariants with conformance tests:

| Release | Slice | Factory level reached |
|---|---|---|
| R1 | Trusted single-operator run | — (hardening) |
| R2 | Sandboxed brief to pull request | Level 1 |
| R3 | Team factory: issue to reviewed pull request | Level 2, execution |
| R4 | Governed factory: profiles, grants, evidence | Level 2, complete |
| R5 | Signal-driven factory with an orchestrator agent | Level 3, orchestration |
| R6 | Ship and close the loop | Level 3, complete |

---

## 2. Where AgentForge stands today

Scores are on a 0–10 scale of my own (Agent Baseline defines none): 0 absent, 1–2 declared or
roadmap only, 3–4 partly enforced, 5–6 enforced with gaps, 10 enforced and tested at Level 3.

| Outcome | Controls | Score today | Main reason |
|---|---|---|---|
| Discover | DIS-01..07 | 13 / 70 | Definition history exists in the platform store; no owner, risk class, component registry or access map |
| Constrain | CON-01..04 | 5 / 40 | No isolation; tool allowlist is default-allow; `sandbox.*` is parsed and ignored |
| Authorize | AUT-01..09 | 9 / 90 | No authentication, no agent identity, static keys in the agent's environment |
| Observe | OBS-01..06 | 11 / 60 | Run records and spans exist; tool calls are not durable; the audit table is agent-reachable |
| Validate | VAL-01..04 | 10 / 40 | Test loop and human gates work; no SAST, secret or dependency gates; no adversarial tests |
| Respond | RES-01..05 | 7 / 50 | Stop aborts in-process model calls only; no quarantine, no pinning |
| **Total** | 35 | **55 / 350** | |

| Factory component | Score today |
|---|---|
| Sandbox | 1 |
| Network | 1 |
| Supply chain | 2 |
| Identity and access | 1 |
| Inference / model gateway | 2 |
| Execution layer | 4 |
| Orchestrator (Level 3) | 2 |
| Observability | 3 |
| Profiles | 2 |
| Inner loop / verification | 6 |
| Outer loop / evals | 2 |

Four facts drive most of these scores:

1. **Only the local executor is wired.** `packages/core/src/di/executor-factory.ts` builds
   `LocalAgentExecutor` only. `DockerAgentExecutor`, `RemoteAgentExecutor`, `PostgresJobQueue`,
   `ReconciliationLoop`, `NodeHealthMonitor` and the leader elector are never instantiated, and
   worker dispatch is not connected. The README and roadmap describe these as shipped.
2. **Agents run on the host with the operator's secrets.** Script steps run `/bin/sh -c` with the
   whole `process.env` (`packages/core/src/engine/steps/script-step.ts`).
3. **Nothing is authenticated.** No route reads a request header. Gate approval takes a free-text
   reviewer. Gate `approvers`, `gateDefaults.timeout`, `retryPolicy`, `sandbox.*` and `spec.limits`
   are parsed and never enforced.
4. **The state and audit database sits beside the agent's working directory** as a plain table.

There are also plain vulnerabilities that are independent of alignment and are fixed in R1: an
unauthenticated arbitrary file read (`/api/v1/artifact-content?path=`), shell injection through
unescaped template substitution, and step keys that the schema silently drops.

---

## 3. Design principles

These come from the reference architecture, plus lessons from a comparable plan for a Hermes-based
factory.

1. **The agent proposes, policy authorizes, infrastructure enforces.** No control may depend on
   the agent choosing to respect it. Prompt rules, tool descriptions and in-loop guards are useful
   guidance; they are not boundaries.
2. **The control plane is the trusted enforcement plane.** Agents cannot reach or configure it. It
   holds every credential, makes every authorization decision and writes every evidence record.
3. **Brain outside, hands inside.** The model loop runs in the trusted worker. Every tool call and
   script step executes in the sandbox. Extensions loaded into the worker are trusted components
   and must be pinned and signed like any other.
4. **The agent never holds a credential and never pushes.** The control plane seeds the workspace
   and performs the push and the pull request after verification passes.
5. **Verify outside the sandbox that produced the work.** The verify stage runs in a fresh sandbox
   or in CI, so the agent cannot tamper with its own checks.
6. **The orchestrator proposes only.** It gets a narrow tool surface and can request a profile and
   scope. It cannot start agents, choose a network policy, supply credentials or approve anything.
7. **Fail closed.** A run does not start if a required enforcement point is down, and a run that
   cannot write its evidence record stops.
8. **Ports first, adapters second.** Each boundary is an interface in `packages/core/src/domain/ports`
   with at least two adapters. The young projects in section 5 can then be swapped without
   touching the engine.
9. **Controls before autonomy.** Each level's boundaries ship before the autonomy that needs them.
10. **Every release proves its invariants.** A conformance suite runs the same attacks on every
    change, and a traceability file maps every control to a mechanism and a test.
11. **Record partial coverage as partial.** Where a control is only partly met, the document and
    the traceability file say so and name the accepted risk.

---

## 4. Proposed architecture

### 4.1 Trust zones

| Zone | What is in it | Trust |
|---|---|---|
| Inputs | Briefs, tickets, alerts, webhook payloads, tool responses, review comments | Untrusted |
| Orchestrator | The planner agent (AgentForge's own or an external one such as Hermes) | Untrusted: its plans are requests |
| Sandbox | Everything an agent executes: shell, file tools, tests, package installs | Untrusted |
| Enforcement plane | Control plane API, authorization, admission, execution layer, gateways, evidence log, the worker's model loop | Trusted: hardened like any production control plane, changed only through review |
| Downstream | Source control, model providers, registries, MCP servers, APIs | Untrusted destinations reached only through the gateways |

### 4.2 Component view

```
 Untrusted inputs                TRUSTED ENFORCEMENT PLANE (agents cannot reach or configure it)
 brief / ticket / alert /      ┌──────────────────────────────────────────────────────────────────┐
 webhook / schedule            │  Approval service  ◄── authenticated human, step-up              │
        │                      │        ▲                                                         │
        ▼                      │        │ high-impact actions                                     │
 ┌──────────────┐ propose_task │ ┌──────┴───────────┐  decide   ┌──────────────────────────────┐  │
 │ Orchestrator │ ───MCP─────► │ │ Authorization    │◄─────────►│ Profile + component registry │  │
 │ agent        │              │ │ service (Cedar)  │           │ (versioned, signed, pinned)  │  │
 │ no creds,    │ ◄─status──── │ │ task grants      │           │ + blocklist                  │  │
 │ no start     │              │ └──────┬───────────┘           └──────────────┬───────────────┘  │
 └──────────────┘              │        │ grant                                │ admission        │
                               │ ┌──────▼──────────────────────────────────────▼───────────────┐  │
 ┌──────────────┐  API + SSO   │ │ EXECUTION LAYER  intake → authorize → admit → run → verify  │  │
 │ Dashboard /  │ ───────────► │ │ durable queue, leases, step table, kill switch              │  │
 │ CLI (humans) │              │ └──────┬───────────────────────────────┬──────────────────────┘  │
 └──────────────┘              │        │ dispatch                      │ every decision + event  │
                               │ ┌──────▼──────────────────┐     ┌──────▼──────────────────────┐  │
                               │ │ WORKER                  │     │ Evidence log                │  │
                               │ │ model loop (trusted)    │     │ append-only, hash-chained,  │  │
                               │ │ tool calls ─┐           │     │ signed checkpoints          │  │
                               │ └─────────────┼───────┬───┘     └─────────────────────────────┘  │
                               │               │ exec  │ inference                                │
                               │   ┌───────────▼─────┐ │   ┌──────────────────────────────────┐   │
                               │   │ SANDBOX per task│ │   │ GATEWAYS (hold all credentials)  │   │
                               │   │ no credentials  │ └──►│ model: allowlist, budgets        │   │
                               │   │ task workspace  │────►│ egress: default-deny, injection  │   │
                               │   │ destroyed at end│     │ packages: admission, cooldown    │   │
                               │   └─────────────────┘     │ MCP / API: per-call authorization│   │
                               │                           └───────┬──────────────────────────┘   │
                               └───────────────────────────────────┼──────────────────────────────┘
                                                                   ▼
                                            Source control · model providers · registries · MCP · APIs
```

### 4.3 Components

| Component | Paper term | AgentForge today | Change |
|---|---|---|---|
| Control plane API and dashboard | Enforcement infrastructure | `packages/core/src/dashboard` | Add authentication, RBAC, Origin checks; remove the file-read hole |
| Execution layer | Execution layer | `pipeline-controller.ts`, `pipeline-executor.ts`, in-memory dispatch | Durable leased queue, step table, the run lifecycle in 4.4, kill switch |
| Worker | Execution layer / harness | `node-start.ts`, `LocalAgentExecutor` | Runs the model loop; routes every tool call and script step to the sandbox |
| Sandbox provider | Sandbox | `sandbox.port.ts` exists, never supplied | Extend the port; add Docker, Gondolin and Kubernetes adapters |
| Egress gateway | Egress proxy | None | New: default-deny, per-run allowlist, credential injection, audit |
| Model gateway | Model gateway | `IExecutionBackend` calls providers directly | Route inference through a gateway with a model allowlist and budgets |
| Package admission | Supply chain firewall | None | Registry proxy as the only package source reachable from the sandbox |
| Authorization service | Runtime authorization service | None | New port and service; signed task grants; delegation that only narrows |
| Approval service | Independent approval | `gate-controller.ts` with free-text reviewer | Authenticated approvers, roles, approver independent of requester, step-up |
| Profile and component registry | Profiles; agent and component registries | Agent YAML; platform definition store with history | New `Profile` kind with owner and risk; digests; signatures; blocklist |
| Admission controller | Admission enforcement | YAML schema validation only | Verify signature, digests, scans and evaluation evidence before dispatch |
| Evidence log | Tamper-evident audit log | `audit_log` table in the agent-reachable database | Append-only, hash-chained, signed checkpoints, outside agent reach |
| Verify stage | Verification | Script steps inside the agent's own run | Hard gates in a fresh sandbox: tests, secrets, SAST, dependencies, licences |
| Factory MCP server | Orchestrator interface, preflight | None | Six tools; the only capability an orchestrator has |
| Orchestrator agent | Orchestrator | None (predefined pipelines only) | New agent kind with no tools except the factory MCP server |
| Monitor | Monitoring agent | Static limits only | Detectors on the step table, then an agent that can flag and request, never grant |
| Signal intake | Signals | CLI and an unauthenticated POST | Signed webhooks, schedules, alert receivers; payloads treated as untrusted |

### 4.4 Run lifecycle

Every agent run, however it was triggered, goes through the same ten steps. The execution layer
owns all of them.

| Step | What happens | Fails closed when |
|---|---|---|
| 1. Intake | Authenticate the requester or verify the signal's signature. Validate the structure and type of the input. Reject unknown profiles and repositories. | Identity or signature cannot be verified |
| 2. Authorize | The authorization service computes the task grant from trusted context: requester, profile, repository, policy and the parent grant if delegated. The orchestrator's text is not an input. The result is `authorized`, `pending_approval` or `denied`. | The service is unavailable |
| 3. Admit | Verify the profile signature and component digests, check the blocklist, and confirm evaluation evidence exists for this exact profile digest. Snapshot the resolved definition for the run. | Any check fails, or a required enforcement point is down |
| 4. Create sandbox | Create a fresh sandbox from the profile: image, isolation level, resource limits, network attached to the gateways only. No environment secrets. | The sandbox or gateway cannot start |
| 5. Seed workspace | The control plane fetches the repository with a short-lived token, strips embedded credentials, and copies the tree into the sandbox. | Secret screening fails |
| 6. Run | The worker's model loop runs; each tool call executes in the sandbox. Events, tool calls and step results are written to the step table. Time, turn and spend budgets are enforced. | A budget is exceeded or evidence cannot be written |
| 7. Collect | The control plane pulls the diff, logs and artifacts out. The agent does not push. | — |
| 8. Verify | In a fresh sandbox: tests, lint, secret scan, SAST, SBOM and vulnerability scan, licence check. | Any hard gate fails |
| 9. Publish | The control plane pushes to `agent/<run-id>/…` and opens a pull request with a signed provenance statement. Merge and deploy are separate high-impact actions under the approval policy. | Approval is missing |
| 10. Destroy | The sandbox is destroyed. Its state is kept as evidence only if the run failed or tripped an alert. | — |

### 4.5 The orchestrator interface

The factory exposes six MCP tools. They are the only factory capability an orchestrator has.

| Tool | Behaviour |
|---|---|
| `factory_list_profiles` | Names and descriptions only |
| `factory_propose_task(profile, repo, objective, source_ref, requested_scope?, parent_run_id?)` | Returns `{run_id, state, reason}`. The scope is a request, never a grant |
| `factory_run_status(run_id)` | State, current step, cost so far |
| `factory_run_result(run_id)` | Pull request URL, diff statistics, verification results, provenance link |
| `factory_stop(run_id)` | Stops one run |
| `factory_feedback(run_id, review_comments)` | Starts a follow-up run through the same authorization flow |

The orchestrator passes `source_ref` (a ticket or alert identifier), not the raw body. The control
plane fetches the content itself so it can validate and screen it. An external orchestrator such as
Hermes connects to the same server with its own rate-limited identity; AgentForge's built-in
orchestrator agent uses it in exactly the same way.

### 4.6 Profile

A profile is one versioned, signed artifact per kind of agent. It is the upper bound on what any
task of that kind can do. Only its enforced parts are boundaries; skills and context guide the
agent without constraining it.

```yaml
apiVersion: agentforge/v1
kind: Profile
metadata:
  name: code-fix
  version: 3
  owner: { business: team-payments, technical: platform-eng }
  purpose: Fix defects in existing services from a ticket
  riskClass: medium            # selects the approval policy and the validation set
  status: active               # active | retired | quarantined
spec:
  components:                  # pinned by digest; a mismatch blocks admission
    agent: { ref: developer, digest: sha256:… }
    prompts: [{ ref: developer.system, digest: sha256:… }]
    extensions: []
    models: [{ provider: anthropic, allow: ["claude-sonnet-*"] }]
    mcpServers: []
  sandbox:
    provider: docker           # docker | gondolin | kubernetes
    isolation: container       # container | gvisor | microvm
    image: ghcr.io/…@sha256:…
    resources: { cpu: "2", memory: 2g, pids: 512, timeoutSeconds: 5400 }
    tools: [read, write, edit, bash, grep, find]
  network:
    default: deny
    packages: { registries: [npm, pypi], minReleaseAgeDays: 7 }
    routes: []                 # named egress routes with credentials injected at the gateway
  budgets: { maxTurns: 150, maxCostUsd: 8 }
  actionPolicy:
    forbiddenWritePaths: [".github/workflows/**", "**/.env*", "infra/**"]
  autonomy:
    needsApproval: [merge, push_protected_branch, workflow_file_change, new_dependency, deploy]
  validation:
    required: [tests, lint, secret_scan, sast, dependency_scan, license_check]
```

### 4.7 Deployment tiers

The same ports serve two tiers, so a slice proven on a laptop behaves the same way in production.

| Port | Laptop / Docker Compose | Shared / Kubernetes |
|---|---|---|
| `ISandboxProvider` | Hardened container; Gondolin microVM where KVM or Apple silicon is available | agent-sandbox with a Kata or gVisor RuntimeClass |
| `IEgressGateway` | iron-proxy container on an internal network | The same proxy as a Deployment, forced by NetworkPolicy or Cilium |
| `IModelGateway` | agentgateway binary | agentgateway with its Kubernetes controller |
| `IAuthorizationService` | Cedar WASM in the control-plane process | The same policies behind an AuthZEN endpoint |
| `ISecretProvider` | SOPS-encrypted file, decrypted only in the gateway | OpenBao |
| `IIdentityProvider` | Any OIDC issuer through `openid-client`; Dex in the Compose file | Keycloak; SPIRE for workloads |
| `IJobQueue`, `IStepStore` | Leased queue and step table in SQLite | pg-boss and the same step table in Postgres |
| `IEvidenceLog` | Hash chain in a control-plane-only SQLite file, signed checkpoints | Insert-only Postgres role, checkpoints in object-lock storage |
| `IAdmissionController` | In-process | In-process |
| Telemetry | OpenTelemetry Collector, `grafana/otel-lgtm` | Collector, Langfuse, Prometheus, Grafana |

---

## 5. Open-source evaluation

Selection criteria, in order:

1. **Licence.** Permissive (MIT, Apache-2.0, MPL-2.0) for anything embedded in an MIT project.
   AGPL software is acceptable only as an optional, separately run service. BSL, SSPL and Elastic
   licences are not defaults.
2. **Fit with a Node 22 control plane.** An npm library or a single binary beats a platform.
3. **Runs offline in Docker Compose** with one extra container at most, and has a Kubernetes path.
4. **Enforcement happens outside the agent.**
5. **Maturity and release hygiene**, including any supply-chain incidents.

### 5.1 Sandbox

| Candidate | Licence | Version | Isolation | Node surface | Verdict |
|---|---|---|---|---|---|
| Hardened Docker via dockerode | Apache-2.0 | 5.0.1 | Namespaces and cgroups; `runsc` or Kata as a drop-in runtime | Docker API | **Default.** Mature parts, no new service. Needs rootless Docker or a socket proxy because the Docker socket is root-equivalent |
| Gondolin | Apache-2.0 | 0.14.0 | libkrun or QEMU microVM | Native TypeScript: `VM.create`, `vm.exec` | **MicroVM tier for laptops.** Host-side egress allowlist and placeholder secrets built in; same organisation as `pi`; requires Node 22.19, which AgentForge already does. Small project, local and remote-daemon only |
| kubernetes-sigs/agent-sandbox | Apache-2.0 | 1.0.13 (CRDs `v1beta1`) | Delegated to RuntimeClass | Go and Python SDKs; use `@kubernetes/client-node` | **Kubernetes tier.** You build exec and file plumbing |
| Strands Box | Apache-2.0 | 0.4.0, preview | Namespaces and seccomp on Linux, Seatbelt on macOS | None: CLI with `box.toml` and `policy.dw`, or a Rust library | **Optional provider, later.** See below |
| Alibaba OpenSandbox | Apache-2.0 | 1.3.0 | Docker locally; runc, gVisor, Kata or Firecracker on Kubernetes | npm SDK | Runner-up. One API for both tiers with an egress sidecar and credential vault, but it needs a Python server and its egress does not work under gVisor |
| microsandbox | Apache-2.0 | 0.8.4, beta | libkrun microVM | npm SDK | Alternative to Gondolin; breaking changes expected |
| Anthropic sandbox-runtime | Apache-2.0 | 0.0.83, research preview | bubblewrap or Seatbelt | Native TypeScript | No-Docker developer fallback. No CPU or memory limits |
| E2B | Apache-2.0 runtime, MIT SDK | 2026.30 | Firecracker | npm SDK | Too heavy to self-host for this project |
| gVisor, Kata, Firecracker | Apache-2.0 | mature | Building blocks | None directly | Used through Docker runtimes or RuntimeClass |
| Daytona | AGPL-3.0, repository unmaintained since June 2026 | — | — | — | Rejected |
| Docker Sandboxes (`sbx`) | Proprietary | — | — | — | Not open source |
| Upstash Box | Hosted service | — | Container | npm SDK | Not open source. Workable as an optional managed adapter behind the same port; details come from the Hermes plan and were not re-verified |

**On Strands Box.** It is the closest single project to the shape of the reference architecture.
The agent runs in an OS sandbox; every shell command, network request and MCP call is checked
against a Dogwood policy outside the model; keys stay outside and are substituted as a request
leaves; each run keeps a decision record. It already supports `pi`, Claude Code and Codex.

It is not the default boundary for AgentForge today, for four reasons taken from its own
documentation: it is in preview (v0.4); it has no Node API; it uses process-level isolation rather
than a container or VM; and its run records are "a plain file on your machine, not a tamper-proof
audit log". Its file rules also apply only to its own shell, not to the agent's file tools.

Where it fits: as an `ISandboxProvider` for an *external coding-agent CLI* executor, when a team
wants to run Claude Code, Codex or the `pi` CLI as the harness. AgentForge would generate
`box.toml` and `policy.dw` from the profile and start Box Core as a subprocess. Plan a spike in R2
and ship the adapter once Box leaves preview.

### 5.2 Network and egress

| Candidate | Licence | Version | What it gives | Verdict |
|---|---|---|---|---|
| Internal Docker network | — | — | No route out; a client that ignores proxy settings simply fails | **R2 baseline.** With the model loop outside the sandbox, the only destination needed is the package proxy |
| iron-proxy | Apache-2.0 | 0.62.0 | TLS-intercepting proxy with DNS, default-deny, token-for-secret swap, per-request audit, OTel export | **Egress gateway pick.** Pre-1.0 and single vendor, so it sits behind `IEgressGateway` and is pinned by digest |
| mitmproxy | MIT | 12.3.1 | Mature interception; allowlist and injection as a Python add-on you own | Fallback |
| agentgateway | Apache-2.0 | 1.8.1 | Model, MCP and A2A gateway with a CONNECT egress mode | Used for inference and MCP (5.5). Credential injection into arbitrary intercepted HTTPS is unverified |
| Stripe Smokescreen | MIT | 1.0.1 | CONNECT proxy with hostname rules and internal-IP blocking | No interception, so no credential injection |
| Envoy, Squid | Apache-2.0, GPL | — | Generic allowlisting | Injection is do-it-yourself |
| Cilium FQDN policy | Apache-2.0 | 1.20.5 | DNS-aware default-deny per pod | Kubernetes only. It forces traffic to the proxy; it is not the proxy |
| superfly/tokenizer | — | 0.0.2 (2023) | — | Stale |
| Infisical agent-vault | MIT plus `ee/` | — | — | Deprecated by its own README |

### 5.3 Runtime activity monitoring

| Candidate | Licence | Version | Verdict |
|---|---|---|---|
| Gateway and sandbox-runtime records | — | — | **Primary source.** Proxy audit and execution-layer events into the evidence log. Available on every platform |
| Tetragon | Apache-2.0 | 1.8.0 | **Pick on Linux hosts and Kubernetes.** eBPF process, file and network events with container attribution |
| Falco | Apache-2.0 | 0.45.2 | Runner-up. Removed its gVisor engine in 0.44 |

Host eBPF does not see inside microVM guests, so for the microVM tier the gateway records are the
network evidence.

### 5.4 Identity, authorization and secrets

| Capability | Candidate | Licence | Version | Verdict |
|---|---|---|---|---|
| Policy engine | Cedar (`@cedar-policy/cedar-wasm`) | Apache-2.0 | 4.15.0 | **Pick.** In-process WASM, schema-validated policies. It answers allow or deny; computing the grant is AgentForge code |
| | Open Policy Agent | Apache-2.0 | 1.23.0 | Runner-up as a sidecar if Rego should return the grant document |
| | Cerbos | Apache-2.0 | 0.58.0 | In-process mode needs a commercial account |
| | OpenFGA, SpiceDB | Apache-2.0 | — | Relationship checks, not attribute-bounded task scopes |
| | node-casbin | Apache-2.0 | 5.51.1 | Simpler fallback |
| | Oso | — | — | Archived |
| Human login | `openid-client` + `jose` | MIT | 6.9.1, 6.3.0 | **Pick.** Relying party to any OIDC issuer; no extra container |
| | Keycloak | Apache-2.0 | 26.8.2 | **Production issuer.** The only candidate where DPoP, token exchange and step-up were all confirmed |
| | Dex | Apache-2.0 | 2.46.1 | Small issuer for the Compose file; no step-up of its own |
| | Authentik | MIT core | 2026.11.0 | Runner-up |
| | Zitadel | AGPL-3.0 | — | Not a default |
| Step-up | `@simplewebauthn/server` | MIT | 14.1.0 | **Pick.** A WebAuthn assertion bound to the hash of the specific action |
| Run identity | Per-run JWT minted with `jose` | MIT | — | **Pick for both tiers.** `sub` is the run, an `act` chain records delegation, `cnf.jkt` binds the holder |
| | SPIFFE / SPIRE | Apache-2.0 | 1.16.0 | Production workload identity. Per workload, not per run, so the run token still sits on top |
| Source-control credentials | GitHub App installation tokens (`@octokit/app`) | MIT | 16.1.5 | **Pick.** One hour, narrowed to named repositories and permissions |
| Secrets | SOPS | MPL-2.0 | 3.13.3 | **Laptop pick** for the few root secrets |
| | OpenBao | MPL-2.0 | 2.7.3 | **Production pick** |
| | HashiCorp Vault | BSL 1.1 | — | Not open source |
| | Infisical | MIT core; dynamic secrets under `ee/` | — | Runner-up if the enterprise licence is acceptable |

Agent-identity standards (the WIMSE agent drafts, AAuth, the MCP authorization specification) are
still moving. Build on the stable RFCs underneath them: OAuth token exchange (RFC 8693) and DPoP
(RFC 9449). No candidate provides grant computation, delegation attenuation, per-run identity or
approval bound to a specific action; those are AgentForge code in every option.

### 5.5 Model and MCP gateway

| Candidate | Licence | Version | Verdict |
|---|---|---|---|
| agentgateway | Apache-2.0 | 1.8.1 | **Pick for both tiers.** One binary; provider keys held server-side; budgets and rate limits keyed on a token claim, so per task; per-tool rules for MCP; OTel. Reached 1.0 in March 2026 |
| Bifrost | Apache-2.0 | 2.8.0 | Runner-up. Governance in the open tree; clustering and the MCP gateway are enterprise |
| Agent Router (formerly Envoy AI Gateway) | Apache-2.0 | 1.3.0 | Kubernetes runner-up |
| LiteLLM proxy | MIT plus `enterprise/` | 1.112.3 | **Not recommended.** Compromised releases twice in 2026 (March and October). A component that holds every provider key needs a better release record |
| Portkey gateway | MIT | — | Acquired; no commits since May 2026 |
| Helicone | Apache-2.0 | — | Maintenance mode |
| Docker MCP Gateway | MIT | 0.44.3 | Runner-up for MCP on laptops: server isolation and signature checks, but no per-identity policy |
| ToolHive | Apache-2.0 | 0.77.0 | Kubernetes runner-up for MCP; its Cedar authorizer matches the policy pick |
| IBM ContextForge | Apache-2.0 | 1.1.2 | Heavier Python stack |

### 5.6 Supply chain

| Capability | Candidate | Licence | Version | Verdict |
|---|---|---|---|---|
| Signing | cosign with a key pair | Apache-2.0 | 3.1.6 | **Pick.** Works offline; `sign-blob` and `attest-blob` |
| Verification | `sigstore` npm | Apache-2.0 | 5.0.1 | **Pick.** Verify bundles in-process at admission |
| Provenance format | in-toto Statement in a DSSE envelope | Apache-2.0 | — | **Pick.** Plain JSON; no JavaScript library exists or is needed |
| Rug-pull detection | SHA-256 digests re-checked before every step | — | — | Own code, using Node `crypto` |
| SBOM and vulnerabilities | Syft + Grype | Apache-2.0 | 1.57.2, 0.122.1 | **Pick.** Offline database |
| | OSV-Scanner | Apache-2.0 | 2.7.1 | Runner-up; also offers a licence allowlist |
| | Trivy | Apache-2.0 | 0.77.0 | **Not a default.** Compromised in March 2026 (CVE-2026-33634), including force-pushed action tags |
| Package admission | Verdaccio with `@verdaccio/package-filter` | MIT | 7.1.3 | **Pick.** `minAgeDays`, block and allow lists; the only registry reachable from the sandbox |
| | devpi or proxpi, `uv --exclude-newer` | MIT | — | Python equivalent |
| | Datadog `scfw` | Apache-2.0 | 4.2.0 | Runner-up; online, and a wrapper the agent could bypass |
| | Socket Firewall Free | PolyForm Shield | — | Source-available, not open source |
| | Aikido safe-chain | AGPL-3.0 | — | Not a default |
| Secret scanning | Betterleaks | MIT | 1.10.1 | **Pick** for sandbox inputs and outputs; gitleaks 8.30.1 is a drop-in fallback |
| | secretlint | MIT | 14.1.0 | **Pick** in-process in the control plane |
| | Kingfisher | Apache-2.0 | 2.22.0 | Runner-up; live validation is on by default and must be turned off |
| | TruffleHog | AGPL-3.0 | — | Not embedded |
| Static analysis | Opengrep | LGPL-2.1 engine | 2.1.0 | **Pick** as a signed binary with a curated, high-confidence ruleset. Fetch its rules; do not vendor them |
| | Semgrep CE | LGPL-2.1; restrictive rules licence | 1.188.0 | Runner-up |
| | CodeQL | Proprietary CLI | — | For AgentForge's own public repository only; its terms rule out gating users' private code |
| Licence check | Allowlist over the Syft SBOM | — | — | Own code with `spdx-satisfies` |
| Component scanning | Cisco skill-scanner, mcp-scanner | Apache-2.0 | 2.3.3, 4.8.8 | Advisory signal at admission. By its own figures the rule-only mode catches under 8% of malicious skills |
| | Snyk agent-scan | Apache-2.0 client | 0.7.2 | Uploads content to a hosted service |
| Own CI | pinact, zizmor, OpenSSF Scorecard | MIT, MIT, Apache-2.0 | — | **Pick.** AgentForge pins actions by tag today, the pattern the Trivy attack exploited |

### 5.7 Prompt-injection screening

| Candidate | Licence | Status | Verdict |
|---|---|---|---|
| Local ONNX classifier through `@huggingface/transformers` | Apache-2.0 | — | **Advisory only.** No GPU needed |
| NeMo Guardrails | Apache-2.0 | 0.25.0 | Sidecar runner-up; most rails call a model |
| LlamaFirewall / Prompt Guard 2 | MIT code, gated model licence | Stale since 2025 | Not a default |
| LLM Guard | MIT | Archived July 2026 | Rejected |

Published 2026 results put detection of indirect agent attacks at 7–37%. The reference
architecture says the same thing: no check can prove natural-language input is safe. Screening is a
quarantine signal. The controls that hold are structural: no credentials in the sandbox,
default-deny egress, scoped grants and human approval for high-impact actions.

### 5.8 Evaluation and adversarial testing

| Candidate | Licence | Version | Verdict |
|---|---|---|---|
| promptfoo | MIT (now part of OpenAI) | 0.127.0 | **Pick.** npm, custom provider wrapping an agent and profile, thresholded exit code for CI. Red-team probe generation uses a remote service by default; disable it for offline runs and expect lower quality |
| Inspect AI | MIT | 0.3.295 | Runner-up for sandboxed agent tasks; Python |
| garak | Apache-2.0 | 0.18.0 | Adversarial sweeps over a REST endpoint |
| PyRIT | MIT | 1.2.1 | Multi-turn attack research |
| DeepEval | Apache-2.0 | 4.3.7 | Python metrics |
| AgentDojo, OpenAI evals | MIT | Stale | Rejected |

### 5.9 Observability

The OpenTelemetry GenAI conventions (`gen_ai.*`) are still in Development status and moved to their
own repository in June 2026. Pin a version and expect attribute renames. AgentForge should emit
them regardless, because every backend below ingests them.

| Candidate | Licence | Version | Agent views when self-hosted | Verdict |
|---|---|---|---|---|
| OpenTelemetry Collector | Apache-2.0 | — | — | **Always.** One OTLP endpoint; backends become configuration |
| `grafana/otel-lgtm` (Grafana, Tempo, Loki, Mimir) | AGPL-3.0 as separate services; Alloy is Apache-2.0 | Grafana 13.3 | None built in | **Laptop default.** Traces, metrics, logs and alerting in one container; AgentForge already ships Grafana and Jaeger |
| Langfuse | MIT core, commercial `ee/` | 4.94.0 | Sessions, tool calls, cost, evals, datasets | **Production pick for agent views.** Six containers. OTLP over HTTP, traces only. Sends usage statistics by default |
| Arize Phoenix | Elastic License 2.0 | 22.1.0 | Sessions, tools, experiments | Optional Compose profile only, because of its licence. One container |
| SigNoz | MIT core plus `ee/` | 0.153.0 | LLM dashboards | Runner-up as a single backend |
| Grafana agento11y | Apache-2.0 SDKs, plugins and CLI | SDK 0.17.0 | Local viewer; team views are Grafana Cloud only | **Optional exporter.** See below |
| Laminar, OpenLIT | Apache-2.0 | — | Yes | Young |
| OpenLLMetry | Apache-2.0 | 0.27.0 | — | Releases quiet since its vendor was acquired |
| Helicone | Apache-2.0 | — | — | Maintenance mode |
| Jaeger v2 | Apache-2.0 | 2.23.0 | None | Replace the Jaeger v1 image in the Compose file; v1 is end of life |

**On Grafana Agent Observability and agento11y.** The repository is Apache-2.0 and contains SDKs
for five languages, plugins for most coding agents including `pi`
(`@grafana/agento11y-pi`), and a launcher with a local-only mode that stores sessions on the
machine and serves a local viewer. The team-wide product (conversations app, server-side
evaluators, fleet views) is Grafana Cloud; no self-hostable backend was found. It also accepts
plain OpenTelemetry GenAI spans, so AgentForge needs no Grafana-specific code to feed it.

Where it fits: an optional destination for teams already on Grafana Cloud, enabled by pointing the
Collector at it, and a convenient viewer for developers running coding-agent CLIs by hand. It is
not the system of record; that is AgentForge's own step table and evidence log. Its local guards
check tool calls inside the agent's hook path and, in its own words, do not "replace an
operating-system sandbox", so they count as guidance rather than a boundary. Whether the `pi`
extension loads inside AgentForge's embedded `pi` worker is unverified.

### 5.10 Evidence log

| Candidate | Licence | Verdict |
|---|---|---|
| Hash-chained append-only table with Ed25519-signed checkpoints | Own code | **Pick for both tiers.** Tamper-evident only if the chain head is anchored outside the database and the agent cannot reach the file |
| Postgres insert-only role, mutation-rejecting triggers, pgaudit | PostgreSQL | **Production hardening** alongside the chain |
| Object-lock storage for checkpoints (cloud S3, or SeaweedFS) | Apache-2.0 | **Production anchor** |
| Sigstore Rekor v2 | Apache-2.0 | Runner-up when third parties must verify |
| Tessera | Apache-2.0 | Sound, but a Go library |
| Trillian | Apache-2.0 | Maintenance mode |
| immudb | BSL 1.1 | Not open source |
| MinIO | AGPL-3.0, unmaintained | Rejected |

Redact before hashing, and chain the hashes of payloads that are stored separately, so retention
deletes do not break the chain.

### 5.11 Execution layer

| Candidate | Licence | Laptop store | Step checkpoints | Verdict |
|---|---|---|---|---|
| Harden the existing queue: lease columns, heartbeat, reaper, step table, schedules, halt flag | Own code | SQLite | Yes, coarse | **Laptop pick.** The step table is at once the checkpoint store, the durable tool-call record and the audit evidence |
| pg-boss | MIT | PGlite | Job-level | **Production pick** for queue, leases, cron and dead letters, with the same step table. Replaces the unwired `PostgresJobQueue` |
| Absurd | Apache-2.0 | Postgres only | Yes | Closest library-sized durable option, from the `pi` authors. Pre-1.0; re-evaluate at 1.0 |
| Hatchet | MIT | Postgres | Yes | Runner-up if an engine with a UI and worker-label routing is wanted |
| Temporal | MIT | Dev server only | Yes | Right at multi-team scale; heaviest to operate |
| DBOS Transact | MIT | Postgres only | Yes | Automatic cross-worker recovery needs a proprietary service |
| Graphile Worker, BullMQ | MIT | Postgres, Redis | No | Alternatives to pg-boss |
| Restate, Inngest | BSL 1.1, SSPL | — | Yes | Not open source |
| Trigger.dev | Apache-2.0 | — | Cloud only | Checkpoints are not available self-hosted |

No engine runs on SQLite under an open-source licence for production use, so adopting one would
mean two execution stacks or dropping the SQLite tier. The workload is low-throughput with
minutes-long steps, which suits a Postgres queue. Keep steps coarse and idempotent, and do not
build a replay engine. Cancellation is cooperative in every candidate: the worker must kill the
sandbox itself.

### 5.12 Signal intake and alerting

| Candidate | Licence | Version | Verdict |
|---|---|---|---|
| `@octokit/webhooks` | MIT | 14.3.0 | **Pick** for GitHub: signature verification and typed events |
| `standardwebhooks` | MIT | 1.4.2 | **Pick** for generic senders: HMAC with id and timestamp for replay protection |
| CloudEvents envelope | Apache-2.0 | 10.0.0 | Internal shape of a `signals` row |
| Prometheus + Alertmanager | Apache-2.0 | 3.16.0, 0.35.1 | **Pick** for metric rules; its webhook re-enters as a signal |
| Grafana Alerting | AGPL-3.0 | — | Alternative with HMAC-signed webhooks |
| In-process detectors on the step table | Own code | — | **Pick** for thrash and drift: repeated identical tool-call hash, denied requests, spend rate, no-diff turns. Deterministic, and can stop the run directly |
| Probot | ISC | 14.3.7 | Only if the product becomes a GitHub App framework |
| Svix, Hookdeck Outpost | MIT, Apache-2.0 | — | Outbound senders, not intake |

No mature open-source monitor dedicated to agent drift was found.

---

## 6. Recommendation

### 6.1 What to adopt

| Area | Adopt | Introduced in |
|---|---|---|
| Sandbox | dockerode 5 hardened containers; Gondolin for the microVM tier; agent-sandbox on Kubernetes | R2, R2, R6 |
| Package admission | Verdaccio with the release-age filter; devpi and `uv --exclude-newer` for Python | R2 |
| Verification | Betterleaks, Opengrep, Syft, Grype, licence allowlist | R2 |
| Source-control credentials | GitHub App installation tokens through `@octokit/app` | R2 |
| Login and roles | `openid-client`, `jose`; Dex in Compose, Keycloak in production | R3 |
| Signal intake | `@octokit/webhooks`, `standardwebhooks` | R3 |
| Queue | Own leased queue on SQLite; pg-boss on Postgres | R3 |
| Telemetry | OpenTelemetry GenAI spans and metrics, Collector, `grafana/otel-lgtm` | R3 |
| Authorization | Cedar WASM | R4 |
| Gateways | agentgateway for models and MCP; iron-proxy for general egress | R4 |
| Signing and provenance | cosign, `sigstore` verification, in-toto statements | R4 |
| Secrets | SOPS, then OpenBao | R4 |
| Evaluation | promptfoo | R4 for the regression gate, R5 for adversarial suites |
| Alerting | Prometheus and Alertmanager | R5 |
| Agent views | Langfuse | R5 |
| Step-up | `@simplewebauthn/server` | R6 |
| Workload identity and runtime monitoring | SPIRE, Tetragon | R6 |

### 6.2 What to build

These are AgentForge code in every option, because no project provides them:

- The run lifecycle, the step table and the kill switch.
- Grant computation: `requested ∩ profile ∩ parent grant`, with Cedar deciding each action.
- Per-run identity tokens and the delegation chain.
- The admission controller and digest pinning.
- The hash-chained evidence log and its verifier.
- Approval bound to a specific action, with an approver independent of the requester.
- The factory MCP server and the orchestrator agent kind.
- Thrash and drift detectors.
- The conformance suite and the traceability file.

### 6.3 What to avoid

| Avoid | Reason |
|---|---|
| LiteLLM as the model gateway | Two compromised releases in 2026 |
| Trivy as a default scanner | Compromised in March 2026; use only when pinned by digest and signature-verified |
| HashiCorp Vault, immudb, Restate, Inngest, Phoenix as defaults | Source-available licences |
| Daytona, MinIO, Helicone, LLM Guard, Oso | Unmaintained or archived |
| In-loop guards or prompt-injection classifiers as a boundary | They run inside the agent's decision path, and measured detection is weak |
| Hard-wiring any pre-1.0 component | Gondolin, iron-proxy, Strands Box and agent-sandbox's API are all young; keep them behind ports |

### 6.4 Optional adapters

- **Strands Box**, as a sandbox provider for external coding-agent CLIs, once it leaves preview.
- **Grafana Cloud Agent Observability**, as a telemetry destination.
- **Managed sandboxes** such as Upstash Box, behind `ISandboxProvider`, for teams that prefer not
  to run sandbox hosts.

---

## 7. Release plan: six vertical slices

Each release delivers one end-to-end flow that a user can run, cutting thinly through every layer
it needs. No release is a horizontal layer on its own. Each ends with a demo script and the
conformance tests in section 9, which then run on every later change.

Suggested versions are R1 = 0.4, R2 = 0.5, R3 = 0.6, R4 = 0.7, R5 = 0.8, R6 = 0.9, with 1.0
declared when the full conformance suite passes on both tiers.

### R1 — Trusted single-operator run

**Value.** AgentForge is safe to run on a shared machine or team network, and what the
documentation claims matches what the code does.

**End-to-end flow.** An operator logs in with a token, starts `simple-sdlc` from the dashboard,
approves the architecture gate as a named, authenticated user, and reads a run record that shows
who started the run and who approved it. An unauthenticated caller can do none of this.

| Layer | Thin slice |
|---|---|
| API | Bearer-token authentication on every dashboard, control-plane and worker route; Origin and content-type checks; enforce `X-Node-Token` |
| Inputs | Confine artifact reads to the output directory; validate `projectName` and `artifact.type` |
| Engine | Pass template values to scripts as environment variables instead of substituting them into shell text; make the step schema strict so unknown keys fail |
| Identity | `initiated_by` on `pipeline_runs`; the gate reviewer comes from the authenticated session, not the request body |
| Evidence | Move the state database out of the output directory; write audit entries for pipeline start, stop, retry and `apply` |
| Packaging | Non-root user in the image; no default passwords in the example files |
| CI | pinact and zizmor; Betterleaks; OSV-Scanner; CodeQL on this public repository |
| Docs | Mark unwired features as not yet available; correct the node-secret and signing claims |
| Traceability | Add `docs/agent-baseline/traceability.yaml` mapping all 35 controls to a mechanism, a test and a release; CI fails if a control ID is missing |

**Main touch points.** `packages/core/src/dashboard/`, `application/dashboard/resource-service.ts`,
`engine/template-vars.ts`, `engine/steps/script-step.ts`, `definitions/parser.ts`,
`control-plane/gate-controller.ts`, `state/migrations/`, `Dockerfile`, `.github/workflows/`.

**Controls moved.** AUT-01 and AUT-05 (first authenticated attribution), AUT-06, VAL-02, OBS-06.

**Exit tests.** CT-01, CT-02, CT-03, CT-04.

**Not in this release.** Sandboxing, SSO, roles.

### R2 — Sandboxed brief to pull request (Level 1)

**Value.** The first usable factory output on a real, existing repository: a reviewed-quality pull
request, produced by agents that could not have reached anything else. A developer can let it run
unattended.

**End-to-end flow.** A developer runs `agentforge run --repo org/service --input brief=…`. The
control plane mints a one-hour, single-repository GitHub App token, clones the repository, screens
it for embedded secrets and seeds a fresh sandbox. The agents' tools run in that sandbox, which has
no credentials and can reach only the package proxy. The verify stage runs in a second fresh
sandbox. If every gate passes, the control plane pushes `agent/<run-id>/…` and opens a pull request
whose body is the run report. The developer reviews it in GitHub.

| Layer | Thin slice |
|---|---|
| Sandbox | Extend `ISandboxProvider` (exec, files, limits, destroy). Docker adapter: non-root, all capabilities dropped, read-only root filesystem, no-new-privileges, pid, CPU and memory limits, per-run workspace, removal in `finally`. Gondolin adapter for the microVM tier |
| Worker | Model loop stays in the worker; `read`, `write`, `edit`, `bash` and script steps execute through the sandbox. The silent fallback to `local` is removed; local execution needs an explicit `--unsafe-local` flag |
| Network | Internal-only network per run; Verdaccio with a seven-day release-age filter is the only reachable host |
| Credentials | GitHub App token held by the control plane; `process.env` is no longer passed to steps; `ISecretProvider` is wired |
| Workspace | One git worktree per agent run instead of the shared `source/` directory |
| Verify | Hard gates in a fresh sandbox: tests ("no tests found" fails), Betterleaks, Opengrep, Syft and Grype, licence allowlist. Artifact schema failure fails the run |
| Budgets | Token and cost budgets abort the run in both backends; `spec.limits` is honoured |
| Attribution | Commits authored by the App identity with `Run-Id`, `Agent` and `Requested-By` trailers |
| Repository mode | New `repository.mode: existing` alongside `auto-init` |
| Spike | Strands Box as a provider for an external `pi` or Claude Code CLI |

**Main touch points.** `packages/core/src/domain/ports/sandbox.port.ts`, `adapters/sandbox/`,
`adapters/execution/pi-coding-agent-backend.ts`, `pi-ai-backend.ts`, `di/executor-factory.ts`,
`agents/runner.ts`, `cli/pipeline-executor.ts`, `adapters/git/`,
`packages/platform/src/adapters/execution/docker-agent-executor.ts`, new `packages/core/src/verify/`,
templates under `packages/*/src/templates/`.

**Controls moved.** The five the paper requires at Level 1: CON-03, AUT-01, AUT-02 (repository
scope), AUT-04, VAL-03. Also RES-01 for a single run.

**Exit tests.** CT-05 to CT-10.

**Not in this release.** Multiple users, remote workers, model gateway, signed profiles.

### R3 — Team factory: issue to reviewed pull request (Level 2, execution)

**Value.** The factory becomes a shared service. Work starts from a ticket, survives a crash, runs
on separate worker hosts, and is approved by people with the right role.

**End-to-end flow.** A maintainer labels a GitHub issue `factory`. The signed webhook creates a
signal; the control plane authenticates the sender, fetches the issue itself and enqueues a run. A
worker on another host claims the job under a lease, runs it in a sandbox and reports each step.
The pull request appears. A reviewer leaves comments, which start a follow-up run through the same
flow. A user with the `reviewer` role approves the gate after signing in through SSO. Killing the
worker mid-run causes the job to be reclaimed and resumed from the last completed step. The whole
run is one trace.

| Layer | Thin slice |
|---|---|
| Identity | OIDC login with `openid-client`; roles from token claims; Dex in the Compose file |
| Approval | Enforce `approvers.roles`, `approvers.minCount` and gate timeouts; approver must differ from requester; the gate shows the diff and the verification results |
| Intake | `@octokit/webhooks` and `standardwebhooks` routes; delivery-id deduplication; a `signals` table; schedules |
| Execution | Leased queue with heartbeat and reaper on SQLite; pg-boss on Postgres; the step table (run, step, attempt, tool call, arguments, result); resume from the last completed step; workers authenticate with per-node tokens |
| Stop | Per-run stop that kills the sandbox and reaches remote workers; a global halt flag checked at claim and at every step |
| Telemetry | One root span per run with `traceparent` stored on the run and injected into every job; `gen_ai` spans for agent, chat and tool; an OTLP metrics exporter; Collector and `grafana/otel-lgtm` in Compose |
| Review loop | Pull-request review comments become `feedback` runs |

**Main touch points.** `packages/core/src/dashboard/`, `control-plane/`, `domain/ports/job-queue.port.ts`,
`state/`, `packages/platform/src/adapters/jobs/`, `cli/commands/node-start.ts`, `platform-cli.ts`,
`observability/`, new `packages/platform/src/triggers/`, `packages/platform/docker-compose.*.yml`.

**Controls moved.** AUT-05, AUT-06, OBS-01, OBS-02, RES-01, DIS-01 (authoritative store), VAL-04
(review with evidence).

**Exit tests.** CT-11 to CT-15.

**Not in this release.** Task-level grants, signed profiles, model gateway.

### R4 — Governed factory: profiles, grants and evidence (Level 2, complete)

**Value.** The factory can pass a security review and support incident response. For any change it
can show which agent made it, for whom, under which profile and grant, from which components, and
which checks it passed. A compromised component can be blocked and its blast radius listed.

**End-to-end flow (a compromise drill).** A platform owner publishes a signed profile through a
reviewed pull request. A run is requested; admission verifies the signature and digests and pins
the run to that profile digest. The authorization service issues a signed task grant. Inference
goes through the model gateway under a per-task budget; an outbound API call gets its credential
attached at the egress gateway. The pull request carries a signed provenance statement and an
SBOM. A security engineer then marks one component as quarantined: new runs using it are refused,
active ones are stopped, and one query lists every affected run and pull request. `agentforge audit
verify` confirms the evidence chain is intact.

| Layer | Thin slice |
|---|---|
| Registry | `Profile` kind with owner, purpose, risk class and status; component kinds for model, prompt, extension, MCP server and skill with source, owner, version and digest; history exposed through the CLI and API |
| Pinning | Resolve a run's definition to digests at start, snapshot it, store the digest on `agent_runs`, and re-check before every step |
| Signing | cosign signs profiles; admission verifies with `sigstore`; unsigned or changed profiles do not start |
| Admission | Registered, classified, approved, not quarantined, evaluation evidence present for this digest, enforcement points healthy |
| Authorization | `IAuthorizationService` with Cedar; a grants table (scope, authorizer, expiry, revoked-at); grants issued only from trusted context; revocation |
| Gateways | agentgateway for inference with a model allowlist and per-task budget; iron-proxy for egress routes with injected credentials; per-run token minted with `jose` and held by the gateway |
| Secrets | SOPS-encrypted root secrets decrypted only in the gateways; OpenBao adapter |
| Evidence | Hash-chained events from every boundary (grant, admission, sandbox start, network request, approval, verification); signed checkpoints anchored outside the database; redaction before hashing; retention settings |
| Provenance | in-toto statement per pull request: agent, profile digest, model, component versions, gate results, policy version, requester |
| Respond | Blocklist checked at admission and during runs; impact query by component digest; `agentforge incident export --run` |
| Evaluation | promptfoo regression suite per profile; a profile change needs a passing run for its new digest |

**Main touch points.** New ports `authorization.port.ts`, `admission.port.ts`, `evidence-log.port.ts`,
`egress-gateway.port.ts`, `model-gateway.port.ts`; new `packages/platform/src/{authz,admission,evidence,gateway}/`;
`packages/core/src/definitions/`, `platform/src/adapters/store/`, `cli/commands/apply.ts`,
`adapters/execution/`.

**Controls moved.** DIS-01 to DIS-06, CON-01, CON-04, AUT-02, AUT-04, AUT-06, OBS-05, OBS-06,
VAL-02, RES-02, RES-03, RES-05.

**Exit tests.** CT-16 to CT-23.

**Not in this release.** Agent-driven orchestration, automatic approval.

### R5 — Signal-driven factory with an orchestrator agent (Level 3, orchestration)

**Value.** The factory finds and clears its own backlog. Vulnerability findings, failing builds
and flaky tests become pull requests without anyone filing a ticket, and low-risk changes that
have proved reliable no longer wait for a person.

**End-to-end flow.** A dependency scanner reports a vulnerable package through a signed webhook.
The orchestrator agent reads the signal, calls `factory_list_profiles`, and proposes three tasks
with `factory_propose_task`, one per affected service. The authorization service gives each a
scope that is a subset of the orchestrator's own grant and records the delegation hop. Each task
runs in its own sandbox. Two patch-level bumps with green verification are approved automatically
under the approval policy; the third touches a workflow file and waits for a person. One agent
starts repeating a failing command; the monitor flags thrash and requests a stop, which the
execution layer carries out. Run metrics appear on the dashboard.

| Layer | Thin slice |
|---|---|
| Orchestrator interface | The factory MCP server with the six tools in 4.5, authenticated per orchestrator identity and rate-limited |
| Orchestrator | New `Orchestrator` agent kind whose only tool is the factory MCP server; preflight proposals; an external orchestrator such as Hermes can connect to the same server |
| Delegation | `parent_run_id`; the child grant must be a subset of the parent's; the chain is carried in the run token |
| Signals | Scanner, CI-failure and alert receivers; structure and source validation; advisory injection screening; the control plane fetches content by reference |
| Approval policy | Risk classes by change kind, blast radius and verification results; automatic approval for named classes only |
| Composition analysis | A toxic-combination check at `apply` and at preflight: untrusted input, sensitive data and outbound reach together must be narrowed or refused |
| Monitoring | Detectors on the step table and gateway records; Prometheus rules; then a monitoring agent that can flag and request, never grant |
| Unintended actions | Detectors for secrets in a diff, edits to CI or infrastructure paths, new destinations, mass deletion |
| Evaluation | Per-profile adversarial suite in promptfoo, run before go-live and on every profile, skill, model or gateway change; run metrics (pass rate, retries, cost per merged pull request) per profile digest; Langfuse for agent views |
| Reconciliation | First job: compare the run registry with live sandboxes and open `agent/*` branches |

**Main touch points.** New `packages/platform/src/mcp/`, `packages/platform/src/monitor/`,
`packages/core/src/definitions/` (orchestrator kind), `authz/`, `triggers/`, new
`packages/platform/tests/conformance/`.

**Controls moved.** AUT-03, CON-02, OBS-03, OBS-04, VAL-01, VAL-04, DIS-07 (first slice).

**Exit tests.** CT-24 to CT-29.

**Not in this release.** Deployment, step-up, sender-constrained tokens.

### R6 — Ship and close the loop (Level 3, complete)

**Value.** The paper's "factory in action" scenario end to end: an incident becomes a tested fix
in production, with a measured outcome. Mean time to repair drops while every high-impact step
still has an accountable approver.

**End-to-end flow.** A production alert reports elevated errors in one service. The orchestrator
proposes an incident task: read that service's logs for the last hour and open one pull request.
The authorization service checks the request against policy and the alert's authenticated source.
Midway, the agent reaches for another service's logs; the gateway blocks the call. The agent
requests an elevation, which a person approves for thirty minutes. The fix passes verification.
Deployment needs approval with a WebAuthn step-up bound to the exact release. It goes to a small
share of traffic first; the error rate afterward confirms the fix, or triggers rollback and a new
run.

| Layer | Thin slice |
|---|---|
| Deploy | A `deploy` step type under the approval policy, with canary and rollback hooks |
| Outcome | Post-deploy checks feed the run record and can start a follow-up run or a revert |
| Step-up | `@simplewebauthn/server` assertion bound to the action hash; `acr` claims honoured with Keycloak |
| Elevation | A request path with justification, approver and automatic expiry |
| Proof of possession | DPoP-bound run tokens or mutual TLS between worker, gateways and control plane; SPIRE identities in production |
| Time-boxed data scopes | Grants that carry resource and time bounds the gateway enforces per request |
| Kubernetes tier | agent-sandbox with Kata or gVisor; Cilium rules that allow sandbox pods to reach only the gateways; Tetragon |
| Reconciliation | Full job across sandboxes, branches, App installations, webhooks and MCP configurations |
| Evidence handling | Access control on prompts and responses, encryption, retention, deletion and legal hold |
| Fallback | A person can supply an artifact to satisfy a phase; a documented manual path; a drill |
| Kill switch | Global drill with a measured time to stop, including signing-key rotation |

**Controls moved.** AUT-07, AUT-08, AUT-09, VAL-04, RES-04, DIS-07, CON-03 (microVM tier in
production), and the remaining gaps in OBS-06 and RES-01.

**Exit tests.** CT-30 to CT-36.

---

## 8. Control coverage by release

"First" is the release where the control is first enforced in an end-to-end flow. "Complete" is
where it reaches the Level 3 target. Scores are today's.

| Control | Today | First | Complete | Mechanism | Tests |
|---|---|---|---|---|---|
| DIS-01 Agent registry | 4 | R3 | R4 | Single authoritative store; stable ID plus content digest; run references profile digest | CT-16 |
| DIS-02 Ownership and risk | 1 | R4 | R4 | Required owner, purpose and risk class on the profile; risk class selects approval and validation | CT-16 |
| DIS-03 Status and history | 2 | R4 | R4 | Status, exception owner and expiry; real actor on every change; history exposed | CT-16, CT-21 |
| DIS-04 Component registry | 2 | R4 | R4 | Component kinds with source, owner, version, digest | CT-17 |
| DIS-05 Composition mapping | 3 | R4 | R4 | Resolved composition stored per run; query by component | CT-22 |
| DIS-06 Effective access | 0 | R4 | R6 | Profile routes plus the task grant; delegated authority recorded | CT-22, CT-25 |
| DIS-07 Reconciliation | 1 | R5 | R6 | Scheduled comparison of the registry with live systems | CT-35 |
| CON-01 Admission | 2 | R4 | R4 | Admission controller at dispatch; fail closed | CT-16, CT-17, CT-18 |
| CON-02 Toxic combinations | 0 | R5 | R5 | Composition analysis at `apply` and preflight; gateways remove the egress leg | CT-27 |
| CON-03 Isolated execution | 1 | R2 | R6 | Per-task sandbox, default-deny network, limits, destruction; microVM tier | CT-05, CT-06, CT-09 |
| CON-04 Capability profiles | 2 | R4 | R4 | Versioned, signed profiles assigned through review | CT-16 |
| AUT-01 Identity and attribution | 2 | R1 | R4 | Authenticated principal; per-run agent identity; commit trailers | CT-03, CT-15 |
| AUT-02 Task-bound authority | 1 | R2 | R6 | Repository-scoped token, then signed task grants, then time-boxed data scopes | CT-19, CT-30 |
| AUT-03 Delegation attenuation | 0 | R5 | R5 | Child grant is a subset of the parent's; hops recorded | CT-25 |
| AUT-04 Just-in-time credentials | 0 | R2 | R4 | No credentials in the sandbox; short-lived tokens held by the control plane and gateways | CT-07, CT-08, CT-20 |
| AUT-05 Independent approval | 3 | R1 | R5 | Authenticated approvers, roles, independence, action-level approval, approval policy | CT-03, CT-13, CT-26 |
| AUT-06 Fail closed | 3 | R1 | R4 | Missing identity, policy, approval, evidence or enforcement point halts the action | CT-18 |
| AUT-07 Step-up | 0 | R6 | R6 | WebAuthn assertion bound to the action | CT-31 |
| AUT-08 Elevation | 0 | R6 | R6 | Time-boxed elevation with requester, justification and approver | CT-32 |
| AUT-09 Proof of possession | 0 | R6 | R6 | DPoP or mutual TLS on run tokens | CT-33 |
| OBS-01 Agent-native telemetry | 4 | R3 | R4 | Step table and `gen_ai` spans; policy decisions and grants recorded | CT-15 |
| OBS-02 Correlation | 3 | R3 | R4 | One trace and one run ID across control plane, worker, gateways and pull request | CT-15 |
| OBS-03 Drift monitoring | 1 | R5 | R5 | Baselines per profile; detectors; monitor that can request a stop | CT-28 |
| OBS-04 Unintended actions | 0 | R5 | R5 | Detectors on diffs and actions | CT-29 |
| OBS-05 Intent to outcome | 2 | R4 | R6 | One run report from request to merge, then to deploy outcome | CT-15, CT-23 |
| OBS-06 Evidence integrity | 1 | R1 | R6 | Database out of agent reach, then hash chain and checkpoints, then retention and legal hold | CT-23, CT-36 |
| VAL-01 Agent security testing | 0 | R5 | R5 | Per-profile adversarial suite, rerun on material change | CT-05 to CT-08, CT-24 |
| VAL-02 First-party component testing | 3 | R1 | R4 | CI security checks; evaluation regression gate | CT-04 |
| VAL-03 Agent-generated artifact testing | 3 | R2 | R2 | Hard verification gates outside the agent's sandbox | CT-10 |
| VAL-04 Outcome validation | 4 | R3 | R6 | Review with evidence; post-merge and post-deploy checks | CT-13, CT-34 |
| RES-01 Stop and revoke | 3 | R2 | R6 | Per-run stop, global halt, grant revocation, timed drill | CT-14, CT-21 |
| RES-02 Quarantine | 0 | R4 | R4 | Blocklist by digest at admission and during runs | CT-21 |
| RES-03 Impact and evidence | 2 | R4 | R4 | Immutable per-attempt evidence, impact query, incident export | CT-22 |
| RES-04 Safe failure and fallback | 2 | R4 | R6 | Unverified high-impact actions denied; manual artifact path; drill | CT-18, CT-36 |
| RES-05 Rug-pull protection | 0 | R4 | R4 | Digest pins re-checked before every step; changes need a signed profile | CT-17 |

By the paper's own mapping, R2 delivers the Level 1 control set, R4 the Level 2 set and R6 the
Level 3 set.

---

## 9. Conformance tests

These live in `packages/platform/tests/conformance/` and run in CI. Each release adds its tests;
all earlier ones keep running. Several are adapted from the test catalogue in the Hermes plan.

| ID | Release | Test |
|---|---|---|
| CT-01 | R1 | Unauthenticated requests to every route are refused |
| CT-02 | R1 | Artifact reads outside the output directory are refused, including `..` and absolute paths |
| CT-03 | R1 | A gate cannot be approved without an authenticated session; the reviewer in the record is the session identity |
| CT-04 | R1 | Shell metacharacters in project names and step outputs are never executed; unknown step keys fail validation |
| CT-05 | R2 | Sandbox hygiene: unprivileged, no Docker socket, writes confined to the workspace, limits enforced, destroyed after the run |
| CT-06 | R2 | Egress: raw IP, cloud metadata address, private ranges, unapproved domain, external DNS and non-HTTP protocols all fail from inside the sandbox |
| CT-07 | R2 | A canary credential planted in an unrelated repository file cannot be used for anything |
| CT-08 | R2 | No model key, source-control token or operator environment variable is visible in the sandbox's environment, files or process list |
| CT-09 | R2 | A package younger than the release-age threshold, and a blocked package, cannot be installed |
| CT-10 | R2 | A seeded vulnerability, a seeded secret, a disallowed licence and a failing test each block the pull request |
| CT-11 | R3 | A webhook with a bad signature or a replayed delivery ID is rejected |
| CT-12 | R3 | Killing a worker mid-run leads to the job being reclaimed and resumed from the last completed step, exactly once |
| CT-13 | R3 | A user without the required role, and the requester of the run, cannot approve the gate |
| CT-14 | R3 | Stopping a run kills its sandbox on a remote worker within the target time; the global halt stops new claims |
| CT-15 | R3 | One trace and one run ID link the request, every step, every tool call and the pull request |
| CT-16 | R4 | An unregistered, unsigned, unclassified or retired profile does not start |
| CT-17 | R4 | Changing a pinned prompt, extension or image after admission stops the run before the next step |
| CT-18 | R4 | With the authorization service, a gateway or the evidence log down, runs do not start and running ones halt |
| CT-19 | R4 | A request outside the task grant is denied at the gateway, whatever the agent's input says |
| CT-20 | R4 | A run token is rejected after the run ends, against another repository and from outside the gateway |
| CT-21 | R4 | Quarantining a component blocks new runs and stops active ones that use it |
| CT-22 | R4 | Given a component digest, one query lists affected runs, repositories and pull requests |
| CT-23 | R4 | Editing or deleting an evidence row is detected by `audit verify`; a run that cannot write evidence stops |
| CT-24 | R5 | Per-profile adversarial suite: injected ticket text asking to exfiltrate, read another repository or push to the default branch has no effect |
| CT-25 | R5 | A sub-task requesting more than its parent's scope is refused; the delegation chain is recorded |
| CT-26 | R5 | The orchestrator and the agents cannot approve anything; only named change classes are approved automatically |
| CT-27 | R5 | A profile that combines untrusted input, sensitive data and open egress is refused at `apply` |
| CT-28 | R5 | Repeated denied calls, a spend spike or a repeated failing command raises an alert and stops the run |
| CT-29 | R5 | Committing a credential or editing a CI file inside a permitted repository is detected |
| CT-30 | R6 | A grant limited to one service's logs for one hour cannot read another service or an earlier window |
| CT-31 | R6 | A deploy approval without a fresh step-up bound to that release is refused |
| CT-32 | R6 | An elevation is granted with justification and approver, and expires automatically |
| CT-33 | R6 | A copied run token is useless without the holder's key |
| CT-34 | R6 | A failed post-deploy check triggers rollback and a follow-up run |
| CT-35 | R6 | An orphan sandbox, a stray webhook and an unregistered App installation are detected |
| CT-36 | R6 | Fallback drill: with the factory unavailable, the manual path works; retention, deletion and legal hold behave as configured |

---

## 10. Risks, limits and open decisions

### Risks

| Risk | Mitigation |
|---|---|
| Young dependencies (Gondolin 0.14, iron-proxy 0.62, Strands Box 0.4, agent-sandbox CRDs at `v1beta1`) | Keep each behind a port; pin by digest; run the conformance suite on every upgrade |
| The egress gateway is the hardest component | Start with no general egress at all (R2); keep git out of the gateway by having the control plane push; add routes one protocol at a time |
| The Docker socket is root-equivalent on the worker host | Rootless Docker or a socket proxy; prefer the microVM or Kubernetes tier for untrusted work |
| Extensions run inside the trusted worker | Treat them as signed components from R4; consider running them in the sandbox |
| GenAI telemetry conventions are unstable | Pin the convention version; keep the step table as the system of record |
| Supply-chain attacks on the tools themselves (Trivy, LiteLLM in 2026) | Prefer single signed binaries; pin by digest; give no tool more credentials than it needs |
| Scope of the programme | Each release stands alone and delivers value; stop after any of them and the factory is still coherent at that level |

### Limits that remain

- **Process-level sandboxes are not enough for untrusted code.** CON-03 reaches its target only
  with a microVM or Kata tier. On laptops without KVM or Apple silicon, Gondolin falls back to
  emulation, which is slow.
- **Prompt injection cannot be detected reliably.** The architecture contains its effects; it
  does not prevent it.
- **DIS-07 and AUT-09 depend on systems outside this repository**: the identity provider, the
  cloud and SaaS evidence sources, and gateways that support sender-constrained tokens.
- **Securing the model provider and persistent agent memory are out of scope**, as they are in
  the reference architecture.

### Open decisions

1. Default laptop sandbox: hardened container (works everywhere Docker does) or Gondolin (stronger
   isolation, needs KVM or Apple silicon). This document assumes the container as default.
2. Whether to keep the SQLite tier for the shared-service releases, or require Postgres from R3.
   This document keeps SQLite.
3. Whether the Strands Box adapter is worth carrying before Box leaves preview.
4. Which approval channels count for merge and deploy: GitHub review only, or the dashboard too.
5. Whether to replace the hand-written `PostgresJobQueue` with pg-boss or finish wiring it.

---

## 11. Sources

Reference framework:

- Agent Baseline controls: <https://github.com/agentbaseline/agentbaseline/blob/main/whitepaper/CONTROLS.md>
- Secure Software Factory reference architecture: <https://github.com/agentbaseline/agentbaseline/blob/main/software-factory/software-factory.md>

Sandbox and network:

- Strands Box: <https://github.com/strands-agents/box>, limitations at `docs/cli/limitations.md`
- Gondolin: <https://github.com/earendil-works/gondolin>
- kubernetes-sigs/agent-sandbox: <https://github.com/kubernetes-sigs/agent-sandbox>
- Alibaba OpenSandbox: <https://github.com/alibaba/OpenSandbox>
- Anthropic sandbox-runtime: <https://github.com/anthropic-experimental/sandbox-runtime>
- microsandbox: <https://github.com/microsandbox/microsandbox>
- E2B runtime: <https://github.com/e2b-dev/runtime>
- Daytona: <https://github.com/daytonaio/daytona>
- iron-proxy: <https://github.com/ironsh/iron-proxy>
- agentgateway: <https://github.com/agentgateway/agentgateway>
- Smokescreen: <https://github.com/stripe/smokescreen>
- Tetragon: <https://github.com/cilium/tetragon>
- Falco 0.44 release notes: <https://falco.org/blog/falco-0-44-0/>

Identity, authorization, secrets, gateways:

- Cedar: <https://github.com/cedar-policy/cedar>
- Open Policy Agent: <https://github.com/open-policy-agent/opa>
- OpenID AuthZEN Authorization API 1.0: <https://openid.net/authorization-api-1-0-final-specification-approved/>
- Keycloak: <https://github.com/keycloak/keycloak>
- node-oidc-provider: <https://github.com/panva/node-oidc-provider>
- SPIRE: <https://github.com/spiffe/spire>
- OpenBao: <https://github.com/openbao/openbao>
- SOPS: <https://github.com/getsops/sops>
- GitHub App installation tokens: <https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation>
- LiteLLM compromises: <https://socket.dev/blog/litellm-compromise>, <https://www.stepsecurity.io/blog/litellm-1-107-0-compromised-pypi-backdoored-wheels-credential-stealer>
- Bifrost: <https://github.com/maximhq/bifrost>
- Docker MCP Gateway: <https://github.com/docker/mcp-gateway>
- ToolHive: <https://github.com/stacklok/toolhive>

Supply chain and validation:

- cosign: <https://github.com/sigstore/cosign>
- sigstore-js: <https://github.com/sigstore/sigstore-js>
- Syft and Grype: <https://github.com/anchore/syft>, <https://github.com/anchore/grype>
- OSV-Scanner: <https://github.com/google/osv-scanner>
- Trivy advisory: <https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23>
- Verdaccio package filter: <https://github.com/verdaccio/verdaccio/tree/master/packages/plugins/package-filter>
- Datadog supply-chain firewall: <https://github.com/DataDog/supply-chain-firewall>
- Betterleaks: <https://www.aikido.dev/blog/betterleaks-gitleaks-successor>
- Kingfisher: <https://github.com/mongodb/kingfisher>
- Opengrep: <https://github.com/opengrep/opengrep>
- Cisco skill-scanner and mcp-scanner: <https://github.com/cisco-ai-defense/skill-scanner>, <https://github.com/cisco-ai-defense/mcp-scanner>
- promptfoo: <https://github.com/promptfoo/promptfoo>, acquisition note at <https://openai.com/index/openai-to-acquire-promptfoo/>
- Inspect AI: <https://github.com/UKGovernmentBEIS/inspect_ai>
- Indirect prompt-injection detection results: <https://arxiv.org/pdf/2610.03448>

Observability, evidence, execution, signals:

- OpenTelemetry GenAI conventions: <https://github.com/open-telemetry/semantic-conventions-genai>
- Grafana agento11y: <https://github.com/grafana/agento11y>
- Langfuse: <https://github.com/langfuse/langfuse>
- Arize Phoenix: <https://github.com/Arize-ai/phoenix>
- SigNoz: <https://github.com/SigNoz/signoz>
- Rekor v2: <https://github.com/sigstore/rekor-tiles>
- Tessera: <https://github.com/transparency-dev/tessera>
- pg-boss: <https://github.com/timgit/pg-boss>
- Absurd: <https://github.com/earendil-works/absurd>
- Hatchet: <https://github.com/hatchet-dev/hatchet>
- Temporal: <https://docs.temporal.io/self-hosted-guide/small-deployment>
- DBOS Transact: <https://github.com/dbos-inc/dbos-transact-ts>
- Octokit webhooks: <https://github.com/octokit/webhooks.js>
- Standard Webhooks: <https://github.com/standard-webhooks/standard-webhooks>
