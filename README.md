# KubeQuest — Sailing Through the Clouds

Epitech MSc Pro 2027 · T-CLO-901-PAR-9-1 · Team of 4

## What this is

We're building a fully-equipped Kubernetes cluster on 3 dedicated AWS nodes: not just hosting an app, but the management and observability tooling around it (dashboard, monitoring, logging, GitOps). With everything provisioned reproducibly with Ansible, secured with OIDC + an admission policy, and deployed the whole way through GitOps.

## How we work

- **Protected learning time.** Before anyone touches their assigned piece for real, they get dedicated time to actually understand it — not just copy commands from a tutorial. That time is scheduled, not squeezed in around building.
- **Understanding over speed.** The final defense tests whether we understand Kubernetes itself, not just whether the cluster runs. If a shortcut would leave someone unable to explain their piece, we don't take it.

## Architecture

Full diagrams (cluster layout, traffic paths, GitOps flow, rollout mechanism, and every tech choice with a plain-language "why"): **[Reference Architecture](https://whimsical.com/cia547/kubekuby-FdNqP5i9U6GAwjxE3WtCyR)**

At a glance, the platform is six jobs wrapped by two cross-cutting concerns, sitting on three physical nodes:

| Job     | Tool                                 |
| ------- | ------------------------------------ |
| Expose  | Traefik (Gateway API) + cert-manager |
| Manage  | Headlamp                             |
| Observe | kube-prometheus-stack                |
| Log     | Loki + Grafana Alloy                 |
| Ship    | Argo CD                              |
| Store   | Harbor + EFS-backed PVC              |

Wrapping all six: **Identity** (dex + Keycloak, OIDC on every tool and the API server) and **Security** (Sealed Secrets, a native `ValidatingAdmissionPolicy`).

## Repository structure

A clean split between infrastructure and application concerns, each with its own GitOps repository has been implemented. We're therefore have **two repos**: this repo which is the `infra-repo` (docs, Ansible, and everything Argo CD reconciles for the platform) and `app-repo` (see: [Kube_App](kube-app)) is separate and holds the app's Helm chart + GitOps config.

**This repo's proposed layout** (starting point for the kickoff meeting, not final):

```
T-CLO-901-PAR-9-1-kube-5/          # this repo = infra-repo
├── README.md
├── ansible/                  # provisions the 3 nodes — runs BEFORE any of the below exists
│   ├── inventory/
│   ├── playbooks/
│   │   └── site.yml
│   └── roles/
├── argocd/
│   ├── bootstrap/
│   │   └── root-app.yaml      # the one Application applied during bootstrap — "app of apps"
│   ├── apps/                  # Argo CD Applications watched by root-app
│   │   ├── test/              # temporary Argo CD synchronization test
│   │   │   └── dev-test.yaml
│   │   ├── networking.yaml
│   │   ├── identity.yaml
│   │   ├── observability.yaml
│   │   ├── logging.yaml
│   │   ├── dashboard.yaml
│   │   ├── security.yaml
│   │   ├── registry.yaml
│   │   └── storage.yaml
│   └── components/
│       ├── networking/           # EXPOSE — Traefik, cert-manager, Cilium
│       │   ├── base/
│       │   │   └── kustomization.yaml
│       │   └── overlays/
│       │       ├── dev/
│       │       │   └── kustomization.yaml
│       │       └── prod/
│       │           └── kustomization.yaml
│       ├── identity/              # IDENTITY — dex, Keycloak
│       ├── observability/         # OBSERVE — kube-prometheus-stack
│       ├── logging/               # LOG — Loki + Grafana Alloy
│       ├── dashboard/             # MANAGE — Headlamp
│       ├── security/              # SECURITY — Sealed Secrets, admission policy
│       ├── registry/              # STORE (images) — Harbor
│       └── storage/               # STORE (data) — EFS CSI driver, StorageClass
│           # each component/* follows the same base/ + overlays/dev/ + overlays/prod/ pattern
```

`ansible/` sits outside every path Argo CD is ever pointed at (`argocd/bootstrap/`, `argocd/apps/`, `argocd/components/`) — Argo CD only syncs the exact path each `Application` names, never the whole repo, so the two coexist safely.

Three ideas worth keeping even if the folder names change:

- **`ansible/` runs first, alone.** Nothing else in this repo exists until it's done — there's no Argo CD, no cluster, until `site.yml` finishes.
- **`bootstrap/` vs `apps/`** — only `root-app.yaml` is applied during bootstrap; it points at the selected application directory, and every child Application is created _by_ Argo CD from there. One bootstrap step, then the repo manages itself.
- **`base/` + `overlays/`** — every component is defined once in `base/`, while `overlays/dev/` and `overlays/prod/` contain environment-specific values such as URLs, replica counts, and resource settings. 

`app-repo`'s layout is still TBD — Questions: does it need the app's source code, or just the Helm chart + GitOps config for an app that lives elsewhere?

## Environment access

Quick reference — full details in [`Project Wiki: AWS Access Runbook`](https://github.com/CherryClairette/Kube_Infra/wiki/IV.-AWS-Access-Runbook):

- Access via Epitech's AWS IAM Identity Center portal, role `kubequest2-student`
- No SSH keys by default — connect through **AWS SSM Session Manager** (console or CLI)
- `kube-1` has the stable public IP; `kube-2`/`kube-3` are private-only
- Shared storage at `/mnt/efs` on all three nodes — **20 GB hard limit**, becomes read-only if exceeded
- Only ports **80/443** are open inbound — worth confirming early how Traefik binds to those from a NodePort setup
- Instances auto-shutdown daily at **9 PM Paris time**; restart anytime

## Access to the applications

Applications and services reachable from a web browser:

| Service / App | Description | Link |
|---------------|-------------|------|
| Argo CD UI | GitOps dashboard: status of every deployed application | https://argocd.13.135.22.141.sslip.io |
| Keycloak | IdP (Identity Provider) for SSO (Single Sign-On) | https://keycloak.13.135.22.141.sslip.io |
| Harbor | Kubernetes registry to store and manage container images and other artifacts | https://harbor.13.135.22.141.sslip.io |
| Test app | Temporary test application (`whoami`) that checks the whole chain | https://app.13.135.22.141.sslip.io |
| sample-app-master | The project's application | TBD |

> [!NOTE]
> Hostnames are built from the public IP of `kube-1` (`13.135.22.141`) with [sslip.io](https://sslip.io), which resolves any name containing an IP to that IP. If that IP changes, the hostnames change with it.

## Roadmap

- [x] Architecture, tech stack, and initial project plan drafted
- [x] Team kickoff meeting — walk the architecture, assign ownership, lock the working schedule
- [x] Follow Up # 1: present architecture, tech choices, and plan (no working cluster required yet)
- [x] Cluster provisioning (Ansible)
- [ ] Platform layer (the 6 jobs above)
- [ ] App conversion + GitOps deployment
- [ ] Follow Up # 2 (End of November 2026)
- [ ] Follow Up # 3
- [ ] Keynote (Feburary 2027)

## References

- [`kube-project.pdf`](./kube-project.pdf) — the brief (not tracked in git)
- [`KubeQuest2 - User Guide_0923.pdf`](./KubeQuest2%20-%20User%20Guide_0923.pdf) — AWS environment access (not tracked in git)
- [Reference Architecture](https://whimsical.com/cia547/kubekuby-FdNqP5i9U6GAwjxE3WtCyR) — diagrams
- [Project's Wiki generic and technical documentation](https://github.com/CherryClairette/Kube_Infra/wiki)
