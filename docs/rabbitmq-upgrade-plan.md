# RabbitMQ Upgrade Plan — 3.10 → 4.3.2

- **Status:** Alternative path — the chosen recovery is to recreate the cluster (see note below)
- **Date:** 2026-12-27
- **Cluster:** `aks-sample-demo` (resource group `aks-sample-group`)
- **Namespace:** `default`
- **Incident:** `order-service` pod crash-looping (`order-service-c676f6cf-b8gmh`, exit code 1, 16+ restarts)

> **Note:** The chosen recovery path is now to **delete and recreate the cluster** — see
> [`aks-cluster-recreate-guide.md`](aks-cluster-recreate-guide.md). This document is retained as the
> *in-place* fix (upgrade RabbitMQ 3.10 → 4.3.2) in case the existing cluster is kept instead.

---

## 1. Summary

The `order-service` pod cannot start because it now speaks **AMQP 1.0** to RabbitMQ and relies on RabbitMQ's **AMQP 1.0 management node (`/management`)** to declare its queue. The deployed broker is **RabbitMQ 3.10**, which predates that feature and rejects the request. The fix is to **upgrade RabbitMQ to 4.x** (this repo already targets `rabbitmq:4.3.2-management-alpine`).

The change is a **version re-alignment, not a code change**: the manifests in this repo already describe the correct (4.3.2) state, but the live cluster is still running the older manifests.

---

## 2. Root cause (evidence chain)

1. **Pod crash** — the container exits with code 1 and Fastify reports its RabbitMQ plugin never became ready:
   ```
   FastifyError: Plugin did not start in time: 'messagequeue-auto-0'.
   You may have forgotten to call 'done' function or to resolve a Promise
   ```

2. **Broker rejects the queue declaration** — RabbitMQ logs show the connection *authenticates* successfully, then fails on the `/management` attach:
   ```
   AMQP 1.0 connection: user 'username' authenticated and granted access to vhost '/'
   Closing session ... Attach rejected: {unknown_destination, "/management"}
   ```

3. **The client targets `/management`** — `src/order-service/plugins/messagequeue.js` uses
   `rabbitmq-amqp-js-client` (AMQP 1.0) and calls `conn.management().declareQueue(...)`,
   which is RabbitMQ's AMQP 1.0 management extension.

4. **The library requires RabbitMQ 4.x** — `rabbitmq-amqp-js-client` README states
   *"This library is meant to be used with RabbitMQ `4.x`."*

5. **The deployed broker is 3.10** — the running Deployment uses
   `mcr.microsoft.com/mirror/docker/library/rabbitmq:3.10-management-alpine`, whose
   `rabbitmq_amqp1_0` plugin does not implement the `/management` node.

6. **Why it regressed** — `order-service` was deployed with `image: ghcr.io/azure-samples/aks-store-demo/order-service:latest`
   and `imagePullPolicy: Always`, so a newer image (now requiring RabbitMQ 4.x) was pulled
   while the RabbitMQ deployment stayed pinned to 3.10. The `product-service` and `store-front`
   pods are unaffected because they do not use RabbitMQ.

The repository already contains the fix. Commit `8e10a0f` is titled:

> `refactor: update RabbitMQ to version 4.3.2 and remove unnecessary plugins configuration since as of RabbitMQ 4.x.x AMQP 1.0 is natively supported`

---

## 3. Current vs. target state

| Resource | Deployed (stale) | Target (this repo, `kustomize/base/`) |
|---|---|---|
| RabbitMQ kind | `Deployment` | `StatefulSet` |
| RabbitMQ image | `mcr.microsoft.com/mirror/docker/library/rabbitmq:3.10-management-alpine` | `rabbitmq:4.3.2-management-alpine` |
| Plugins ConfigMap | `rabbitmq-enabled-plugins` (`rabbitmq_management`, `rabbitmq_prometheus`, `rabbitmq_amqp1_0`) | none (AMQP 1.0 is native in 4.x) |
| RabbitMQ probes | none | startup/readiness/liveness (TCP 5672) |
| order-service image | `order-service:latest` + `imagePullPolicy: Always` | `order-service:2.2.0` (pinned) |
| order-service probes | none | startup/readiness/liveness (HTTP `/health`) |
| order-service init image | `busybox` (latest) | `busybox:1.37.0` |

---

## 4. Upgrade procedure

### 4.1 Pre-flight

```bash
# Confirm you are targeting the right cluster
kubectl config current-context

# Record current state for rollback
kubectl -n default get deploy rabbitmq -o yaml > rabbitmq-3.10-backup.yaml
kubectl -n default get configmap rabbitmq-enabled-plugins -o yaml > rabbitmq-plugins-backup.yaml

# Optional: pause the crash loop while you work
kubectl -n default scale deploy order-service --replicas=0
```

