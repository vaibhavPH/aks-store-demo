# AKS Cluster Teardown & Recreate Guide — `aks-store-demo`

- **Status:** Draft
- **Date:** 2026-12-27
- **Applies to:** `aks-store-demo` demo (this repo)
- **Scope:** delete cluster `aks-sample-demo` + associated resources, then recreate from this repo

> **Related doc:** [`rabbitmq-upgrade-plan.md`](rabbitmq-upgrade-plan.md) describes the *in-place*
> fix (upgrade RabbitMQ 3.10 → 4.3.2) for the existing cluster. This guide is the **recreate-from-scratch**
> path, which is cleaner because the current cluster was deployed from stale manifests
> (`order-service:latest`, RabbitMQ 3.10). Recreating from this repo's pinned manifests removes
> the drift that caused the `order-service` crash loop.

---

## 0. Current state (verified 2026-12-27)

| Item | Value |
|---|---|
| Subscription | `Pay-As-You-Go` (`bf5c5763-34f9-4c8a-9d02-ca2e04506997`) |
| Cluster | `aks-sample-demo` |
| Resource group (cluster) | `aks-sample-group` (centralus) |
| Node resource group (auto) | `MC_aks-sample-group_aks-sample-demo_centralus` |
| Kubernetes version | `1.36` |
| Node pool | `nodepool1` — `Standard_DS2_v2`, 1 node, Linux, System |
| Network | `azure` (Azure CNI), network policy `none` |
| ACR | **none** for this demo (uses public images: `ghcr.io/azure-samples/*`, `mcr.microsoft.com/*`) |
| Workloads | all in `default` ns: `order-service` (crash-looping), `product-service`, `rabbitmq`, `store-front` (LoadBalancer) |

> **Namespace note:** the current (old) cluster runs everything in `default`. The recreate deploys
> into a dedicated `pets` namespace instead (the upstream README's convention) — see B.5. All Part B
> `kubectl` commands therefore use `-n pets`, **not** `default`.

> ⚠️ **Do not touch these** (they belong to a *different* project, `HelloWorldApp`):
> - Cluster `test-aks-cluster` (RG `aks-demo`)
> - ACR `testaksclusterregistry` (RG `aks-demo`)
>
> The ACR is **not** associated with `aks-store-demo` — leave it alone.

---

# Part A — Delete the existing cluster and resources

## A.1 Prerequisites

```bash
# Sign in (browser prompt) and set the correct subscription
az login
az account set --subscription "Pay-As-You-Go"     # or the subscription id above
az account show --query "{name:name, id:id}" -o table
```

## A.2 Confirm what will be deleted

```bash
# The cluster
az aks show -g aks-sample-group -n aks-sample-demo --query "{name:name, rg:resourceGroup}" -o json

# Everything in the resource group (currently ONLY the cluster)
az resource list -g aks-sample-group -o table

# The auto-created node resource group (deleted automatically with the cluster)
az group list --query "[?starts_with(name, 'MC_aks-sample-group_')].name" -o tsv
```

## A.3 Teardown

### Option 1 — delete the resource group (recommended; it contains only the cluster)

```bash
# Deletes the AKS cluster AND its node resource group (MC_aks-sample-group_aks-sample-demo_centralus)
az group delete --name aks-sample-group --yes --no-wait
```

### Option 2 — explicit cluster delete, then the (now empty) resource group

```bash
az aks delete --resource-group aks-sample-group --name aks-sample-demo --yes
# (waits ~5–10 min; the node resource group MC_... is removed automatically)

az group delete --name aks-sample-group --yes
```

### Notes

- The `store-front` **LoadBalancer** and its public IP (`172.168.20.88`) live in the node
  resource group, so they are removed automatically with the cluster — no manual cleanup needed.
- The `default` Kubernetes namespace cannot be deleted by hand; deleting the cluster removes it
  and everything in it (including the crash-looping `order-service`). This is the **old** cluster's
  namespace — the recreate in Part B uses `pets`, so don't expect these workloads to reappear in
  `default`.

## A.4 Clean up the local kubeconfig context

```bash
kubectl config delete-context aks-sample-demo          # remove the stale context
kubectl config get-contexts                             # verify it is gone
```

## A.5 Verify deletion

```bash
az aks show -g aks-sample-group -n aks-sample-demo -o none 2>&1   # expect "not found"
az group list --query "[?contains(name, 'aks-sample')].name" -o tsv   # expect empty (both RGs gone)
```

---

# Part B — Create a new AKS cluster from this repo

The new cluster reproduces the old one's size/shape but is deployed from this repo's **pinned**
manifests (`rabbitmq:4.3.2-management-alpine`, all services `2.2.0`) — no `:latest` drift.

## B.1 Prerequisites

- `az` CLI (v2.x) and `kubectl` installed.
- Signed in and on the right subscription (see A.1).

## B.2 Create the resource group

```bash
az group create --name aks-sample-group --location centralus
```

## B.3 Create the AKS cluster

```bash
az aks create \
  --resource-group aks-sample-group \
  --name aks-sample-demo \
  --node-count 1 \
  --node-vm-size Standard_DS2_v2 \
  --network-plugin azure \
  --kubernetes-version 1.36 \
  --generate-ssh-keys
```

- `--kubernetes-version 1.36` matches the old cluster; omit it to use the region's current default
  if `1.36` is no longer offered.
- `--generate-ssh-keys` creates `~/.ssh/id_rsa` if not present (safe to omit if you have keys).
- No ACR is required — the demo pulls public images. (If you later fork and build your own images,
  add `--attach-acr <name>` or create one with `az acr create` and attach it.)

## B.4 Get credentials

```bash
az aks get-credentials --resource-group aks-sample-group --name aks-sample-demo --overwrite-existing
kubectl config current-context      # should print aks-sample-demo
kubectl get nodes                   # should list 1 Ready node
```

## B.5 Deploy the app from this repo

Use the repo's self-contained all-in-one manifest (includes the `rabbitmq-secrets` Secret and the
pinned images). Run from the repo root (`D:\GarimaAndVaibhavNewProj\aks-store-demo`).

