# Durable AI Agents on Kubernetes — OpenCode v2 + Longhorn RWOP

This directory contains the technical article, architecture diagrams, declarative YAML reference, trigger examples, and the reproducible 2-node K3s + Longhorn laboratory featured in the Medium publication.

![Architecture Overview](./assets/architecture-overview.en.png)

## Quick Navigation

| Resource | Link |
| :--- | :--- |
| **Article (English)** | [`article-k8s-eaia-plateform.en.md`](./article-k8s-eaia-plateform.en.md) |
| **Article (Français)** | [`article-k8s-eaia-plateform.md`](./article-k8s-eaia-plateform.md) |
| **YAML, API & Triggers Reference** | [`agent-platform-lab/docs/YAML_REFERENCE.md`](./agent-platform-lab/docs/YAML_REFERENCE.md) |
| **Trigger Examples (`CronJob`, GitHub Actions, Alertmanager)** | [`agent-platform-lab/examples/triggers/`](./agent-platform-lab/examples/triggers/) |
| **Agent Templates (`kind: DurableAgent`)** | [`agent-platform-lab/agents/`](./agent-platform-lab/agents/) |
| **Reproducible Lab Setup & Scripts** | [`agent-platform-lab/README.md`](./agent-platform-lab/README.md) |
| **Architecture Decisions (ADR-001 to ADR-003)** | [`agent-platform-lab/docs/ADR.md`](./agent-platform-lab/docs/ADR.md) |
| **Control Plane UI Guide** | [`agent-platform-lab/docs/USER_GUIDE.md`](./agent-platform-lab/docs/USER_GUIDE.md) |

## Quickstart

```bash
cd agent-platform-lab
./up.sh         # Boot 2-node K3s KVM lab + Longhorn CSI + base agent
./start-ui.sh   # Open Control Plane UI at http://localhost:8000/?lang=en
```

> Looking for the earlier comparative prototype built with Restate + Python SDK? See [`../durable-workflow/`](../durable-workflow/).
