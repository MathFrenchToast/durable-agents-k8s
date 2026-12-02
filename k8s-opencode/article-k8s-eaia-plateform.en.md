# An Always-On Agent Platform in Just Under 1,000 Lines of Code

Anyone can run one or more agents locally on a workstation: they execute the requested task and can notify you when they need human input, but the moment you close your laptop, everything stops.
Current use cases require a platform that keeps your agents running 24/7. Hyperscalers have been building out managed agentic platforms in recent months (*Amazon Bedrock*, *Gemini Agent Platform*, *Azure AI Foundry*), which brings up the same trade-offs as any cloud service: cost, control, sovereignty, and security.
Now that Kubernetes is widely adopted, it is possible to build a scalable, low-cost platform like this without reinventing the wheel.

The goal of this project is to build an AI agent execution foundation on Kubernetes by combining the open-source **OpenCode** harness with standard cloud-native building blocks, keeping control over data hosting, isolation, the agentic loop (including Human-in-the-Loop and event triggers), and runtime costs.

At a high level:
- a *Control Plane* handling the agent state machine and workspace access,
- one agent = one Pod = one OpenCode instance,
- one YAML file to define a new agent.

![Overall Architecture — Durable AI Agent Foundation on Kubernetes](./assets/architecture-overview.en.png)

The core of this foundation fits in under 1,000 lines of code (~190 lines of base Kubernetes manifests, ~800 lines of Python for the *Control Plane*, and ~35 lines of YAML to declare a new agent).
This core only covers the execution engine and lifecycle. Turning it into a full enterprise platform requires adding several components intentionally left out of scope for this lab:
- Identity and delegated authorization: restrict agent permissions using On-Behalf-Of delegation, combining the agent's workload identity with the invoking user's permissions.
- Plugin governance (MCP, Skills): manage a registry and distribution mechanism for plugins (MCP servers, skills), and filter tool calls through a policy gateway (OPA/Cedar).
- Prompt management: version, test, and govern system and domain prompts outside infrastructure code.
- LLM gateway, FinOps, and circuit breakers: multi-model routing with fallback (e.g., LiteLLM or OpenRouter), data privacy guarantees (Zero Data Retention / GDPR), token quotas, and budget caps.
- Observability and CI evaluation: OpenTelemetry execution trace collection, Agent BOM generation, and agent evaluation in CI before deployment.
- Kubernetes hardening and best practices: Pod network isolation (`NetworkPolicies` and egress filtering), non-privileged container execution, Trivy scanning for deployments, Falco runtime monitoring, external secret management with ESO, resource quotas, etc.

