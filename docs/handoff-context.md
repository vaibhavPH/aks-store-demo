# Session Handoff — `aks-store-demo` cluster recovery

> Continuation notes. Paste this content into a fresh Claude session launched from
> `D:\GarimaAndVaibhavNewProj\aks-store-demo` to pick up where the previous session left off.
> Treat everything below as established fact — do **not** re-investigate unless asked.

- **Date:** 2026-12-27
- **Repo:** `D:\GarimaAndVaibhavNewProj\aks-store-demo` (direct clone of `Azure-Samples/aks-store-demo`)

---

## 1. The problem (already diagnosed)

The pod `order-service-c676f6cf-b8gmh` in the `default` namespace was crash-looping
(exit code 1, ~16–19 restarts and climbing).

## 2. Root cause (fully confirmed)

1. Pod log: `FastifyError: Plugin did not start in time: 'messagequeue-auto-0'`.
2. `order-service` was deployed with image `ghcr.io/azure-samples/aks-store-demo/order-service:latest`
   and `imagePullPolicy: Always`, so it silently pulled a **newer** build.
3. The newer build uses `rabbitmq-amqp-js-client` (AMQP 1.0); its
   `src/order-service/plugins/messagequeue.js` calls `conn.management().declareQueue(...)`, which
   targets RabbitMQ's AMQP 1.0 `/management` node.
4. That library requires RabbitMQ 4.x (README: *"meant to be used with RabbitMQ 4.x"*).
5. The deployed broker is `mcr.microsoft.com/mirror/docker/library/rabbitmq:3.10-management-alpine`
   (RabbitMQ 3.10), whose AMQP 1.0 plugin does not implement `/management`. RabbitMQ logs show:
   `Attach rejected: {unknown_destination, "/management"}`.
6. So `declareQueue()` never settles → Fastify plugin timeout → crash loop.

(`product-service` and `store-front` are unaffected — they don't use RabbitMQ.)

## 3. This repo already contains the fix

Local manifests are up to date and fully pinned, but the cluster was deployed from **stale** manifests:

- `rabbitmq:4.3.2-management-alpine` (commit `8e10a0f` also removed the obsolete `rabbitmq_amqp1_0`
  plugins ConfigMap — AMQP 1.0 is native in RabbitMQ 4.x).
- `order-service:2.2.0` (commit `ee37ec8`); all other services `2.2.0`.
- `aks-store-all-in-one.yaml` is self-contained: includes the `rabbitmq-secrets` Secret, pinned
  images, and a `store-front` LoadBalancer Service. It deploys everything **except** `ai-service`.

## 4. Environment facts (verified via az/kubectl on 2026-12-27)

| Item | Value |
|---|---|
| Azure subscription | `Pay-As-You-Go` (`bf5c5763-34f9-4c8a-9d02-ca2e04506997`) |
| Cluster | `aks-sample-demo` |
| Resource group | `aks-sample-group` (centralus) |
| Node resource group (auto) | `MC_aks-sample-group_aks-sample-demo_centralus` |
| Kubernetes version | `1.36` |
| Node pool | `nodepool1` — `Standard_DS2_v2` × 1 (Linux, System) |
| Network | `azure` (Azure CNI), network policy `none` |
| ACR | **none** for this demo (public images) |
| Workloads (all in `default` ns) | `order-service` (crash-looping), `product-service`, `rabbitmq` (3.10), `store-front` (LoadBalancer, EXTERNAL-IP `172.168.20.88`) |

> ⚠️ **Do not touch these** — they belong to a *different* project (`HelloWorldApp`):
> - Cluster `test-aks-cluster` (RG `aks-demo`)
> - ACR `testaksclusterregistry` (RG `aks-demo`)

## 5. Decision already made

**Delete** the existing cluster and **recreate** it from scratch (rather than in-place upgrade),
then deploy from this repo's pinned manifests.

## 6. Files already created (branch `docs/rabbitmq-upgrade-plan`, uncommitted)

- `docs/aks-cluster-recreate-guide.md` — the **chosen path**.
  - Part A: teardown (`az group delete` / `az aks delete` + `kubectl config delete-context`).
  - Part B: recreate (`az group create`, `az aks create`, `az aks get-credentials`,
    `kubectl apply -f aks-store-all-in-one.yaml -n pets`) + verification.
- `docs/rabbitmq-upgrade-plan.md` — retained as the **in-place alternative** (upgrade RabbitMQ
  3.10 → 4.3.2), for reference only.
- `docs/handoff-context.md` — this file.

Both guides are accurate and up to date; the `az` CLI flags were verified against `--help`.

## 7. Current git state

- Branch: `docs/rabbitmq-upgrade-plan` (local only).
- `git status`: only the files under `docs/` are untracked; nothing committed or pushed.
- Remote `origin`: `https://github.com/Azure-Samples/aks-store-demo.git` (upstream, **not** a fork),
  so pushing is not possible/expected.

## 8. Where to continue from here

The user is running the teardown + recreate steps themselves from the CLI. Be ready to:

1. Help execute or verify each step of `docs/aks-cluster-recreate-guide.md`.
2. Answer questions, or adjust commands if a region/version/flag differs.
3. If asked to commit the docs, note they are on branch `docs/rabbitmq-upgrade-plan` with an
   upstream (non-fork) remote.

Do **not** redo the diagnosis — it is already established above.
