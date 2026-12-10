# Durable AI Agents on Kubernetes

> **Coming from the Medium article or demo video?**
> Jump straight to the primary platform lab in **[`k8s-opencode/`](./k8s-opencode/)** (OpenCode v2 + K3s + Longhorn `ReadWriteOncePod` + Scale-to-Zero + HITL).

This repository hosts a reproducible Kubernetes platform lab for running **durable, scale-to-zero AI agents** with persistent workspaces, Human-in-the-Loop (HITL) hibernation at `0% CPU`, node failover, and event-driven API/Cron triggers — alongside an earlier comparative prototype built with a Durable Execution engine ([`durable-workflow/`](./durable-workflow/)).

![Durable AI Agents Kubernetes Control Plane UI](./k8s-opencode/assets/ui-control-plane.en.png)

---

## Primary Platform: Kubernetes Primitives + OpenCode v2 ([`k8s-opencode/`](./k8s-opencode/))

Run existing AI agent harnesses (**OpenCode v2**) inside isolated Kubernetes Pods backed by replicated **Longhorn `ReadWriteOncePod`** volumes (`SQLite WAL` + `/data/workspace`), scaling automatically between `0` and `1` replica and waking on prompts, `CronJob` schedules, or external webhooks.

### Start Here
- **Technical article:** [English (`article-k8s-eaia-plateform.en.md`)](./k8s-opencode/article-k8s-eaia-plateform.en.md) · [Français (`article-k8s-eaia-plateform.md`)](./k8s-opencode/article-k8s-eaia-plateform.md)
- **YAML, API & Triggers Reference (Online Docs):** [`k8s-opencode/agent-platform-lab/docs/YAML_REFERENCE.md`](./k8s-opencode/agent-platform-lab/docs/YAML_REFERENCE.md)
  - Full `kind: DurableAgent` schema & generated Kubernetes manifests (`ConfigMap`, `PVC`, `Deployment`, `ScaledObject`)
  - Control Plane REST API (`POST /api/agents/{name}/message`, `hitl`, `apply`, `stop`, `DELETE`)
  - Runnable trigger examples: [`CronJob` (`batch/v1`)](./k8s-opencode/agent-platform-lab/examples/triggers/cronjob-morning-sre.yaml) · [GitHub Actions](./k8s-opencode/agent-platform-lab/examples/triggers/github-actions-trigger.yaml) · [Alertmanager Webhook](./k8s-opencode/agent-platform-lab/examples/triggers/alertmanager-webhook.md)
- **Reproducible 2-Node K3s Lab:** [`k8s-opencode/agent-platform-lab/README.md`](./k8s-opencode/agent-platform-lab/README.md)
- **Architecture & Decisions:** [`docs/ADR.md`](./k8s-opencode/agent-platform-lab/docs/ADR.md) · [`docs/ARCHITECTURE.md`](./k8s-opencode/agent-platform-lab/docs/ARCHITECTURE.md) · [`docs/TECHNICAL_STACK.md`](./k8s-opencode/agent-platform-lab/docs/TECHNICAL_STACK.md)

### Quickstart (Ubuntu KVM/libvirt host)
```bash
cd k8s-opencode/agent-platform-lab
./up.sh         # Provisions 2 K3s VMs (server + worker), Longhorn CSI & base agent
./start-ui.sh   # Launches Control Plane UI on http://localhost:8000 (?lang=en)
```

---

## Repository Map

```text
.
├── k8s-opencode/                    # ★ PRIMARY PLATFORM (featured in Medium article & demo)
│   ├── README.md                    # Track overview & quick links
│   ├── article-k8s-eaia-plateform.en.md
│   ├── article-k8s-eaia-plateform.md
│   ├── assets/                      # Architecture diagrams & UI snapshots (EN/FR)
│   └── agent-platform-lab/          # Reproducible K3s + Longhorn lab & Control Plane
│       ├── agents/                  # Declarative kind: DurableAgent templates
│       ├── app_chapeau/             # FastAPI + Vue 3 Control Plane
│       ├── docs/                    # YAML_REFERENCE.md, ADR.md, ARCHITECTURE.md, USER_GUIDE.md
│       ├── examples/triggers/       # CronJob (batch/v1), GitHub Actions & Alertmanager examples
│       ├── platform/                # Base Kubernetes manifests (Namespace, StorageClass, PVC, Deploy)
│       └── tests/                   # Wake, hibernate, migrate & benchmark scripts
│
└── durable-workflow/                # Comparative Prototype (earlier Restate + Python SDK exploration)
    ├── README.md
    ├── v0-minimal/                  # Minimal Restate VirtualObject + KEDA worker
    └── v1-extensible/               # Hexagonal architecture (Restate/Dapr, LiteLLM, Phoenix, Argo CD)
```

---

## Why Are There Two Folders? (`k8s-opencode/` vs `durable-workflow/`)

Before converging on the Kubernetes + OpenCode v2 architecture (`k8s-opencode/`), this repository explored an alternative pattern based on a Durable Execution engine (**Restate** + custom Python agent SDK). Both tracks remain side-by-side for architectural comparison (and to preserve all existing links):

| Criterion | ★ Primary: Kubernetes + Harness ([`k8s-opencode/`](./k8s-opencode/)) | Earlier Prototype: Durable Execution + SDK ([`durable-workflow/`](./durable-workflow/)) |
| :--- | :--- | :--- |
| **Core idea** | Run an existing agent harness ([OpenCode v2](https://opencode.ai/docs/)) in an isolated Pod | Code the agent loop in Python on top of [Restate](https://docs.restate.dev/) event sourcing |
| **Code to maintain** | Declarative YAML (`kind: DurableAgent`, `opencode.json`, `AGENTS.md`) + lightweight Control Plane | Custom Python agent loop, tool wiring, and LLM routing |
| **State persistence** | SQLite WAL (`/data/opencode.db`) + workspace on [Longhorn](https://longhorn.io/docs/) `ReadWriteOncePod` PVC | Restate distributed journal (KV state + RPC log) |
| **Crash recovery** | Conversation-turn level (`opencode run --continue`), workspace intact on PVC | Step-level replay (`ctx.run`) from the journal |
| **Human-in-the-Loop (HITL)** | Plan → Snapshot → Scale `1 → 0` (`0% CPU`) → Approval → Wake on any K3s node | Durable promise (`awakeable`), worker freed immediately |
| **Idle footprint** | `0` agent Pods (`replicas: 0`, PVC retained) | `0` worker Pods via [KEDA](https://keda.sh/) (Restate server stays up) |