As usual, [the repository is public](https://github.com/MathFrenchToast/durable-agents-k8s) and contains everything needed to run and reproduce what is described in this article.

---

## 1. Functional Goals and Technical Choices

### Goals

1. **Avoid reinventing the wheel for the Agent Harness**:
   - *Goal*: avoid recoding the agentic loop, tool and MCP server access, or permission handling. Rely on an established harness and benefit from its ongoing improvements.

2. **Support multiple agents without blowing up infrastructure costs**:
   - *Goal*: to handle the load of a shared multi-agent platform without runaway costs, build hibernation into the design so idle agents consume zero CPU and RAM. This also requires persisting the working session and generated files, then restoring full state whenever an event arrives (a human request or an external alert, for example).

3. **Adopt an "as-code" approach with a reusable boilerplate**:
   - *Goal*: provision both the infrastructure and the agents from declarative files tracked in Git (YAML manifests, Kubernetes resources), paired with an API to drive the full agent lifecycle.

4. **Provide a foundation ready for high availability**:
   - *Goal*: rely on proven building blocks rather than custom plumbing to achieve operational resilience and support high availability.

### Technical Choices

The core choices here are **Kubernetes** and **OpenCode v2**.

OpenCode v2 had just been released a few hours before I started this work. Since v1, it has been an open-source harness with solid adoption, a broad feature set, and clean extension points. It also scores well on the features-to-efficiency trade-off in the [Harness Leaderboard](https://huggingface.co/spaces/joelniklaus/harness-leaderboard).
It has a small resource footprint and a straightforward architecture: it runs cleanly in a container and only needs disk space for its workspace (`/data/workspace`) plus a SQLite database to store its sessions (`/data/opencode.db`).

Kubernetes provides:
- deployment scaling (`Deployment` controlling its `ReplicaSet`) to bring hibernated agents down to zero CPU/RAM usage, paired with node autoscaling to keep cluster sizing tight,
- persistent volume attachment (`PVC`) for the workspace (working files) and OpenCode's SQLite database on resilient multi-node storage,
- declarative definitions of agent templates in YAML.

---

## 2. Implementation

We built a lightweight *Control Plane* responsible for orchestrating the agent lifecycle. It exposes a REST API covering all lifecycle operations and includes a web UI for control and monitoring.
The UI provides:
- an overview of all agents and their current state,
- an input console to interact with an agent,
- read access to session history and the workspace, for instance to download generated files.

An agent's lifecycle runs through 7 stages:

![Lifecycle of a Durable AI Agent on Kubernetes](./assets/agent-lifecycle.en.png)

1. **Definition**: agents are defined by a `kind: DurableAgent` YAML manifest ([see Examples](#1-agent-template-definition-file-kind-durableagent)).
2. **Instantiation**: they are instantiated through a `POST /api/agents/apply` API call, which provisions the Kubernetes `PVC`, `ConfigMap`, and `Deployment` ([see API call example](#2-instantiating-an-agent-via-the-api-post-apiagentsapply)).
3. **Initial hibernation**: they start their lifecycle in the `HIBERNATED` state (`replicas: 0`, 0 MiB of RAM used).
4. **Event-driven wake-up**: when an event arrives (`POST /api/agents/{name}/message`, such as a user prompt, a webhook, or a `CronJob`), the Control Plane wakes the agent (`replicas: 1`) and forwards the event to OpenCode. The agent transitions to `WORKING`.
5. **Execution monitoring and output streaming**: the Control Plane tracks execution in real time by consuming the **NDJSON** (*Newline Delimited JSON*) stream emitted on stdout by `opencode run --format json` (each reasoning step, tool call, and response is streamed line by line to the UI) while watching the Pod and volume status via the Kubernetes API.
6. **Return to `IDLE` and first Snapshot**: as soon as the OpenCode task finishes, the agent switches to `IDLE` (`1/1`) and an initial snapshot of both the workspace (`/data/workspace`) and the SQLite database (`/data/opencode.db`) is synced to the Control Plane.
7. **Auto-hibernation (`Scale-to-Zero`)**: after $X$ seconds of inactivity (`idleTimeoutSeconds`), a final safety snapshot is taken and a scale-down is triggered. In our lab, the Control Plane runs `kubectl scale deploy/<agent> --replicas=0`; in a production setup, this would rely on a **KEDA** `ScaledObject` paired with a Kubernetes `lifecycle.preStop` hook.

The loop then returns to step 4 on every new event, resuming the same SQLite session (`--session <id>`). You can also abort an in-progress task (`POST /api/agents/{name}/stop`) or permanently delete the agent and its volume with `DELETE /api/agents/{name}` ([see Examples](#4-stopping-a-task-or-deleting-an-agent-via-the-api-stop--delete)).

> **Note:** to increase agent availability and responsiveness, step 7 can be made optional or configurable per agent.

### `1 agent = 1 Pod + 1 ReadWriteOncePod PVC`

In our implementation, we chose a straightforward isolation model: **1 agent instance = 1 dedicated Pod**. This allows us to:
- bind the Pod to its `PVC` using **`ReadWriteOncePod`** access mode (enforcing a single writer at the Kubernetes/CSI level) to store the workspace and the WAL-mode SQLite database (`/data/workspace` and `/data/opencode.db`),
- migrate a Pod from one node to another on node failure or cluster resizing.

To provide cross-node mobility for block `PVC`s, we used the **Longhorn** distributed storage engine.

### Accessing Data While Hibernated and the Role of Snapshots

To let users browse an agent's data through the API and web UI even while it is hibernated (`replicas: 0`, Longhorn block volume unmounted / `detached`), the Control Plane syncs a read-only mirror on Pod state transitions:

```mermaid
stateDiagram-v2
    [*] --> HIBERNATED : YAML deployment (replicas = 0)

    state "💤 HIBERNATED (0/1)" as HIBERNATED
    state "⚡ WAKING (0 → 1)" as WAKING
    state "🟢 WORKING (1/1)" as WORKING
    state "🔵 IDLE (1/1)" as IDLE
    state "🟡 WAITING_HITL (0/1)" as WAITING_HITL

    HIBERNATED --> WAKING : API /message call or manual Wake
    WAKING --> WORKING : PVC attached → Launch opencode run
    WAKING --> IDLE : Manual Wake [Initial SQLite + Workspace sync]

    IDLE --> WORKING : New prompt

    WORKING --> IDLE : Task complete [Snapshot #1 Workspace + SQLite + Cooldown timer]
    WORKING --> WAITING_HITL : Phase 1 complete (--agent plan) [Snapshot #1 + Scale 1 → 0]

    WAITING_HITL --> WAKING : Human approval (--session <id> --agent build)
    WAITING_HITL --> HIBERNATED : Human rejection

    IDLE --> HIBERNATED : idleTimeoutSeconds expired [Final preStop snapshot + Scale 1 → 0]
```

> **Note:** taking the first snapshot right at the `WORKING → IDLE` transition covers cases where auto-hibernation is disabled (or while the idle countdown is still running). When cluster capacity allows, you can keep an agent warm for immediate response while still having its files and sessions synced in the Control Plane.

During the `WORKING` phase, the console displays OpenCode's live **NDJSON** stream. Once the task moves to `IDLE`, `WAITING_HITL`, or `HIBERNATED`, the web UI reads from the snapshot so you can:
- inspect the full SQLite session history (prompts, model reasoning, tool calls),
- preview, copy, or download as `.zip` the files generated by the agent in `/data/workspace`.

> **Notes on target storage:**
> - On a managed cluster (EKS, GKE, OVH MKS), Longhorn is not needed: the cloud provider's standard block CSI driver takes its place.
> - Snapshots could also be stored on S3, for example using **[Litestream](https://litestream.io/guides/kubernetes/)** for SQLite combined with a workspace sync.

---

## 3. Some more details

If you want to look under the hood, this section covers key details of the Control Plane.

### 1. Agent template definition file (`kind: DurableAgent`)

```yaml
apiVersion: agent.platform.io/v1alpha1
kind: DurableAgent
metadata:
  name: opencode-dev-website
  namespace: agent-lab
  role: "Website Creation"
spec:
  model: "ollama/gpt-oss:20b-32k"
  scaling:
    autoHibernate: true
    idleTimeoutSeconds: 180
    minReplicas: 0
    maxReplicas: 1
  storage:
    size: 2Gi
    accessMode: ReadWriteOncePod
    storageClassName: agent-longhorn
  permissions:
    read: allow
    write: allow
    edit: allow
    bash: allow
  instructions: |
    You are a web developer specialized in building DevOps technical websites.
    Write complete files to /data/workspace using the write tool.
```

> **Note:** To keep the lab simple, this is not an actual *Custom Resource Definition* (CRD). The Control Plane translates this manifest into:
> - a `ConfigMap` (`opencode.json` + `AGENTS.md`),
> - a `PersistentVolumeClaim` (`ReadWriteOncePod`),
> - a `Deployment` (`replicas: 0`, with the original YAML stored in the `agent.platform/spec-yaml` annotation).

You can instantiate this template multiple times as separate named instances per project or context using a dedicated `metadata.name`. Each instance gets its own API endpoint, its own `PVC`, and an independent hibernation cycle.

### 2. Instantiating an agent via the API (`POST /api/agents/apply`)

```bash
curl -X POST http://localhost:8000/api/agents/apply \
  -H "Content-Type: application/json" \
  -d "{\"yaml_content\": $(jq -Rs . < agents/opencode-dev-website.yaml)}"
```

This call creates the Longhorn `PVC` (`ReadWriteOncePod`), the `ConfigMap` (`opencode.json` + `AGENTS.md`), and the `Deployment` initialized at `replicas: 0` (`HIBERNATED`) in Kubernetes.

### 3. Sending events to an agent (`POST /api/agents/{name}/message`)

Every newly deployed agent starts in `HIBERNATED (0/1)`. Because its Pod is scaled down, it can neither run an internal `cron` daemon nor listen on an HTTP port for webhooks.

The `kind: DurableAgent` YAML manifest only describes what the agent is; invocation is delegated to the Control Plane's event API (`POST /api/agents/{name}/message`), which handles the `0 → 1` wake-up, `PVC` attachment, and prompt execution in a single call (either in direct `auto` mode or with human review via `hitl_plan`):

```bash
curl -X POST http://localhost:8000/api/agents/opencode-sre/message \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Check volume status and generate a report in report.md.",
    "mode": "auto",
    "continue_session": true
  }'
```

This decoupling lets you combine standard building blocks:
- **Scheduled triggers**: a standard Kubernetes `CronJob` (`batch/v1`) calls the Control Plane API on a schedule. To secure that call in production, the `CronJob` mounts a time- and audience-bound `ServiceAccount` token, which the Control Plane validates against the native Kubernetes `TokenReview` API (`authentication.k8s.io/v1`).
- **External event triggers**: Alertmanager, GitHub, or a CI/CD pipeline calls the same endpoint using an API key scoped to the target agent.

### 4. Stopping a task or deleting an agent via the API (`stop` / `DELETE`)

```bash
# Abort a running OpenCode execution without deleting the agent:
curl -X POST http://localhost:8000/api/agents/opencode-dev-website/stop

# Permanently delete the agent, its Deployment, its Longhorn PVC, and its cache:
curl -X DELETE http://localhost:8000/api/agents/opencode-dev-website
```

---

## 4. Testing and Lessons Learned

On an Ubuntu 26.04 LTS host running two K3s VMs and Longhorn CSI (with 2 replicas), we validated:
- resilience to cluster node loss and Pod migration across nodes while preserving the SQLite session,
- the two-phase Human-in-the-Loop (HITL) workflow (read-only `--agent plan`, hibernation to `0/1` while waiting for human input, then `--agent build` on the same session after approval),
- acceptable hibernation and wake-up times (~3 to 5 s to hibernate; 3 to 20 s to wake and reattach the Longhorn volume depending on whether the Pod moves to another node),
- continuous availability of the snapshot in the Control Plane for auditing SQLite sessions, web preview, and downloading deliverables as `.zip`.

---

## 5. Reproducing the Lab Locally

All code, Kubernetes manifests, and scripts are available in the [`k8s-opencode/agent-platform-lab/`](https://github.com/MathFrenchToast/durable-agents-k8s/tree/main/k8s-opencode/agent-platform-lab) directory of the repository.

You can deploy this lab on a managed cluster, but since I wanted to test resilience to node loss, I chose to build a local cluster and write chaos-engineering scripts.

### Scope and Host Prerequisites

The lab provisions two Ubuntu 24.04 LTS virtual machines (`agentlab-server` and `agentlab-worker`) forming a two-node **K3s** cluster with the **Longhorn** distributed storage engine:
- **Host OS**: Linux x86_64 (tested on Ubuntu 26.04 LTS) with KVM virtualization enabled (`qemu-kvm`, `libvirt-daemon-system`, `virtinst`, `cloud-image-utils`), `kubectl`, `helm`, and `python3-venv`.
- **Resources**: 8 logical vCPUs, 16 to 24 GiB of RAM, and ~40 GiB of free disk space.
- **Longhorn distributed storage (inside the VMs)**: during provisioning (`infra/provision.sh`), `cloud-init` installs and enables the `open-iscsi` (`iscsid`) and `nfs-common` daemons required by Longhorn on each node. The `bootstrap/install-longhorn.sh` script then deploys the official `longhorn/longhorn` Helm chart configured with 2 replicas (`defaultReplicaCount=2` on `/var/lib/longhorn`) and creates the `longhorn-agent-durable` `StorageClass` (`numberOfReplicas: "2"`, `fsType: ext4`, `reclaimPolicy: Retain`). This lets you test synchronous block replication across both VMs and `PVC` reattachment when an agent moves between nodes.
- **LLM provider**: by default, the lab uses an **Ollama** instance running on the host (with `qwen2.5-coder:7b` and a context window raised to `32768` tokens to accommodate OpenCode v2's system prompt and tool schemas), exposed to Pods via the `192.168.124.1:11434` gateway. Any OpenAI- or Anthropic-compatible API can also be configured in the agent YAML.
- **Host isolation**: all generated artifacts (`.qcow2` disks, ephemeral SSH keys, `kubeconfig`, Helm cache, Python `venv`, agent snapshots) live inside `k8s-opencode/agent-platform-lab/.private/` so the user's `$HOME` stays clean.

### Starting, Using, and Tearing Down the Lab

```bash
git clone https://github.com/MathFrenchToast/durable-agents-k8s.git
cd durable-agents-k8s/k8s-opencode/agent-platform-lab

# 1. Provision the 2 VMs, install K3s + Longhorn, deploy the initial agent,
#    and start the Control Plane web UI (on http://localhost:8000 or the first free port):
./up.sh

# 2. Restart only the Control Plane web console if needed:
./start-ui.sh

# 3. Run the CLI test scripts (wake, task execution, node migration, hibernation):
./tests/wake.sh
./tests/run-coding-task.sh
./tests/migrate.sh
./tests/hibernate.sh

# 4. Pause the VMs (frozen RAM, 0% CPU) or resume them in 2 seconds:
./pause.sh
./resume.sh

# 5. Destroy the VMs, the libvirt network, and purge the .private/ directory:
./down.sh
```

---

## 6. Conclusion, References & Glossary

I started from a clear need: having an always-on, reliable agent platform. My first attempt used a dedicated workflow with a durable execution layer (still available in the same repo), but that definitely went against the "don't reinvent the wheel" rule and only fit simple workflows.

Moving to the OpenCode harness was straightforward, as it is well suited for containerization and API interaction.

This gives us a solid basis to build on. Let me know if you are working on a similar project, or if you plan to use this code as a starting point or inspiration.

### References

- **OpenCode v2 Documentation & CLI**: [https://opencode.ai/v2/docs/](https://opencode.ai/v2/docs/)
- **Agent Harness Leaderboard (Hugging Face)**: [https://huggingface.co/spaces/joelniklaus/harness-leaderboard](https://huggingface.co/spaces/joelniklaus/harness-leaderboard)
- **Kubernetes Persistent Volume Access Modes (`ReadWriteOncePod`)**: [https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes)
- **Kubernetes CustomResourceDefinitions (`CRD`)**: [https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/)
- **Kubernetes Container Lifecycle Hooks (`preStop`)**: [https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)
- **Kubernetes `TokenReview` API (`authentication.k8s.io/v1`)**: [https://kubernetes.io/docs/reference/kubernetes-api/authentication-resources/token-review-v1/](https://kubernetes.io/docs/reference/kubernetes-api/authentication-resources/token-review-v1/)
- **Longhorn Volume Engine & Replicas**: [https://longhorn.io/docs/latest/concepts/#2-volume-engine-and-replicas](https://longhorn.io/docs/latest/concepts/#2-volume-engine-and-replicas)
- **Longhorn RWX Volumes & Share Manager**: [https://longhorn.io/docs/latest/nodes-and-volumes/volumes/rwx-volumes/](https://longhorn.io/docs/latest/nodes-and-volumes/volumes/rwx-volumes/)
- **KEDA Scaling Deployments (`0 ↔ 1`)**: [https://keda.sh/docs/2.16/concepts/scaling-deployments/](https://keda.sh/docs/2.16/concepts/scaling-deployments/)
- **SQLite Write-Ahead Logging (WAL)**: [https://sqlite.org/wal.html](https://sqlite.org/wal.html)
- **Litestream — SQLite Replication on Kubernetes**: [https://litestream.io/guides/kubernetes/](https://litestream.io/guides/kubernetes/)
- **KubeOpenCode (OpenCode on Kubernetes)**: [https://github.com/kubeopencode/kubeopencode](https://github.com/kubeopencode/kubeopencode)
- **Ambient Code Platform (Claude Code on Kubernetes with HITL)**: [https://github.com/ambient-code/platform](https://github.com/ambient-code/platform)

### Glossary

- **CSI (*Container Storage Interface*)**: Standard interface allowing Kubernetes to attach and mount storage volumes provided by third-party engines such as Longhorn.
- **HITL (*Human-in-the-Loop*)**: Execution mode where the agent pauses after an analysis phase and waits for a human operator's approval before applying changes.
- **KEDA (*Kubernetes Event-driven Autoscaling*)**: CNCF component that scales a Deployment's Pod count between `0` and `N` based on external metrics or event queues.
- **MCP (*Model Context Protocol*)**: Protocol standardizing how a language model connects to external tools and data sources.
- **NDJSON (*Newline Delimited JSON*)**: Streaming format where each line is an independent JSON object, used by `opencode run --format json` to emit events in real time.
- **PVC (*PersistentVolumeClaim*)**: Kubernetes resource through which a Pod requests a persistent storage volume of a given size and access mode.
- **RWOP (*ReadWriteOncePod*)**: Kubernetes access mode (stable since v1.29) guaranteeing that a persistent volume can only be mounted by a single Pod across the entire cluster.
- **WAL (*Write-Ahead Logging*)**: SQLite journaling mode using a shared-memory index file (`-shm`), designed for local block devices and incompatible with network filesystems such as NFS.

### Addendum

> **Note:** some time after starting this lab, I came across two similar projects that validate this approach: **[KubeOpenCode](https://github.com/kubeopencode/kubeopencode)** (originally built on OpenCode v1) and **[Ambient Code Platform](https://github.com/ambient-code/platform)** (which applies the same pattern on Kubernetes with the *Claude Code* harness).
