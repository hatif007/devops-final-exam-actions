# Flask CI/CD & DevSecOps | DevOps Capstone

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Trivy](https://img.shields.io/badge/Trivy-security-blue) ![GitOps](https://img.shields.io/badge/GitOps-F05032?logo=git&logoColor=white)

## Overview

A hands-on DevOps capstone developed during professional training at John Bryce. This repository owns the Flask application, CI workflows, container image delivery, and automated promotion of desired deployment configuration across DEV, QA and PRD. Kubernetes deployment configuration lives in the companion [GitOps repository](https://github.com/hatif007/devops-final-exam-gitops).

```mermaid
flowchart TD
    A[PR or push to dev] --> B[Install dependencies]
    B --> C[Pytest]
    B --> D[Flake8]
    B --> E[Bandit]
    C --> F[Docker build and image artifact]
    D --> F
    E --> F
    F --> G[Trivy scan]
    G --> H{Push to dev?}
    H -->|No| I[PR validation only]
    H -->|Yes| J[Publish to Docker Hub]
    J --> K[Update DEV tag in GitOps]
    K --> L[Promotion workflow]
    L --> M[Update QA tag if needed]
    M --> N[Helm lint, template and Kubeconform]
    N --> O{QA success and matching tag?}
    O -->|No| P[Stop PRD promotion]
    O -->|Yes| Q[Recheck current QA tag]
    Q --> R[Update PRD tag if needed]
    R --> S[Argo CD reconciles GitOps state]
    N -.-> T[JSON artifact and Slack reporting]
```

## Engineering highlights

- Parallel test, lint and static security jobs gate the container build.
- A Docker image archive is transferred between CI jobs using GitHub Actions artifacts.
- Pull requests targeting `dev` validate changes without publishing images.
- Successful pushes to `dev` publish `hatif007/devops-final-exam:github-<run-number>` and update the DEV values file using `yq`.
- A reusable QA workflow renders and validates Helm manifests and records the tested tag and check outcomes in `qa-report.json`.
- The default-branch promotion workflow checks QA success, candidate identity and the current QA tag before updating PRD.
- Slack reporting is configured for promotion status and QA results.
- A separate manually triggered PRD workflow checks Minikube, Kubernetes rollout and HTTP response using a Windows self-hosted runner.

## Repository layout

```text
.github/workflows/
  flask-ci.yaml       # Application CI and DEV image delivery
  cd-promotion.yaml   # QA and PRD promotion
  qa-tests.yaml       # Reusable manifest validation
  prd-e2e.yaml        # Manual PRD rollout and HTTP checks
  hello.yaml          # Initial workflow exercise (main)
  runner-test.yaml    # Runner exercise (main)
app.py
tests/test_app.py
Dockerfile
requirements.txt
README.md
```

## Workflow reference

| Workflow | Trigger / responsibility |
|---|---|
| [CI](https://github.com/hatif007/devops-final-exam-actions/blob/dev/.github/workflows/flask-ci.yaml) | PRs and pushes to `dev`; publish only on push |
| [Promotion](https://github.com/hatif007/devops-final-exam-actions/blob/main/.github/workflows/cd-promotion.yaml) | Successful completion of `flask-app` on `dev` |
| [QA validation](https://github.com/hatif007/devops-final-exam-actions/blob/main/.github/workflows/qa-tests.yaml) | Reusable workflow; Helm lint, template, Kubeconform and report |
| [PRD E2E](https://github.com/hatif007/devops-final-exam-actions/blob/main/.github/workflows/prd-e2e.yaml) | Manual dispatch; self-hosted `minikube-qa` runner |

The PRD E2E workflow is independent of automatic promotion; it is not a mandatory promotion gate. The companion GitOps repository also defines a PRD PostSync HTTP smoke-test Job.

## Branch strategy

`main` is the default branch; `dev` is the application CI integration branch. Feature branches retain earlier stages of the capstone: `feature/first-workflow`, `feature/hello-actions`, `feature/flask-ci`, `feature/code-quality`, `feature/docker-ci`, and `feature/docker-versioning`.

At the December 9, 2026 review, `main` and `dev` had diverged. The `main` promotion workflow includes an additional current-QA-tag verification step absent from `dev`. Review and reconcile these differences before merging; do not blindly overwrite the guard.

## Run locally

Prerequisites: Git and Docker.

```bash
git clone https://github.com/hatif007/devops-final-exam-actions.git
cd devops-final-exam-actions
docker build -t flask-devops-app .
docker run --rm -p 8082:8082 flask-devops-app
```

From another terminal:

```bash
curl -f http://localhost:8082/
curl -f http://localhost:8082/online
```

Expected `/online` response (HTTP 200):

```json
{"status":"online","application":"alive"}
```

## Local quality checks

Use Python 3.14 to match CI (the current Dockerfile uses Python 3.13-slim).

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pytest tests/test_app.py -v
python -m flake8 app.py tests/ --ignore=E302,E305,E303,E271,W292,W293
python -m bandit -r app.py tests/ --severity-level high
```

On Windows PowerShell, activate with `.\.venv\Scripts\Activate.ps1` instead. These are example commands derived from the workflow; no new local execution is claimed.

## Security and release integrity

Trivy reports HIGH and CRITICAL OS/library findings, ignores unfixed vulnerabilities and is configured with exit code `0`. Findings alone therefore do not block publishing. Registry, GitOps and Slack credentials are referenced through GitHub Actions secrets. Do not commit their values.

QA validates manifests, not the live QA endpoint. The tested tag is checked before PRD promotion, but the image is not pinned by digest and the QA report does not pin the exact GitOps commit. The Slack job can fail before sending a notification if its expected artifact is absent.

## Follow a release

The existing project documentation records the following release trail for `github-67`:

| Stage | Reference |
|---|---|
| CI | [Run #67](https://github.com/hatif007/devops-final-exam-actions/actions/runs/46232775308) |
| Promotion | [Run #26](https://github.com/hatif007/devops-final-exam-actions/actions/runs/46232908812) |
| DEV | [Configuration commit](https://github.com/hatif007/devops-final-exam-gitops/commit/2481eeb593014d4733d262359e64e1ce9cd373d3) |
| QA | [Configuration commit](https://github.com/hatif007/devops-final-exam-gitops/commit/e6a4efb35d8e6c7b8b8d4d201a747d846ecce182) |
| PRD | [Configuration commit](https://github.com/hatif007/devops-final-exam-gitops/commit/d610f7bd9924d5a84fa4928326fedc69ebdfb5a5) |

All three environment values files referenced `github-67` at review time. The links above are retained from the existing documentation; historical run outcomes were not independently revalidated during this review. A Git update alone does not establish a successful live deployment.

## Next improvements

- Reconcile branch differences while retaining the QA version guard.
- Align CI and container Python versions.
- Record the GitOps commit and immutable image digest in QA evidence.
- Add live QA endpoint validation and explicit promotion concurrency controls.
- Enforce a documented vulnerability policy and make Slack failure reporting resilient to missing artifacts.

## Author

**Yoav Barel** — Junior DevOps Engineer candidate | John Bryce DevOps training

[GitHub profile](https://github.com/hatif007) · [Companion GitOps repository](https://github.com/hatif007/devops-final-exam-gitops)
