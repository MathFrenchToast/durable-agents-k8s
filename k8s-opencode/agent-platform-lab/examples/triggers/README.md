# Agent Trigger Examples (`CronJob` & External Webhooks)

Every agent defined by `kind: DurableAgent` starts in `HIBERNATED (0/1)` and stays decoupled from its invocation sources (see [ADR-003](../../docs/ADR.md#adr-003--d%C3%A9couplage-entre-la-d%C3%A9finition-de-lagent-durableagent-et-ses-d%C3%A9clencheurs-dinvocation-api-%C3%A9v%C3%A9nementielle--cronjob)).

Any scheduler or external system wakes an agent and submits a task through the same Control Plane endpoint:

```text
POST /api/agents/{agent_name}/message
```

## Available Examples

| Trigger Type | File | Target Agent | Notes |
| :--- | :--- | :--- | :--- |
| **Scheduled (Kubernetes `CronJob`)** | [`cronjob-morning-sre.yaml`](./cronjob-morning-sre.yaml) | `opencode-sre` | Standard `batch/v1` `CronJob` with `concurrencyPolicy: Forbid` and bound `ServiceAccount` token projection (`audience: agent-control-plane`). |
| **CI/CD (GitHub Actions)** | [`github-actions-trigger.yaml`](./github-actions-trigger.yaml) | `opencode-secops` | Triggers an automated PR security review using `jq` for safe JSON encoding and a scoped `X-Agent-Trigger-Token` secret. |
| **Monitoring (Prometheus Alertmanager)** | [`alertmanager-webhook.md`](./alertmanager-webhook.md) | `opencode-sre` | Alertmanager `webhook_configs` (`v4` payload) + minimal stateless FastAPI adapter translating firing alerts into agent prompts. |

For the full schema, HTTP status codes (`200` vs `409`), HITL API resolution, and production authentication design (`TokenReview` / HMAC), see [`docs/YAML_REFERENCE.md`](../../docs/YAML_REFERENCE.md).
