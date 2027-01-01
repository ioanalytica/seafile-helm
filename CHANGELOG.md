# Changelog

## 13.0.32-4

* Bump internal `dragonfly` image to `v2.2.3` (was `v2.2.1`), a patch
  release with three security fixes: `HRANDFIELD`, `ZRANDMEMBER` and
  `SRANDMEMBER` bound a negative count, JSON commands with a recursive path
  change nested matches safely, and line breaks in error replies are
  replaced with spaces. The flags passed by the chart are unchanged.
  Upgrading is recommended. Only installations with
  `seafile.cache.mode: internal` are affected: their Dragonfly pod restarts
  once.

## 13.0.32-3

* Bump internal `elasticsearch` image to `8.19.27` (was `8.19.26`), a
  bug-fix release of the 8.19 series: among others, cluster coordination
  now detects a re-election without a no-master state, the engine releases
  its resources when its construction fails, and the Guava dependency is
  updated. The settings passed by the chart are unchanged. Only
  installations with the internal Elasticsearch are affected: their
  Elasticsearch pod restarts once.

## 13.0.32-2

* Bump internal `dragonfly` image to `v2.2.1` (was `v2.1.0`). 2.2.0
  hardens the enforcement of ACLs and the parsing of requests and dumps;
  2.2.1 fixes the ordering of queued transactions and a fault of the cache
  mode that could make keys unreachable, and its image carries the fixed
  glibc packages of Ubuntu 22.04 (CVE-2026-136270). The flags passed by the
  chart are unchanged. Upgrading is recommended. Only installations with
  `seafile.cache.mode: internal` are affected: their Dragonfly pod restarts
  once.
* Document that the shared volume of a cluster-mode deployment on NFS must be
  mounted with `lookupcache=positive`. Without it, a sync upload whose
  `check-fs` and `recv-fs` requests land on frontend pods on different nodes
  fails with HTTP 446 on `update-branch` (`Failed to read dir`, `Failed to
  diff base and remote head` in the frontend log) until the first node's NFS
  directory attribute cache expires, up to 60 s. The desktop client retries
  and recovers by itself. README (Cluster Mode requirements and
  Troubleshooting) and a comment in `values.yaml`; no chart changes, the
  chart does not create the volume.

## 13.0.32-1

* Upgrade to Seafile 13.0.32. `appVersion` bumped to `13.0.32`, which
  drives the `seafileltd/seafile-mc` / `seafileltd/seafile-pro-mc` image
  tag. A rebuild of the images without source changes: Seahub, the file
  server and seafevents are identical to 13.0.31. The images carry the
  current Ubuntu package updates and upgrade `cryptography` and `pyOpenSSL`
  after the pinned Python packages, removing the stale metadata of the
  older versions that vulnerability scanners reported. Upgrading is
  recommended. No configuration or schema changes. The internal
  `seafile-md-server` and `notification-server` images stay at `13.0.31`;
  upstream published no 13.0.32 builds of them.

## 13.0.31-1

* **Upgrade to Seafile 13.0.31, a security release.** `appVersion` bumped to
  `13.0.31`, which drives the `seafileltd/seafile-mc` /
  `seafileltd/seafile-pro-mc` image tag. Upstream has not published release
  notes yet. The source changes in Seahub close an SQL injection through
  repository tokens, unauthenticated OCM endpoints and a server-side request
  forgery in the OCM views, add the missing owner check on upload links and
  fix a cross-site scripting issue in legacy wikis. The legacy "save shared
  link" function is removed. The file server is rebuilt with updated Go
  packages. Upgrading is recommended. No configuration or schema changes.
* Bump internal `seafile-md-server` image to `13.0.31` (was `13.0.28`) and
  internal `notification-server` image to `13.0.31` (was `13.0.29`), the
  builds upstream published with Seafile 13.0.31. Upstream has not published
  release notes for either.
* Bump internal `sdoc-server` image to `2.0.15` (was `2.0.14`). Upstream
  removed the HTTP rate limit it introduced in 2.0.13, together with the
  `TRUST_PROXY` setting.
* **Removed `seafile.seadoc.internal.trustProxy`.** The chart no longer
  passes `TRUST_PROXY` to the internal SeaDoc server, which ignores it as
  of 2.0.15. A value that still sets the option has no effect and can be
  deleted.

## 13.0.30-3