### 4.2 Option A — redeploy RabbitMQ from this repo (recommended)

This brings RabbitMQ to 4.3.2 and removes the obsolete plugins ConfigMap, matching the
repo's known-good manifest (which also adds health probes).

```bash
# From the repo root (D:\GarimaAndVaibhavNewProj\aks-store-demo)

# 1. Remove the outdated Deployment + plugins ConfigMap
#    (kind changes Deployment -> StatefulSet, so they cannot be applied in-place)
kubectl -n default delete deploy rabbitmq
kubectl -n default delete configmap rabbitmq-enabled-plugins

# 2. Apply the current RabbitMQ StatefulSet + Service
kubectl -n default apply -f kustomize/base/rabbitmq.yaml
kubectl -n default rollout status statefulset/rabbitmq --timeout=240s

# 3. (Recommended) Pin order-service to 2.2.0 to stop the :latest drift that caused this
kubectl -n default apply -f kustomize/base/order-service.yaml
kubectl -n default rollout status deploy/order-service --timeout=120s
```

> The `rabbitmq` Service already exists in the cluster with selector `app=rabbitmq`; the
> StatefulSet pod is picked up automatically once it is Ready.

### 4.3 Option B — minimal in-place patch (keeps `Deployment`)

If you prefer the smallest possible change and do not want to switch to a StatefulSet:

```bash
# 1. Bump the image only
kubectl -n default set image deploy/rabbitmq rabbitmq=rabbitmq:4.3.2-management-alpine

# 2. Drop the obsolete enabled_plugins volume + mount (the plugin list is invalid on 4.x)
kubectl -n default patch deploy rabbitmq --type=json -p='[
  {"op":"remove","path":"/spec/template/spec/containers/0/volumeMounts"},
  {"op":"remove","path":"/spec/template/spec/volumes"}
]'
kubectl -n default delete configmap rabbitmq-enabled-plugins

# 3. Roll out
kubectl -n default rollout status deploy/rabbitmq --timeout=240s
```

> Note: Option B keeps the Deployment as-is, so it does not gain the startup/readiness/liveness
> probes that the repo manifest provides. For a demo this is acceptable; Option A is the cleaner,
> upstream-aligned end state.

---

## 5. Verification

```bash
# RabbitMQ healthy and Running
kubectl -n default get pods -l app=rabbitmq
kubectl -n default rollout status statefulset/rabbitmq --timeout=60s   # (or deploy/rabbitmq)

# order-service starts and stops crash-looping
kubectl -n default get pods -l app=order-service    # expect 1/1 Running, restart count stops climbing
kubectl -n default logs deploy/order-service --tail=30
#   expect: connected to RabbitMQ at rabbitmq:5672, queue "orders" declared

# Broker no longer rejects the management attach
kubectl -n default logs -l app=rabbitmq --tail=20
#   no more: Attach rejected: {unknown_destination, "/management"}
```

---

## 6. Rollback

If the upgrade needs to be reverted, restore the captured state and pin order-service back:

```bash
# Revert RabbitMQ to 3.10
kubectl -n default delete statefulset rabbitmq --cascade=orphan   # (or delete deploy/rabbitmq)
kubectl -n default apply -f rabbitmq-3.10-backup.yaml
kubectl -n default apply -f rabbitmq-plugins-backup.yaml

# Restore order-service to the previous :latest Deployment if it was changed
kubectl -n default apply -f <order-service-backup.yaml>

# Bring order-service back up if it was scaled down
kubectl -n default scale deploy order-service --replicas=1
```

> Because the demo's queue holds no durable state (the order-service has never successfully
> declared/consumed on the 3.10 broker), recreating RabbitMQ loses no meaningful data.

---

## 7. Post-upgrade hardening (recommended)

- **Stop using `:latest` + `imagePullPolicy: Always`** for the demo services. Pin images to a
  semantic tag or digest (the repo already does this: `order-service:2.2.0`, `busybox:1.37.0`).
  A moving tag is exactly what let a new order-service image silently break against a pinned
  old broker.
- **Adopt the repo's health probes** (startup/readiness/liveness) so a future broker/client
  mismatch surfaces as `NotReady` with a clear reason instead of a silent crash loop.
- Keep the deployed manifests sourced from this repo (or a GitOps sync) rather than a one-off
  `kubectl apply`, so the cluster tracks the repo's version pins.

---

## 8. References

- Fix commit: `8e10a0f` — *update RabbitMQ to 4.3.2 and remove unnecessary plugins configuration*
- Pinned images: `ee37ec8` — *update container images to version 2.2.0 across all services*
- Health checks: `b56233f` — *pin container images to version 2.0.0 and enhance health checks*
- Client library: `rabbitmq-amqp-js-client` (`src/order-service/plugins/messagequeue.js`)
- Upstream: https://github.com/Azure-Samples/aks-store-demo
