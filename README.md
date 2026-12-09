<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:0284c7&height=180&section=header&text=AI%20Kubernetes%20Troubleshooting%20Agent&fontSize=34&fontColor=ffffff&fontAlignY=38&animation=fadeIn&desc=Deterministic%20Cluster%20Diagnostics%20%2B%20LLM%20Root-Cause%20Analysis&descAlignY=60&descSize=15" width="100%" alt="AI Kubernetes Troubleshooting Agent" />

<br/>

<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/License-Apache_2.0-blue?style=flat-square" alt="Apache 2.0 License" />

</div>

## Overview

In production Kubernetes clusters, **MTTR** is rarely bottlenecked by writing the patch — it is bottlenecked by isolating the root cause across noisy pod logs, scheduling events, and deployment drift.

This platform pairs deterministic `kubectl` telemetry with LLM reasoning to compress diagnostic latency while enforcing human-in-the-loop production guardrails:

- **Unified Signal Collection & Correlation:** Inspects live Pods, Container Logs (`--previous`), Kubernetes Events, Deployments, Services, and CoreDNS in a single pass, correlating multi-resource failures before passing sanitized context to the LLM.
- **Confidence-Scored Root Cause & Remediation:** Uses OpenRouter models (Claude, GPT, DeepSeek) to pinpoint failure causes (e.g., `OOMKilled` exit code 137, RBAC gaps, missing ConfigMaps/Secrets, selector mismatches) and generate actionable `kubectl` and YAML patches.
- **Realtime Triage & Incident Persistence:** Orchestrated through FastAPI and InsForge to stream live diagnostic progress to the dashboard and store historical incident reports for post-mortem review.

## Architecture & Workflow

<p align="center">
  <img src="assets/architecture-flow.svg" width="100%" alt="Animated System Architecture Pipeline" />
</p>

<p align="center">
  <img src="assets/diagnostic-workflow.svg" width="100%" alt="Animated Diagnostic Execution Sequence" />
</p>

<details>
<summary><b>Sample Incident Triage Output (CrashLoopBackOff)</b></summary>

```yaml
incident: "Payment Service Unavailable"
detected_problem: "CrashLoopBackOff"
root_cause: "Missing required environment variable: DATABASE_URL"
confidence: "94%"
suggested_fix:
  - "Update deployment.yaml to reference the database Secret via envFrom or secretKeyRef"
  - "Verify the Secret exists in the target namespace before rollout"
prevention:
  - "Add startup probes and CI/CD manifest validation checks"
```

</details>

## Supported Failure Modes & Remediation Matrix

| Category | Signals Inspected | Failure Modes Detected |
| :--- | :--- | :--- |
| **Workload Health** | Pod status, exit codes, `--previous` logs | `CrashLoopBackOff`, `ImagePullBackOff`, `OOMKilled` (137), `Pending` |
| **Capacity & Scheduling** | Node conditions, resource requests/limits | CPU/Memory exhaustion, unschedulable pods, node pressure |
| **Rollouts & Probes** | ReplicaSet events, readiness/liveness config | Failed rollouts, probe timeouts, image tag mismatches |
| **Networking & DNS** | Service endpoints, selectors, CoreDNS logs | Selector mismatches, dropped endpoints, DNS resolution failures |

## Maintainer

**Shri Ganesh Suryawanshi** — DevOps & Cloud Engineer  
[GitHub](https://github.com/Ganesh4365/) · [LinkedIn](https://www.linkedin.com/in/ganesh-suryawanshi-) · [Portfolio](https://ganesh4365.github.io/Professional-Portfolio/)

Licensed under the [Apache License 2.0](LICENSE).