* Bump internal `mariadb` image to `12.3.4-noble` (was `12.3.3-noble`), a
  maintenance release of the 12.3 long-term series with security and
  InnoDB fixes. Upgrading is recommended. No configuration changes. Only
  installations with `seafile.database.mode: internal` are affected: their
  MariaDB pod restarts once on its existing data.

## 13.0.30-2

* Bump internal `elasticsearch` image to `8.19.26` (was `8.19.25`). Upstream
  marks it as a security release and fixes bugs, among them a hang on
  truncated compressed input; the bundled JDK moves to 27.0.1.1. Upgrading
  is recommended. No index or configuration changes. Only installations
  with `seafile.elasticsearch.mode: internal` are affected: their
  Elasticsearch pod restarts once.

## 13.0.30-1

* **Upgrade to Seafile 13.0.30.** `appVersion` bumped to `13.0.30`, which
  drives the `seafileltd/seafile-mc` / `seafileltd/seafile-pro-mc` image tag.
  Upstream has not published release notes yet. The source changes are
  hardening and bug fixes: the file server validates the parent directory
  on block uploads and normalizes paths, Seahub checks the OnlyOffice JWT
  and WOPI locks and updates its SeaDoc integration. No configuration or
  schema changes.
* The companion images are unchanged: upstream published no `13.0.30` tag
  for `notification-server` (stays at `13.0.29`) or `seafile-md-server`
  (stays at `13.0.28`).

## 13.0.29-3

* Bump internal `sdoc-server` image to `2.0.14` (was `2.0.13`). Security
  fixes: HTTP document access and publish requests are bound to the
  document the token was issued for, and WebSocket connections are checked
  for token expiry on every incoming event.
