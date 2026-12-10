# YAML, API & Triggers Reference (`kind: DurableAgent`)

This reference documents the declarative YAML specification used to define durable OpenCode v2 agents, the Kubernetes/KEDA manifests generated from it, the Control Plane REST API, and how to invoke hibernated (`0/1`) agents from scheduled Kubernetes **`CronJob`** workloads or **external webhooks** (GitHub Actions, Prometheus Alertmanager, custom services).

> **Design rule ([ADR-003](./ADR.md)):** A `DurableAgent` manifest describes *what the agent is* (model, storage, hibernation policy, HITL guardrails, system prompt). It deliberately does **not** embed cron schedules or webhook rules. Every newly deployed agent starts in **`HIBERNATED (0/1)`** and is woken on demand by an event sent to `POST /api/agents/{name}/message`.

---

## Table of Contents
1. [`kind: DurableAgent` Schema Reference](#1-kind-durableagent-schema-reference)
2. [Generated Kubernetes & KEDA Manifests](#2-generated-kubernetes--keda-manifests)
3. [Control Plane Event & Lifecycle REST API](#3-control-plane-event--lifecycle-rest-api)
4. [Scheduled Triggers (`CronJob` `batch/v1`)](#4-scheduled-triggers-cronjob-batchv1)
5. [External Event Triggers (Webhooks & CI/CD)](#5-external-event-triggers-webhooks--cicd)
6. [Official References](#6-official-references)

---

## 1. `kind: DurableAgent` Schema Reference

Agent templates live in [`agents/`](../agents/) (for example [`agents/opencode-sre.yaml`](../agents/opencode-sre.yaml) and [`agents/opencode-dev-website.yaml`](../agents/opencode-dev-website.yaml)) and are deployed via the UI (`+ Agent YAML`) or `POST /api/agents/apply`.

### Complete Annotated Example

```yaml
apiVersion: agent.platform/v1alpha1
kind: DurableAgent
metadata:
  name: opencode-sre                        # Required: valid DNS-1123 lowercase name
  namespace: agent-lab                      # Target namespace (lab enforces `agent-lab`)
  role: "SRE & Platform Engineer"           # Displayed in UI & stored as Deployment annotation
  description: "Infrastructure diagnostics, resilience utilities and Bun test validation."
spec:
  model: "ollama/qwen2.5:7b-32k"            # Model passed to OpenCode config (opencode.json)
  storage:
    size: "3Gi"                             # PersistentVolumeClaim size request
    storageClassName: "agent-longhorn"      # Replicated Longhorn StorageClass
    accessMode: "ReadWriteOncePod"          # Exclusive single-Pod mount (prevents SQLite split-brain)
  scaling:
    autoHibernate: true                     # Scale 1 -> 0 after idle cooldown
    idleTimeoutSeconds: 180                 # Inactivity window before hibernation (seconds)
    initialReplicas: 0                      # Always boot hibernated (0/1) until an event arrives
    keda:                                   # Exported as keda.sh/v1alpha1 ScaledObject manifest
      enabled: true
      minReplicaCount: 0
      maxReplicaCount: 1
      cooldownPeriod: 180
  hitl:
    mode: "interactive"                     # Declarative HITL profile
    hibernateOnWait: true                   # Scale 1 -> 0 while waiting for human approval
    gatedCommands:                          # Shell glob patterns injected as `effect: ask` in opencode.json
      - "rm -rf *"
      - "kubectl delete *"
  systemPrompt: |
    # SRE & Platform Reliability Agent
    - Working directory: `/data/workspace` (persistent Longhorn RWOP volume).
    - Always run `bun test` via the `shell` tool after creating or editing code.
```

### Field-by-Field Reference

The **Lab Status** column distinguishes fields actively parsed and applied by [`app_chapeau/main.py`](../app_chapeau/main.py) from declarative target fields exported for production operators/KEDA.

| Field Path | Type | Default | Lab Status | Description |
| :--- | :--- | :--- | :--- | :--- |
| `apiVersion` | `string` | `agent.platform/v1alpha1` | Declarative | Logical API group for the agent specification. |
| `kind` | `string` | `DurableAgent` | Declarative | Resource kind for agent templates. |
| `metadata.name` | `string` | *(required)* | **Enforced** | Must match Kubernetes DNS-1123 lowercase (`^[a-z0-9]([-a-z0-9]*[a-z0-9])?$`). Used as the `Deployment` name and `{name}-storage` PVC prefix. |
| `metadata.namespace` | `string` | `agent-lab` | Fixed in lab | Namespace for resources (the lab Control Plane targets `agent-lab`). |
| `metadata.role` | `string` | `"OpenCode Durable Agent"` | **Enforced** | Stored in Deployment annotation `agent.platform/role` and displayed in the Control Plane UI. |
| `metadata.description` | `string` | `"Agent OpenCode v2..."` | **Enforced** | Stored in Deployment annotation `agent.platform/description`. |
| `spec.model` | `string` | `ollama/gpt-oss:20b-32k` | **Enforced** | Written into `opencode.json` (`model` field) and annotation `agent.platform/model`. Overrideable per call via `POST /api/agents/{name}/message`. |
| `spec.storage.size` | `string` | `"2Gi"` | **Enforced** | `PersistentVolumeClaim` `spec.resources.requests.storage`. |
| `spec.storage.storageClassName` | `string` | `"agent-longhorn"` | **Enforced** | `StorageClass` used for the Longhorn volume (legacy `longhorn-agent-storage` is normalized to `agent-longhorn`). |
| `spec.storage.accessMode` | `string` | `"ReadWriteOncePod"` | **Enforced** | PVC `accessModes`. Keep `ReadWriteOncePod` to guarantee single-writer safety on SQLite WAL. |
| `spec.scaling.autoHibernate` | `bool` | `true` | **Enforced** | Enables the Control Plane inactivity hibernation loop (`1 → 0`). |
| `spec.scaling.idleTimeoutSeconds` | `int` | `180` | **Enforced** | Seconds of idle time before auto-hibernation (and `cooldownPeriod` in the generated KEDA `ScaledObject`). |
| `spec.scaling.initialReplicas` | `int` | `0` | **Enforced** | Initial `Deployment.spec.replicas` on `apply` (`0` = starts hibernated). Falls back to `spec.scaling.minReplicas`. |
| `spec.scaling.keda.*` | `object` | `min: 0, max: 1` | **Exported** | Used as reference metadata alongside the generated `keda.sh/v1alpha1` `ScaledObject` (visible in the UI's `YAML / KEDA Spec` modal). |
| `spec.hitl.mode` | `string` | `"interactive"` | Declarative | Documents the agent's default approval posture; per-request mode is chosen in `POST /api/agents/{name}/message` (`auto` vs `hitl_plan`). |
| `spec.hitl.hibernateOnWait` | `bool` | `true` | Declarative | Documents default HITL hibernation; per-request behavior is controlled by `hibernate_on_hitl` in `POST /api/agents/{name}/message`. |
| `spec.hitl.gatedCommands` | `string[]` | `[]` | **Enforced** | Each glob pattern is translated into an OpenCode `permissions` rule: `{"action": "shell", "resource": "<pattern>", "effect": "ask"}`. |
| `spec.systemPrompt` | `string` | Default standards | **Enforced** | Written verbatim into `AGENTS.md` inside the agent's `ConfigMap` and mounted at `/data/config/opencode/AGENTS.md`. |

---

## 2. Generated Kubernetes & KEDA Manifests

When you apply a `DurableAgent` YAML via `POST /api/agents/apply`, the Control Plane compiles it into **3 live Kubernetes manifests** (applied with `kubectl apply -f -`) plus **1 KEDA `ScaledObject` template** (inspectable via `GET /api/agents/{name}/yaml`):

1. **`ConfigMap`** (`{name}-config`, or `opencode-auditor-config` for `opencode-sre`):
   - `opencode.json`: model, Ollama OpenAI-compatible provider (`32768` context), and `permissions` (disabling blocking TTY `question`/`skill` prompts + injecting `gatedCommands` with `effect: ask`).
   - `AGENTS.md`: the agent's `spec.systemPrompt`.
2. **`PersistentVolumeClaim`** (`{name}-storage`):
   - `accessModes: [ReadWriteOncePod]`, `storageClassName: agent-longhorn`, `storage: <spec.storage.size>`.
   - Mounted at `/data` inside the Pod, holding both `/data/workspace` and `/data/opencode.db` (SQLite WAL).
3. **`Deployment`** (`{name}`):
   - `replicas: 0` (`initialReplicas`), `strategy.type: Recreate` (mandatory with `ReadWriteOncePod` so an old Pod releases the block volume before a replacement Pod attaches it).
   - Hardened Pod security context: `automountServiceAccountToken: false`, `runAsNonRoot: true`, `runAsUser: 10001`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `seccompProfile: RuntimeDefault`.
   - `initContainer` (`prepare-data`, `busybox:1.36`): prepares `/data/*` directories and sets ownership `10001:10001`.
   - Main container (`ghcr.io/anomalyco/opencode:2.0.0`): stays alive waiting for `kubectl exec` runs while the Pod is awake (`1/1`), with `OPENCODE_DB=/data/opencode.db`.
4. **`ScaledObject` (`keda.sh/v1alpha1`)** *(production scale-to-zero template)*:
   - Targets `Deployment/{name}` (`minReplicaCount: 0`, `maxReplicaCount: 1`, `cooldownPeriod: <idleTimeoutSeconds>`).
   - Polls `GET /api/agents/{name}/metrics` (`valueLocation: active_tasks`, `targetValue: "1"`) via KEDA's `metrics-api` scaler.

---

## 3. Control Plane Event & Lifecycle REST API

All interactive UI actions, `CronJob` triggers, and external webhooks share the same FastAPI Control Plane (`http://localhost:8000` in the lab; interactive OpenAPI docs are automatically available at `http://localhost:8000/docs`).

### Endpoint Summary

| Method & Path | Purpose | Main Response Codes |
| :--- | :--- | :--- |
| `POST /api/agents/apply` | Create or update an agent from `kind: DurableAgent` YAML | `200`, `400` (invalid YAML/name), `500` |
| `POST /api/agents/{name}/message` | **Primary event trigger:** wake agent (`0 → 1` if hibernated) and run a prompt asynchronously | `200` (`dispatched`), `409` (already `working`) |
| `POST /api/agents/{name}/hitl` | Approve or reject a paused `WAITING HITL` agent (optionally migrating to the peer K3s node) | `200`, `400` (no pending HITL) |
| `POST /api/agents/{name}/wake` | Manually scale `0 → 1` without sending a prompt | `200` |
| `POST /api/agents/{name}/hibernate` | Take a workspace + SQLite snapshot and scale `1 → 0` | `200` |
| `POST /api/agents/{name}/stop` | Abort an in-flight `opencode run` execution without deleting the agent | `200` |
| `POST /api/agents/{name}/migrate` | Cordon current K3s node, reschedule Pod on peer node, reattach Longhorn PVC | `200` |
| `GET /api/agents/{name}/yaml` | Retrieve the source `DurableAgent` YAML and all 4 generated K8s/KEDA manifests | `200`, `404` |
| `GET /api/agents/{name}/metrics` | KEDA `metrics-api` endpoint returning `{"agent", "active_tasks": 0\|1, "status"}` | `200` |
| `GET /api/state` | Full cluster, agent, workspace snapshot, and session overview | `200` |
| `DELETE /api/agents/{name}` | Delete Deployment, ConfigMap, PVC, Longhorn volume/PV, and local snapshot cache | `200` |

### `POST /api/agents/{agent_name}/message` — Request Payload (`AgentMessagePayload`)

```json
{
  "prompt": "Inspect /data/workspace and generate status-report.md.",
  "mode": "auto",
  "execution_prompt": null,
  "session_id": null,
  "continue_session": true,
  "hibernate_on_hitl": true,
  "model": null
}
```

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `prompt` | `string` | *(required)* | Instruction or formatted external event sent to the agent. |
| `mode` | `"auto" \| "hitl_plan"` | `"auto"` | `"auto"` executes directly (`--agent build`). `"hitl_plan"` runs a read-only planning pass (`--agent plan`), pauses for human approval, and resumes execution only after `POST /api/agents/{name}/hitl`. |
| `execution_prompt` | `string \| null` | `null` | Optional override prompt used during phase 2 (after HITL approval). |
| `session_id` | `string \| null` | `null` | Explicit SQLite session ID (`ses_...`) to resume. |
| `continue_session` | `bool` | `true` | When `true`, resumes the agent's latest SQLite session (`--session <id>`). Set `false` to force a fresh session. |
| `hibernate_on_hitl` | `bool` | `true` | In `hitl_plan` mode, snapshots `/data` and scales the Pod `1 → 0` (`0% CPU`) while waiting for approval. |
| `model` | `string \| null` | `null` | Optional per-request model override (e.g. `"ollama/qwen2.5:7b-32k"`). |

**Return behavior:**
- **`200 OK`**: `{"status": "dispatched", "agent": "<agent_name>"}` — execution runs asynchronously in the Control Plane.
- **`409 Conflict`**: `{"detail": "Cet agent exécute déjà une tâche."}` — single-writer guard preventing concurrent runs on the same `ReadWriteOncePod` agent.

### `POST /api/agents/{agent_name}/hitl` — Request Payload (`HitlActionPayload`)

```bash
curl -X POST http://localhost:8000/api/agents/opencode-sre/hitl \
  -H "Content-Type: application/json" \
  -d '{
    "approved": true,
    "feedback": "Approved. Apply the fix and run bun test.",
    "migrate_to_peer_node": false
  }'
```

---

## 4. Scheduled Triggers (`CronJob` `batch/v1`)

Because a hibernated agent has `0` running Pods, it cannot run an internal `cron` daemon. Scheduling is delegated to a standard Kubernetes **`CronJob` (`batch/v1`)** that calls `POST /api/agents/{name}/message`.

- **Complete runnable manifest:** [`examples/triggers/cronjob-morning-sre.yaml`](../examples/triggers/cronjob-morning-sre.yaml)

Key production design choices shown in that manifest:
1. **`concurrencyPolicy: Forbid`**: avoids overlapping cron executions if a previous wake-up or task is still active.
2. **Idempotent `409` handling**: treats HTTP `409 Conflict` (agent already busy) as a clean skip rather than triggering retry loops.
3. **Zero long-lived static secrets (Production Auth — ADR-003)**: mounts a **Bound ServiceAccount Token** via a `projected` volume (`expirationSeconds: 600`, `audience: "agent-control-plane"`) and passes it in `Authorization: Bearer <token>`. In production, the Control Plane verifies that token against Kubernetes **`TokenReview` (`authentication.k8s.io/v1`)** and checks RBAC via `SubjectAccessReview`.

```bash
# Test the CronJob manifest in the lab cluster (after starting the UI with --host 0.0.0.0)
export KUBECONFIG="$PWD/.private/kubeconfig"
kubectl apply -f examples/triggers/cronjob-morning-sre.yaml

# Trigger a one-off run immediately without waiting for 08:00 UTC:
kubectl -n agent-lab create job --from=cronjob/opencode-sre-morning-review manual-sre-test
kubectl -n agent-lab logs -l job-name=manual-sre-test
```

---

## 5. External Event Triggers (Webhooks & CI/CD)

External systems wake an agent through the exact same `POST /api/agents/{name}/message` endpoint — either directly (CI/CD jobs) or through a thin stateless adapter when the producer emits its own webhook schema (Alertmanager, GitHub webhooks, Jira, PagerDuty).

### Direct Call (`curl`)

```bash
curl -X POST http://localhost:8000/api/agents/opencode-sre/message \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "External event received: audit /data/workspace and write status-event.md.",
    "mode": "auto",
    "continue_session": true
  }'
```

### Ready-to-Use Examples
- **GitHub Actions CI/CD trigger:** [`examples/triggers/github-actions-trigger.yaml`](../examples/triggers/github-actions-trigger.yaml) — safely builds JSON with `jq -n`, sends a scoped `X-Agent-Trigger-Token`, and runs `opencode-secops` in `hitl_plan` mode.
- **Prometheus Alertmanager (`v4`) webhook + stateless adapter:** [`examples/triggers/alertmanager-webhook.md`](../examples/triggers/alertmanager-webhook.md) — shows `alertmanager.yml` `webhook_configs` and a ~40-line FastAPI adapter that filters `status == "firing"` alerts and dispatches `opencode-sre` in `hitl_plan` mode (pausing at `0% CPU` before any remediation).

### Production Hardening Checklist (Not Enforced in the Local Lab)
- **Authentication:** validate `X-Agent-Trigger-Token` (scoped per agent/tenant, stored via External Secrets Operator) or HMAC request signatures (e.g. GitHub `X-Hub-Signature-256`) at the Control Plane / Ingress gateway.
- **Queueing & Deduplication:** when multiple webhooks can arrive while an agent is `WORKING`, front `POST /api/agents/{name}/message` with a durable queue or deduplication key (e.g. Alertmanager `groupKey` / `fingerprint`) instead of dropping `409 Conflict` events.
- **Safe default for untrusted external events:** default to `"mode": "hitl_plan"` with `"hibernate_on_hitl": true` so external payloads cannot execute write/shell actions without human approval.

---

## 6. Official References

- Kubernetes `CronJob` (`batch/v1`): https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/
- Kubernetes ServiceAccount Token Volume Projection (`projected.serviceAccountToken`): https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/#serviceaccount-token-volume-projection
- Kubernetes `TokenReview` API (`authentication.k8s.io/v1`): https://kubernetes.io/docs/reference/kubernetes-api/authentication-resources/token-review-v1/
- Kubernetes `ReadWriteOncePod` PersistentVolume Access Mode: https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes
- KEDA `ScaledObject` & `metrics-api` Scaler: https://keda.sh/docs/latest/scalers/metrics-api/
- Prometheus Alertmanager `<webhook_config>` & v4 JSON schema: https://prometheus.io/docs/alerting/latest/configuration/#webhook_config
- OpenCode v2 Documentation & Permissions: https://opencode.ai/v2/docs/permissions/
