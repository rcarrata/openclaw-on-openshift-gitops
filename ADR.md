# Architecture decisions

Decisions settled while getting this chart to run on RHDP, with the reasoning
and the evidence. Harness-neutral: Claude Code, opencode, Codex or a human
should behave the same way.

Append new decisions; do not silently rewrite old ones. If a decision is
reversed, say so in place and keep the history — the reversals here are as
useful as the decisions.

---

### A1 — The MaaS gateway is exposed by a Route, not a LoadBalancer
`maas.gatewayServiceType` defaults to `ClusterIP`, which renders a ConfigMap
pinning the Gateway's Service plus a Route in front of it.

**Why:** the `openshift-default` GatewayClass gives the Gateway a
`type=LoadBalancer` Service. On ROSA that silently becomes an ELB with a
Route53 record, so nobody noticed. On BareMetal/CNV there is no cloud load
balancer and no DNS zone, so it sat `<pending>` forever —
`Programmed=False AddressNotAssigned`, *"No DNS zones are defined"* — the MaaS
sync parked on the Gateway health gate, no model was created, no key could be
minted, and every seat reported `CredentialsResolved=False`. ClusterIP + Route
works on both platforms, which is why it is the default rather than a flag you
must remember. RHOAI already does exactly this for `data-science-gateway`.

`LoadBalancer` remains available for traffic that genuinely deserves its own
LB rather than the shared ingress controller.

### A2 — Storage class defaults to empty, except where the CRD forbids it
`storage.className: ""` and templates omit `storageClassName` entirely when it
is empty, so the cluster's default StorageClass is used.

**Why:** it defaulted to `gp3-csi`, which exists on ROSA and nowhere else. On
RHDP every PVC failed `ProvisioningFailed "storageclass gp3-csi not found"`
(473 times on one cluster). The damage was not the failed PVCs: the Argo sync
parked on a PVC health gate and the LokiStack was never created at all, so it
presented as *"Loki is missing"*.

**Exception:** the LokiStack CRD **requires** `spec.storageClassName` and
rejects the object without it. A PVC may omit it; a LokiStack may not. So
`observability.loki.storageClassName` carries a real value, wrapped in
`required` with a message naming the fix. It defaults to
`ocs-external-storagecluster-ceph-rbd` — the one provider-specific default left
in the chart, deliberate because Argo renders client-side where Helm `lookup`
returns empty, so the chart cannot discover the cluster default. On ROSA, set
`storage.className: gp3-csi`.

### A3 — The chart does not install ODF
`components.odfMcg.enabled: false` by default, and Loki's bucket uses
`openshift-storage.noobaa.io`.

**Why:** every AgnosticV order already installs full ODF into
`openshift-storage`. A second install there is not a degraded mode, it is a
bricked namespace: two OperatorGroups give every CSV `TooManyOperatorGroups`,
and two `mcg-operator` subscriptions on different channels give
`ConstraintsNotSatisfiable`, after which OLM stops resolving anything in that
namespace including Ceph CSI. Observed: 11 ODF CSVs Failed and the CSI drivers
would not come back without rebuilding the cluster.

**Do not try to auto-detect with Helm `lookup`.** Argo CD renders manifests
client-side, `lookup` returns empty, and the chart would conclude "no ODF" and
install the duplicate anyway — while appearing to have checked.

### A4 — Ordering is enforced by hooks that can wait, not by sync waves
Resources whose CRD arrives from an operator are created by a PostSync hook
that polls, not by a manifest in git.

**Why:** sync waves order *applies*; they do not wait for a CRD to be
registered. The Tekton `Pipeline` was at wave 5 with
`SkipDryRunOnMissingResource` and still never existed, while Argo reported it
Synced. The same applies to the logging `UIPlugin`, whose CRD can take 420s to
appear after the Cluster Observability Operator installs.

A hook can block; a wave cannot.

### A5 — Plugins are enabled through `spec.config.raw`, never `spec.plugins`
Both `diagnostics-otel` and `diagnostics-prometheus` are enabled under
`spec.config.raw.plugins.entries`.

