# Table of Contents

- [About the Project](#about-the-project)
- [Architecture](#architecture)
- [Logic](#logic)
- [Usage](#usage)
  - [Via Ansible (main method)](#via-ansible-main-method)
  - [Manual method for debugging and local runs without Ansible](#manual-method-for-debugging-and-local-runs-without-ansible)
- [Implemented DevSecOps Practices](#implemented-devsecops-practices)
  - [Security, linting, and validation](#security-linting-and-validation)
    - [.yamllint.yml](#yamllintyml)
    - [policy/argocd/*.rego](#policyargocdrego)
    - [.gitleaks.toml](#gitleakstoml)
    - [.pre-commit-config.yaml](#pre-commit-configyaml)

---

# About the Project

This project is a GitOps repository with Argo CD applications (`Application`) for the [`health-api`](https://github.com/vikgur/health-api-for-microservice-stack-english-vers) service.

It manages two environments:
- **stage** — auto-sync for testing production configurations.
- **prod** — manual sync or through a gate (e2e/CI/CD).

The repository does not contain the service itself, only declarative instructions for Argo CD on where and how to deploy it.  
Manifests are isolated by environment (`apps/stage`, `apps/prod`) and are scalable via `ApplicationSet`.

[DevSecOps practices](#implemented-devsecops-practices) implemented: yamllint, kubeconform, gitleaks, OPA (Rego).

> The repository is part of the production infrastructure and is managed exclusively through Git and Argo CD.

---

# Architecture

* `apps/stage/health-api.yaml` — Argo CD Application for stage
* `apps/prod/health-api.yaml` — Argo CD Application for prod
* `applicationset.yaml` — template generator (optional)
* `kustomization.yaml` — Argo CD entry point
* `overlays/stage/kustomization.yaml` — overlay for stage
* `overlays/prod/kustomization.yaml` — overlay for prod
* `.pre-commit-config.yaml` — yamllint, kubeconform, gitleaks, prettier
* `.gitignore` — excludes vault, retry files, and artifacts

---

# Logic

* `stage` — auto-sync, full testing with production values
* `prod` — manual sync or via e2e-gate
* `kustomization.yaml` includes both environments for Argo CD

---

# Usage

## Via Ansible (main method)

```bash
ansible-playbook -i inventories/stage playbook.yaml -e env=stage
ansible-playbook -i inventories/prod playbook.yaml -e env=prod
```

The playbook from [`ansible-gitops-bootstrap-health-api`](https://github.com/vikgur/ansible-gitops-bootstrap-health-api-english-vers) automatically applies all manifests from this repository.
It uses the `argocd-apps` role, which configures Argo CD applications for `stage` and `prod`.

> The roles include idempotent logic: safe to rerun without breaking state.

---

## Manual method for debugging and local runs without Ansible

**Directly apply `Application` manifests:**

```bash
kubectl apply -f apps/stage/health-api.yaml -n argocd
kubectl apply -f apps/prod/health-api.yaml -n argocd
```

**Via `kustomize` (if you need to build everything at once, e.g., for local `kind`/`minikube`):**

Apply everything:

```bash
kustomize build . | kubectl apply -f -
```

Stage only:

```bash
kustomize build overlays/stage | kubectl apply -f -
```

Prod only:

```bash
kustomize build overlays/prod | kubectl apply -f -
```

---

# Implemented DevSecOps Practices

This repository integrates a set of DevSecOps tools to ensure the quality and security of GitOps manifests.

Since the repository contains only Argo CD CRD manifests (`Application`), validators and policies relevant to this structure were chosen (e.g., `checkov` is not used to avoid false positives).

## Security, linting, and validation

### `.yamllint.yml`

**Purpose:**  
Checks YAML syntax and style.  
Prevents formatting errors and enforces a consistent standard.

---

### `policy/argocd/*.rego`

**Purpose:**  
OPA policies for Argo CD `Application`.  
They prohibit:
- usage of `tag: latest`,
- missing `resources.requests.cpu`,
- other potentially unsafe patterns in `Application`.

---

### `.gitleaks.toml`

**Purpose:**  
Scans commits and files for secrets.  
Prevents leaks of tokens, passwords, and other sensitive data into Git.

---

### `.pre-commit-config.yaml`

**Purpose:**  
Runs checks automatically before commit (`yamllint`, `kubeconform`, `gitleaks`, `opa`).  
Helps detect issues before changes reach the repository.

---

> As a result, basic DevSecOps coverage is ensured: from YAML syntax and validation to secret scanning and security policies at the Argo CD level.
