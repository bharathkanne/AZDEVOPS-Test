# Fleet Ops — DevSecOps & GitOps Reference Lab

An end-to-end CI/CD, DevSecOps, and GitOps pipeline built with **TypeScript, TanStack Start, Vite, Azure DevOps, Kubernetes, and Argo CD**.

---

## Architecture Flow

```mermaid
flowchart LR
    GH["GitHub Repo"] -->|Push| CI["Stage 1: CI & Security Scans<br/>Semgrep • SCA • MSDO • Trivy"]
    CI -->|Push Tag| ACR["Azure Container Registry"]
    CI --> Verify["Stage 2: Verify Artifact"]
    Verify --> Dev["Stage 3: Dev GitOps Commit"]
    Dev --> DAST["Stage 4: OWASP ZAP DAST"]
    DAST -->|Approval| Prod["Stage 5: Prod GitOps Commit"]

    KV["Azure Key Vault"] -.->|Secrets & Paths| Dev & Prod
    Dev & Prod -->|Update newTag| GH
    GH -->|Auto-Sync| Argo["Argo CD"]
    ACR -->|Pull Image| K8s["Kubernetes (Dev :30081 | Prod :30080)"]
    Argo --> K8s
```

---

## Tech Stack

* **App:** TypeScript, TanStack Start, Vite, Nitro (`node-server` on port `3000`)
* **CI/CD:** Azure DevOps modular YAML templates on a self-hosted `Default` agent
* **Security:** Semgrep (SAST), SCA, Microsoft Security DevOps (MSDO), Trivy, OWASP ZAP (DAST)
* **Secrets & Registry:** Azure Key Vault (`fleetapp-kv-rdj`) + Azure Container Registry (`azuredevopsrdj.azurecr.io`)
* **Kubernetes & GitOps:** Kustomize (`base`, `overlays/dev`, `overlays/prod`) + Argo CD

---

## Repository Structure

```text
├── src/                        # Application source code
├── test.Dockerfile             # Multi-stage production Dockerfile
├── azure-pipelines.yml         # Pipeline entrypoint
├── templates/                  # CI, Verify, Deploy (GitOps), DAST & Cleanup YAML templates
└── k8s/
    ├── base/                   # Base Deployment (probes & limits), Service & PVC
    └── overlays/
        ├── dev/                # Dev namespace (1 replica, NodePort 30081)
        └── prod/               # Prod namespace (2 replicas, NodePort 30080)
```

---

## Pipeline Stages

1. **CI & Security Scans:** Builds the app, runs Semgrep, SCA, MSDO, and Trivy scans, pushes `$(Build.BuildId)` to ACR, and publishes scan reports.
2. **Artifact Verification:** Validates `image-manifest.json` before deployment.
3. **Deploy Dev (GitOps):** Pulls `GIT-PAT` and `DEV-GIT-MANIFEST-PATH` from Key Vault and updates `k8s/overlays/dev/kustomization.yaml`.
4. **Staging DAST:** Runs an active OWASP ZAP scan against the live Dev environment.
5. **Deploy Prod (GitOps):** After manual approval, updates `k8s/overlays/prod/kustomization.yaml` for Argo CD to sync into Production.

---

## Run Locally with Docker

```bash
docker build -f test.Dockerfile -t fleet-app:local .
docker run -d --name fleet-app-local -p 3000:3000 fleet-app:local
curl -I http://localhost:3000/login
```

---

## Key Features

* **Zero Hardcoded Secrets:** Credentials and manifest paths are injected at runtime from Azure Key Vault.
* **Zero-Downtime Rollouts:** Enforced via `maxUnavailable: 0`, HTTP `readinessProbe`/`livenessProbe` (`/login:3000`), and CPU/memory resource limits.
* **Self-Healing & Cleanup:** Argo CD reverts cluster drift automatically, and a scheduled pipeline prunes old Docker images on the self-hosted agent.
