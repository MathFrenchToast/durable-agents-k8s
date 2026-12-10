# External Event Trigger — Prometheus Alertmanager Webhook

Alertmanager sends its own JSON schema (`version: "4"`) to configured `webhook_configs` endpoints ([official Alertmanager webhook documentation](https://prometheus.io/docs/alerting/latest/configuration/#webhook_config)).

Because the Control Plane endpoint `POST /api/agents/{name}/message` expects an agent prompt payload (`{"prompt": "...", "mode": "..."}`), production setups place a **thin stateless webhook adapter** (or routing rule) between Alertmanager and the Control Plane to:

1. Authenticate and filter incoming alerts (for example, only `status == "firing"` and `severity == "critical"`).
2. Deduplicate repeated notifications using Alertmanager's `groupKey` or alert `fingerprint`.
3. Format a bounded, structured prompt and dispatch it to `POST /api/agents/opencode-sre/message`.

---

## 1. Alertmanager Configuration (`alertmanager.yml`)

```yaml
route:
  receiver: "sre-agent-adapter"
  group_by: ["alertname", "namespace"]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h

receivers:
  - name: "sre-agent-adapter"
    webhook_configs:
      - url: "http://agent-webhook-adapter.agent-lab.svc.cluster.local:8080/webhooks/alertmanager"
        send_resolved: false
        max_alerts: 10
        http_config:
          authorization:
            type: Bearer
            credentials_file: /etc/alertmanager/secrets/agent-webhook-token
```

---

## 2. Minimal Stateless Webhook Adapter (FastAPI Example)

```python
import os
import httpx
from fastapi import FastAPI, Header, HTTPException, Request

CONTROL_PLANE_URL = os.environ.get("CONTROL_PLANE_URL", "http://app-chapeau.agent-lab.svc:8000")
EXPECTED_TOKEN = os.environ.get("WEBHOOK_BEARER_TOKEN", "")
TARGET_AGENT = os.environ.get("TARGET_AGENT", "opencode-sre")

app = FastAPI(title="Alertmanager -> Durable Agent Adapter")


@app.post("/webhooks/alertmanager")
async def handle_alertmanager(request: Request, authorization: str = Header(default="")):
    if EXPECTED_TOKEN and authorization != f"Bearer {EXPECTED_TOKEN}":
        raise HTTPException(status_code=401, detail="Invalid bearer token")

    payload = await request.json()
    if payload.get("status") != "firing":
        return {"status": "ignored", "reason": "not_firing"}

    alerts = payload.get("alerts", [])
    lines = []
    for alert in alerts[:10]:
        labels = alert.get("labels", {})
        annotations = alert.get("annotations", {})
        lines.append(
            f"- [{labels.get('severity', 'unknown')}] {labels.get('alertname', 'Alert')} "
            f"(ns={labels.get('namespace', '-')}, fp={alert.get('fingerprint', '-')[:8]}): "
            f"{annotations.get('summary') or annotations.get('description', 'no summary')}"
        )

    prompt = (
        f"Alertmanager group `{payload.get('groupKey', 'unknown')}` is FIRING:\n"
        + "\n".join(lines)
        + "\n\nInvestigate the root cause, write a diagnostic summary to `incident-report.md`, "
        + "and propose safe remediation steps for human approval."
    )

    async with httpx.AsyncClient(timeout=15.0) as client:
        resp = await client.post(
            f"{CONTROL_PLANE_URL}/api/agents/{TARGET_AGENT}/message",
            json={
                "prompt": prompt,
                "mode": "hitl_plan",  # Pause at 0% CPU before any remediation action
                "continue_session": True,
                "hibernate_on_hitl": True,
            },
        )

    if resp.status_code == 409:
        return {"status": "skipped", "reason": "agent_already_working"}
    if resp.status_code >= 400:
        raise HTTPException(status_code=502, detail=f"Control Plane error {resp.status_code}: {resp.text}")
    return {"status": "dispatched", "agent": TARGET_AGENT, "alerts_count": len(alerts)}
```

> **Tip:** Using `"mode": "hitl_plan"` with `"hibernate_on_hitl": true` lets the SRE agent wake up, analyze the incident, draft a remediation plan, and immediately scale back to `0/1` (`0% CPU`) while waiting for an on-call engineer to approve via the UI or `POST /api/agents/opencode-sre/hitl`.