```bash
# The manifest has no namespace field, so the target namespace is chosen here.
# 'pets' matches the upstream README; 'default' also works if you prefer the old layout.
kubectl create namespace pets --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f aks-store-all-in-one.yaml -n pets
```

> Using a dedicated namespace (rather than the old cluster's `default`) also lets you later drop
> the whole app with `kubectl delete namespace pets`, and keeps the new deployment out of
> `default` where it can't be confused with leftovers.

> This deploys everything **except** `ai-service` (OpenAI). To add it, see the README's
> "Run the app with OpenAI" section.

Alternative (kustomize, same pinned images, inline RabbitMQ credentials):

```bash
kubectl apply -k kustomize/base -n pets
```

## B.6 Verify

```bash
kubectl -n pets get pods -w        # wait until all pods are Running (order-service 1/1, no crash loop)
kubectl -n pets get svc store-front -w   # wait for EXTERNAL-IP to appear

# Open the storefront in a browser
kubectl -n pets get svc store-front -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
# browse http://<EXTERNAL-IP>/
```

Spot-checks:

```bash
kubectl -n pets logs deploy/order-service --tail=20
#   expect: connected to RabbitMQ at rabbitmq:5672, queue "orders" declared

kubectl -n pets get pod -l app=rabbitmq -o jsonpath='{.items[0].spec.containers[0].image}'
#   expect: rabbitmq:4.3.2-management-alpine
```

## B.7 Optional — tear the new cluster down later

```bash
az group delete --name aks-sample-group --yes --no-wait
```

---

## Gotchas recap

1. **Correct subscription first.** `az account set --subscription "Pay-As-You-Go"` before every
   destructive step.
2. **Don't delete `test-aks-cluster` or `testaksclusterregistry`** — they belong to `HelloWorldApp`.
3. **The only ACR is unrelated** to this demo; leave `testaksclusterregistry` alone.
4. **Deleting the resource group also deletes the node RG + LoadBalancer public IP** — no orphaned
   resources.
5. **`default` namespace can't be deleted** — cluster deletion is the way to fully remove it.
6. **The new deployment lives in `pets`, not `default`** — the old cluster used `default`; every
   Part B `kubectl` command must pass `-n pets` (or your chosen namespace).