**Why:** `spec.plugins` is not an *enable*, it is an npm **install**, and the
operator appends the image tag as the package version when the entry has no
explicit one (`claw_plugins.go`: `if imageVersion != "" && pkgVersion == ""`).
With a custom image tag that produced
`diagnostics-otel@2026.6.35-mlflow-preview7`, "Package not found on npm", and
`init-plugins` took all three seats of a working cluster to
`Init:CrashLoopBackOff`.

A fully-qualified, explicitly-versioned entry does install correctly — but it
re-runs the npm fetch on **every pod start**, measured holding a seat at
`Init:4/5` for 4.5 minutes per restart, and makes seat startup depend on
reaching npm. Hence A6.

### A6 — Plugins the demo needs are bundled in the image
`quay.io/bluesman/openclaw:2026.6.35-mlflow-preview8` = preview7 plus
`@openclaw/diagnostics-prometheus@2026.6.35` laid out as a stock extension.

**Why:** the chart has always shipped a `ServiceMonitor` scraping
`/api/diagnostics/prometheus`, and that path returned **404** on every seat
because the plugin serving it was not in the image. Bundling makes it a plain
`config.raw` enable like otel, with no boot-time network dependency.

The npm tarball cannot be dropped in as-is: it declares
`"extensions": ["./index.ts"]` with `"runtimeExtensions": ["./dist/index.js"]`,
pointing at TypeScript that is not shipped, and the plugin is simply not
discovered. Flatten to the stock layout (`api.js`, `index.js`,
`openclaw.plugin.json`, `package.json`) with `"extensions": ["./index.js"]`.

Build **FROM** the previous tag so the MLflow prompt-preview patch is inherited
rather than reapplied, and verify by pulling the pushed image fresh — the
house rule is *run the image, don't trust the tag*.

**Verified end to end on cluster-ssgm2**, all five seats: runtime log reports
`9 plugins: … diagnostics-prometheus …`, the endpoint went 404 → 401 (401 is
the correct answer to an unauthenticated curl; the ServiceMonitor carries a
Bearer token from `instance-gateway-token`), user-workload monitoring selects
the ServiceMonitor, and Thanos holds **82 series / 15 metric names** per seat,
scraped fresh within 30s.

Two things that look like faults and are not. **An idle seat exports exactly
one metric family** — instruments register lazily on the first diagnostics
event, so a seat that has not served a turn since its restart serves only
`openclaw_telemetry_exporter_total`. Measured 1 → 13 families across a single
agent turn. And `diagnostics.otel.metrics: false` **does not disable this
plugin**: it builds its own histograms from the diagnostics event bus rather
than the OTel SDK, so it needs `diagnostics.enabled`, not `otel.metrics`. That
flag must stay `false` — the MLflow collector is rendered with a traces
pipeline only, and enabling it would 404 on `/v1/metrics` every interval.

### A7 — A hook that cannot tell "forbidden" from "absent" must fail
Hooks check stderr for `forbidden` before concluding a dependency is missing,
and exit non-zero when it is a permissions problem.

**Why:** `broker-refresh` gated on `oc get deployment <broker>` without RBAC for
deployments. The call was Forbidden, `if ! oc get` read that as "no broker
here", and it took the benign path and exited 0. Five tenants never registered,
behind five green Applications, while the broker served an empty pool. The
benign path is legitimate — a tenant does work without a broker — which is
exactly why it must not also absorb permission errors.

### A8 — Hook evidence outlives the hook
`ttlSecondsAfterFinished: 86400`, not the default hour.

**Why:** the Jobs deleted themselves before anyone could read why registration
had failed, leaving only a green Application. Diagnosing A7 required
re-triggering a sync purely to recreate a log that had already existed.

### A9 — A forwarded value must be changed everywhere it is pinned
`storage.className` and `images.openclaw` each exist in `cluster/values.yaml`,
`tenant/values.yaml` and `components/seat/values.yaml`.

**Why:** the component default only applies when nothing forwards over it, and
both of these are forwarded. Changing only `components/seat/values.yaml` moved
the image to preview8 and nothing happened — seats stayed on preview7 and the
runtime reported `plugin not installed` while the config said `enabled`. The
same mistake had already been made once with `storage.className`, where an
empty forwarded value arrives as `storage: {}` and Helm falls back to the
component default.

Grep for every copy before assuming a default is live.