* Bump internal `dragonfly` image to `v2.1.0` (was `v2.0.2`). **Licence
  change:** starting with 2.1, Dragonfly is released under the Dragonfly
  Source-Available License (DSAL) instead of BUSL-1.1. Among other terms it
  limits production use to 100 vCPUs in aggregate; review the
  [licence](https://github.com/dragonflydb/dragonfly/blob/v2.1.0/LICENSE.md)
  before upgrading. To stay on the previous licence, set
  `seafile.cache.internal.image` to
  `docker.dragonflydb.io/dragonflydb/dragonfly:v2.0.2`.
  The flags passed by the chart are unchanged. Without `--bind`, Dragonfly
  now listens on IPv4 and IPv6 on dual-stack hosts.

## 13.0.29-2

* Bump internal `sdoc-server` image to `2.0.13` (was `2.0.9`). Upstream
  hardened the server: prepared SQL statements, stricter validation of
  Seahub API requests and a per-client HTTP rate limit (600 requests per
  60 seconds). `2.0.10` and `2.0.11` were skipped because they were
  published for `amd64` only; `2.0.13` is multi-arch again.
* New value `seafile.seadoc.internal.trustProxy` (default
  `"loopback, uniquelocal"`), passed to the SeaDoc server as `TRUST_PROXY`.
  The image runs its own nginx in front of the server, so without it every
  request counts against one shared rate limit and users receive HTTP 429
  once the instance as a whole exceeds it. Set it to `""` to keep the
  upstream default.
* Bump internal `elasticsearch` image to `8.19.25` (was `8.19.23`).
  `8.19.24` contains security fixes.

## 13.0.29-1

* **Upgrade to Seafile 13.0.29.** `appVersion` bumped to `13.0.29`, which
  drives the `seafileltd/seafile-mc` / `seafileltd/seafile-pro-mc` image tag.
  Security release: fixes for XSS, an API SQL injection, SSRF in the
  Markdown-to-SeaDoc conversion, privilege bypass and unauthorized access.
  No configuration or schema changes.
* Bump internal `notification-server` image to `13.0.29` (was `13.0.21`).
* Fix `examples/helmrelease-dev.yaml`: drop the `image.repository` override,
  which pointed at an image that does not exist on Docker Hub.

## 13.0.28-5

* Bump internal `notification-server` image to `13.0.21` (was `13.0.10`).
* Version tracking now covers every pinned image and reports new major
  versions and new Seafile series as separate issues. Previously it only
  watched patch releases of the current series, and `notification-server`
  was not tracked at all.

## 13.0.28-4

* Bump internal `dragonfly` image to `v2.0.2`.
* Bump internal `elasticsearch` image to `8.19.23`.

## 13.0.28-3

* Bump internal `dragonfly` image to `v2.0.0`. The chart only passes
  `--requirepass` and `--memcached_port`, both unchanged in 2.0; existing
  snapshots load without migration.
* Bump internal `elasticsearch` image to `8.19.22`.

## 13.0.28-2

* Bump internal `seafile-md-server` image to `13.0.28`.

## 13.0.28-1

* **Upgrade to Seafile 13.0.28.** `appVersion` bumped to `13.0.28`, which
  drives the `seafileltd/seafile-mc` / `seafileltd/seafile-pro-mc` image tag.

## 13.0.27-3

* Bump internal `dragonfly` image to `v1.40.2`.
* Bump internal `elasticsearch` image to `8.19.21`.

## 13.0.27-2

* Bump internal `mariadb` image to `12.3.3-noble`.

## 13.0.27-1

* **Upgrade to Seafile 13.0.27** (skipping 13.0.26). `appVersion` bumped to
  `13.0.27`, which drives the `seafileltd/seafile-mc` /
  `seafileltd/seafile-pro-mc` image tag.

## 13.0.25-7

* Bump internal `elasticsearch` image to `8.19.20`.

## 13.0.25-6

* Bump internal `dragonfly` image to `v1.40.1`.

## 13.0.25-5

* **Bug fix: the `13.0.25-4` `Recreate` change could not be applied to
  already-installed releases.** Setting `strategy.type: Recreate` without also
  clearing the `strategy.rollingUpdate` block that the Deployment controller
  defaults on existing objects made server-side apply reject the Deployment
  (`spec.strategy.rollingUpdate: Forbidden: may not be specified when strategy
  type is 'Recreate'`), so Flux upgrades of existing releases failed and stalled.
  The affected Deployments now emit `strategy.rollingUpdate: null`, which removes
  the stale block on apply. Fresh installs are unaffected.

## 13.0.25-4

* **Bug fix: single-replica components deadlocked on rollout with block-storage
  PVs (Longhorn, most CSI drivers).** The `elasticsearch`, `seadoc`, `redis`,
  `mariadb`, `metadata-server` and main backend Deployments each run a single
  replica bound to a `ReadWriteOnce` volume but used the default `RollingUpdate`
  strategy. On any pod-template change Kubernetes surged a second pod before
  terminating the old one; that new pod could never attach the still-mounted
  volume and hung forever with a `Multi-Attach` error (the old pod kept serving,
  so the rollout wedged silently). This went unnoticed on NFS, where the volumes
  are `ReadWriteMany`.

  Fix: these Deployments now set `strategy.type: Recreate`, so the old pod is
  torn down and its volume detached before the replacement starts. The
  `deployment-frontend` (scales to multiple replicas on RWX in cluster mode) and
  the stateless `notification-server` keep `RollingUpdate`.

## 13.0.25-3

* Bump internal `elasticsearch` image to `8.19.19`.

## 13.0.25-2

* Bump internal `elasticsearch` image to `8.19.18`.

## 13.0.25-1

* **Upgrade to Seafile 13.0.25.** `appVersion` bumped to `13.0.25`, which
  drives the `seafileltd/seafile-mc` / `seafileltd/seafile-pro-mc` image tag.

## 13.0.24-4

* Bump internal `elasticsearch` image to `8.19.17`.

## 13.0.24-3

* Bump internal `dragonfly` image to `v1.39.0`.

## 13.0.24-2

* **Bug fix: internal Elasticsearch could not start on block-storage PVs
  (Longhorn, most CSI drivers).** The ES pod ran without a pod
  `securityContext`, so freshly provisioned ext4 volumes were mounted
  root-owned (`755`) while the official elasticsearch image runs as uid 1000 —
  startup failed with `AccessDeniedException` on
  `/usr/share/elasticsearch/data/node.lock`. This went unnoticed on NFS,
  where provisioners typically create world-writable directories and
  `fsGroup` is ignored anyway.

  Fix: the ES deployment now sets `fsGroup: 1000` at pod level (the kubelet
  chowns the data volume on mount) and `runAsUser: 1000` /
  `runAsNonRoot: true` on the elasticsearch container. The privileged
  `set-vm-max-map-count` init container is unaffected and keeps running as
  root.

## 13.0.24-1

* **Upgrade to Seafile 13.0.24.** `appVersion` bumped to `13.0.24`, which
  drives the `seafileltd/seafile-mc` / `seafileltd/seafile-pro-mc` image tag.

## 13.0.23-1

* **Upgrade to Seafile 13.0.23.** `appVersion` bumped to `13.0.23`, which
  drives the `seafileltd/seafile-mc` / `seafileltd/seafile-pro-mc` image tag.
* Bump internal `mariadb` image to `12.3.2-noble`.

## 13.0.22-2

* Bump internal `elasticsearch` image to `8.19.16`.
* Bump internal `seafile-md-server` image to `13.0.22`.

## 13.0.22-1

* **Upgrade to Seafile 13.0.22.** `appVersion` bumped to `13.0.22`, which
  drives the `seafileltd/seafile-mc` / `seafileltd/seafile-pro-mc` image tag.
* Documented the Traefik ingress-class support (added in 13.0.21-3/-4) in the
  README Ingress reference, and synced the chart version strings in `README.md`
  and `examples/helmrelease.yaml`, which had lagged behind `Chart.yaml` since
  13.0.21-3.

## 13.0.21-4

* **Bug fix: invalid Traefik annotation on the WebSocket Ingress.**
  13.0.21-3 emitted
  `traefik.ingress.kubernetes.io/router.serverstransport: <name>@kubernetescrd`
  on the WS sub-Ingress to bind the chart-rendered ServersTransport
  CRD. That annotation is only valid on Traefik's own `IngressRoute`
  CRD; on a standard Kubernetes `Ingress` (which is what this chart
  emits), Traefik's kubernetesIngress provider logs
  `field not found, node: serverstransport` and **refuses to parse
  the entire Ingress** — leaving the WS host completely unrouted.

  Fix: the annotation is no longer emitted. The ServersTransport CRD
  itself is still rendered (for future re-binding via the supported
  Service-level annotation on the notification + seadoc Services) but
  currently unbound. WebSocket streams in Traefik are pass-through
  after the HTTP upgrade, so the default backend idle timeout (~90s)
  is not enforced on the upgraded stream and clients with regular
  ping/pong (notification + seadoc both ping every 30-60s) are
  unaffected.

## 13.0.21-3

* **First-class Traefik support** for the Ingress layer.
  `ingress.ingressClassName` is now a required, validated field; allowed
  values:
  - `nginx` — served by ingress-nginx (legacy path). nginx-style
    annotations interpreted natively.
  - `nginx-traefik` — served by Traefik's `kubernetesIngressNGINX`
    bridge provider. Same `kind:Ingress` manifest, the bridge translates
    most nginx-style annotations (proxy-body-size,
    whitelist-source-range, auth-url, …) into Traefik's internal
    middleware chain. Useful as a transition class.
  - `traefik` — served by Traefik's native `kubernetesIngress` provider.
    nginx-style annotations on the primary Ingress are silently ignored
    AND stripped by the chart's `seafile.ingress.primaryAnnotations`
    helper so the live Ingress isn't cluttered with dead annotations.

* **WebSocket sub-Ingress: shared base annotations + per-class
  timeout auto-injection.** The WS Ingress (notification + seadoc
  internal paths) now inherits `ingress.annotations` automatically —
  no more remembering to duplicate intent annotations like
  `ioanalytica.com/exposure` into a separate block.
  `cert-manager.io/*` keys are stripped from the WS Ingress so only
  the primary Ingress drives ingress-shim cert issuance for the shared
  TLS secret.

  A single new knob `ingress.websocket.idleTimeout` (default `300s`)
  controls how long an idle WS backend connection lives. The chart
  enforces it per class:
  - `nginx` / `nginx-traefik`: auto-injects
    `nginx.ingress.kubernetes.io/proxy-read-timeout` and
    `proxy-send-timeout` on the WS Ingress.
  - `nginx-traefik` / `traefik`: emits a Traefik `ServersTransport`
    CRD with `responseHeaderTimeout` + `idleConnTimeout` = the same
    value, and auto-annotates the WS Ingress with
    `traefik.ingress.kubernetes.io/router.serverstransport` pointing at
    the CRD.

  Default lowered from 3600s (legacy paranoia) to 300s: any
  well-behaved WebSocket client ping/pongs every 30-60s, which keeps
  the TCP connection visibly "warm" at the L7 proxy. 5 minutes is
  plenty; bump it via `ingress.websocket.idleTimeout` if a client
  needs sparser keep-alives.

* `ingress.websocketAnnotations` is still accepted as an optional
  extra-on-top of `ingress.annotations` for WS-only overrides — but
  defaults empty. Users who previously had to put
  `ioanalytica.com/exposure` etc. there can remove it.

## 13.0.21-2

* (prior releases — no CHANGELOG entries kept; see git log)
