# multisite-k3s-platform
# Multi-Site Kubernetes Platform (k3s + WireGuard + ArgoCD)

A two-site lab running on VMware Workstation. Each site has its own router and a single-node k3s cluster. The sites are joined by a WireGuard VPN, and ArgoCD deploys applications to both clusters from this Git repository (GitOps).

## Architecture

```
Site A                                   Site B
10.1.0.0/24                              10.2.0.0/24

 k3s-a (10.1.0.11)                        k3s-b (10.2.0.11)
   |  ArgoCD runs here                      |
 router-a (10.1.0.1)  <== WireGuard ==>  router-b (10.2.0.1)
   tunnel 10.99.0.1                         tunnel 10.99.0.2
```

| VM | Role | IP |
|----|------|----|
| router-a | Site A gateway, NAT, WireGuard | 10.1.0.1 |
| k3s-a | k3s cluster + ArgoCD | 10.1.0.11 |
| router-b | Site B gateway, NAT, WireGuard | 10.2.0.1 |
| k3s-b | k3s cluster | 10.2.0.11 |

## How it works

- **Routers:** Ubuntu Server with IP forwarding and NAT (MASQUERADE).
- **VPN:** WireGuard tunnel between router-a and router-b. Each site's subnet is routed through it.
- **Clusters:** k3s on each site.
- **GitOps:** ArgoCD on k3s-a has two Applications, `nginx` (k3s-a) and `nginx-b` (k3s-b). Both read `apps/nginx` from this repository and sync automatically (prune and self-heal enabled). k3s-b is registered in ArgoCD as a remote cluster.

## Repository layout

```
apps/nginx/deployment.yaml   nginx Deployment
apps/nginx/service.yaml      nginx Service
```

## Tests performed

- k3s-a can ping and reach the k3s-b API (10.2.0.11) across the VPN.
- Changing `replicas` from 1 to 2 in this repository created a second pod on both clusters automatically.
- Deleting a pod on k3s-a caused Kubernetes to recreate it within seconds.
- Extra pods created by hand on k3s-a were removed by ArgoCD self-heal.

## Notes

- No keys, passwords or kubeconfig files are stored in this repository. WireGuard keys and cluster credentials stay on the VMs.
- The lab runs on a laptop with 8 GB RAM, so VMs are kept small.
- `ansible/` contains an inventory and three playbooks: `routers.yml` checks the router baseline, `routers-setup.yml` builds netplan, IP forwarding, NAT and the WireGuard config (keys are read from each router and never stored in the repo), and `k3s.yml` installs k3s on both clusters. Check-mode against the running lab reports no changes. The ArgoCD install and cluster registration are still done by hand.
## Self-Healing Operations

The platform recovers from common failures automatically, in three layers:

1. **Built-in (Kubernetes):** liveness/readiness probes restart or isolate unhealthy pods, HPA scales on load, PodDisruptionBudget keeps at least one replica during node drains.
2. **Watchdog (CronJob, every minute):** deletes failed/evicted pods and rolls back deployments whose rollout is stuck (`ProgressDeadlineExceeded`). It only acts on namespaces labelled `self-healing=enabled`, so each team opts in.
3. **Node level:** K3s runs under systemd with automatic restart.

Deploy: `kubectl apply -f k8s/self-healing/self-healing.yaml`
Opt a team in: `kubectl label namespace <team> self-healing=enabled`
Logs: `kubectl logs -n self-healing <pod-name>`

### Verified tests
- Pod deleted: Kubernetes recreated both replicas within ~40 seconds.
- Bad image (`nginx:does-not-exist`): watchdog logged `DETECTED ... ProgressDeadlineExceeded` and `HEALED ... action=rollback`; deployment returned to `nginx:1.27`.
