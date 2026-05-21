# homelab

Sanitized manifests for my personal OpenShift homelab. This is a **showcase** of what I run — the live cluster is managed via GitOps from a private repo, so values like the cluster domain, NFS host, and any secrets are placeholders here.

## What's running

| App | Purpose | Storage |
|---|---|---|
| Syncthing | Cross-device file sync, replacing cloud sync for personal data | NFS-backed RWX PV (1.7 TiB) on the NAS |

## Architecture

```
                     ┌─────────────────────────────┐
                     │   OpenShift cluster (bare    │
                     │   metal / homelab)           │
                     │                              │
   ArgoCD ◀── git ──┤   ┌──────────────────────┐   │
   (OpenShift       │   │ namespace: homelab    │   │
    GitOps)         │   │  ┌────────────────┐   │   │
                     │   │  │ Deployment:    │   │   │
                     │   │  │   syncthing    │───┼───┼─── Route (TLS edge)
                     │   │  └────────────────┘   │   │      → public web UI
                     │   │         │              │   │
                     │   │         │ PVC (RWX)    │   │
                     │   └─────────┼──────────────┘   │
                     │             │                   │
                     └─────────────┼───────────────────┘
                                   │ NFS
                                   ▼
                            ┌────────────┐
                            │   NAS      │
                            │ (ZFS pool) │
                            └────────────┘
```

## Stack

- **Cluster:** OpenShift on bare metal (single-node + worker nodes)
- **GitOps:** OpenShift GitOps (ArgoCD) — auto-sync + self-heal + prune
- **Storage:** TrueNAS over NFS, exported as RWX PersistentVolumes
- **Ingress:** OpenShift Routes with edge TLS termination

## Layout

```
syncthing/
  deployment.yaml   # Syncthing container, env vars, volume mount
  service.yaml      # NodePort service exposing Web UI / sync / discovery ports
  route.yaml        # OpenShift Route → Web UI (edge-terminated TLS)
  storage.yaml      # NFS-backed PV + PVC (1.7 TiB, RWX, Retain)
```

## Notes

- This repo is **not** the live source of truth — ArgoCD pulls from a separate private repo. Keeping the public copy sanitized lets me share the architecture without leaking internal hostnames or attack surface.
- `image: syncthing/syncthing:latest` would be pinned to a digest in production. Acceptable trade-off for a personal homelab; auto-updates are convenient and the blast radius is small.
- NodePorts are used instead of a LoadBalancer because the cluster sits behind a single edge router that does port-forwarding for the sync ports.

## Adapting

Search for these placeholders and replace with your values:

- `syncthing.apps.example.com` — your cluster's apps wildcard domain
- `nas.lan` — your NFS server hostname or IP
- `/mnt/storage/syncthing` — your NFS export path
