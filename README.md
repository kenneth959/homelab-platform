# Homelab platform: K3s, defined as code

A single-node Kubernetes (K3s) homelab that hosts around fifteen self-hosted services, from media and music to recipe planning, a fitness app and my own projects.
Everything on it is deployed through one pipeline and described in Terraform, so the whole setup can be rebuilt from scratch.

> This repository is a **write-up only**. The real configuration lives in private repositories, because it contains my network layout. Below is how it works.

## At a glance

| | |
|---|---|
| **Cluster** | K3s on one server, Traefik as ingress |
| **Deploys** | GitHub Actions → GHCR → Terraform → Kubernetes |
| **Infrastructure as code** | Terraform owns every managed workload (Deployment, Service, Ingress) |
| **Private access** | Tailscale on all my devices + Pi-hole wildcard DNS |
| **Public access** | Cloudflare Tunnel, no open ports on my router |
| **Recovery** | Separate recovery project with bootstrap scripts and runbook |

## Deploy pipeline

Every app follows the same path. New projects start from a template repository, so adding a service means filling in one config file and pushing.

```mermaid
flowchart LR
    A[git push to main] --> B[Tests<br/>GitHub-hosted runner]
    B --> C[Build image<br/>push to GHCR<br/>tag = commit SHA]
    C --> D[Terraform apply<br/>self-hosted runner on the server]
    D --> E[Deployment + Service<br/>+ Traefik Ingress]
    E --> F{Verify}
    F -->|rollout, endpoints,<br/>DNS, HTTP OK| G[✅ Live]
    F -->|anything unhealthy| H[❌ Job fails]
```

- **Pull requests** only run tests: nothing is published or deployed.
- **Immutable images**: Terraform deploys the exact commit-SHA tag, never just `latest`.
- **The deploy job verifies itself**: it fails if the rollout, service endpoints, DNS or HTTP route is unhealthy, so a green run means the app is actually reachable.
- **Docker only exists on the build runner**: not on my laptop and not on the Kubernetes node.

## How traffic reaches the services

```mermaid
flowchart TB
    subgraph Private["Private: my devices"]
        D1[Laptop / phone<br/>on Tailscale] --> DNS[Pi-hole<br/>wildcard DNS]
    end
    subgraph Public["Public: selected apps only"]
        U[Internet] --> CF[Cloudflare] --> T[Cloudflare Tunnel<br/>outbound only]
    end
    DNS --> TR[Traefik ingress]
    T --> TR
    TR --> S1[Media & music]
    TR --> S2[Recipes & fitness]
    TR --> S3[Dashboard & own apps]
```

- **Private by default.** Services are only reachable over Tailscale, resolved by one Pi-hole wildcard record. New apps need no DNS work.
- **Public on purpose.** The few public apps go through a Cloudflare Tunnel. The tunnel only makes outbound connections, so no ports are open on my network.

## Design decisions

| Decision | Why |
|---|---|
| **Terraform as the single deployment authority** | I first used Flux (GitOps) next to Terraform. Two tools owning the same workloads caused drift, so I removed Flux and made Terraform the only source of truth. |
| **Self-hosted runners scoped per repository** | Deploys run on the server itself, so no cluster credentials ever leave it or end up in GitHub secrets. |
| **Template repository for new apps** | Every project gets the same tests → image → deploy → verify flow without copy-pasting workflows. |
| **No secrets in Git** | Secrets live in Kubernetes Secrets or GitHub Secrets. Config files only hold names, ports and hostnames. |
| **Drift check** | `terraform plan -detailed-exitcode` tells me in one command whether the live cluster still matches the code. |

## Operations & recovery

- A **runbook** with the service inventory and how to restore each service.
- A separate **recovery project** with bootstrap scripts and secret templates, to rebuild the node from a clean install.
- **Verification scripts** that check rollout status and HTTP health after changes.
- Day-to-day operations are assisted by my own AI agents ([Hermes](#), write-up coming), working from the same runbooks and safety rules.

## What I learned

- One tool should own one thing. Mixing GitOps and Terraform on the same resources creates silent drift.
- A deploy isn't done when `kubectl apply` succeeds. It's done when the URL answers.
- Writing the recovery path *before* you need it is what makes a homelab boring, in the good way.

## Next steps

- Move K3s data to the larger disk.
- Add a public status page.
- Host my portfolio site on this platform, deployed by this same pipeline.

---
*Built and maintained by [Kenneth Kuipers](https://www.linkedin.com/in/kennethkuipers).*
