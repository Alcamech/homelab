# homelab

Sanitized manifests for my personal OpenShift homelab. This is a **showcase** of what I run — the live cluster is managed via GitOps from a private repo, so values like the cluster domain, NFS host, and any secrets are placeholders here.

## What's running

| App | Purpose | Storage |
|---|---|---|
| Syncthing | Cross-device file sync, replacing cloud sync for personal data | NFS-backed RWX PV (1.7 TiB) on the NAS |
| Excalidraw | Self-hosted virtual whiteboard for diagrams and sketches | Stateless (drawings saved locally in browser) |

## Architecture

```mermaid
flowchart LR
    git["GitHub<br/>(private gitops repo)"]
    nas[("TrueNAS<br/>ZFS pool")]

    subgraph cluster["OpenShift Cluster"]
        direction TB
        argocd["ArgoCD<br/>(openshift-gitops ns)"]
        subgraph homelab["namespace: homelab"]
            direction TB
            route["Route<br/>(edge TLS)"]
            svc["Service<br/>(NodePort)"]
            deploy["Deployment<br/>syncthing"]
            pvc["PVC<br/>(RWX, 1.7 TiB)"]
            route --> svc --> deploy --> pvc

            ex_route["Route<br/>(edge TLS)"]
            ex_svc["Service<br/>(ClusterIP)"]
            ex_deploy["Deployment<br/>excalidraw"]
            ex_route --> ex_svc --> ex_deploy
        end
        argocd -. syncs .-> homelab
    end

    git -- "git pull" --> argocd
    pvc -- NFS --> nas
```

## Stack

- **Cluster:** OpenShift on bare metal
- **GitOps:** OpenShift GitOps (ArgoCD) — auto-sync, self-heal, prune
- **Storage:** TrueNAS over NFS, exported as RWX PersistentVolumes
- **Ingress:** OpenShift Routes with edge TLS termination

## Layout

```
syncthing/
  deployment.yaml   # Container, env vars, volume mount
  service.yaml      # NodePort service: Web UI / sync / discovery
  route.yaml        # OpenShift Route → Web UI (edge TLS)
  storage.yaml      # NFS-backed PV + PVC (1.7 TiB, RWX, Retain)
excalidraw/
  configmap.yaml    # Non-root nginx config (port 8080, /tmp paths)
  deployment.yaml   # Stateless rootless Deployment (restricted-v2 SCC)
  service.yaml      # ClusterIP service on port 8080
  route.yaml        # OpenShift Route → HTTP (edge TLS, HTTPS redirect)
```

## Notes

- This repo is **not** the live source of truth — ArgoCD pulls from a separate private repo. Keeping the public copy sanitized lets me share the architecture without leaking internal hostnames or attack surface.
- `image: syncthing/syncthing:latest` would be pinned to a digest in production. Acceptable trade-off for a personal homelab; auto-updates are convenient and the blast radius is small.
- NodePorts are used instead of a LoadBalancer because the cluster sits behind a single edge router that does port-forwarding for the sync ports.
