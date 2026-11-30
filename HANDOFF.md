# Contributing and handing off

How to work on this demo and leave it usable for whoever picks it up — another
colleague, another harness, or you in three weeks.

Read `AGENTS.md` first for orientation, `ADR.md` for what is already decided.

## The shape of a change

1. **Change the chart, not the cluster.** Argo owns every object it renders.
   A `Claw` CR you patch by hand is reverted on the next reconcile, and worse,
   it works just long enough to convince you the fix is good.
2. **`helm template` both states** of any flag you add. A flag that only
   renders in one state is half a feature.
3. **Decide what your hook does when its precondition is missing.** If it
   cannot distinguish *missing* from *not allowed*, it must fail. See A7.
4. **Verify the object, not the Application.** See the checklist below.
5. **Put the evidence in the commit message** — what you measured, on which
   cluster, with the actual error text. The commits in this repo are the real
   documentation; `ADR.md` is the index.

## Verifying a cluster

`Synced/Healthy` means nothing here. These are the checks that have actually
caught problems:

```bash
# storage: nothing on a provider-specific class, nothing stuck
oc get pvc -A -o jsonpath='{range .items[*]}{.spec.storageClassName}{"\n"}{end}' | sort -u
oc get pvc -A --no-headers | awk '$3!="Bound"'

# MaaS gateway: ClusterIP + Route + Programmed
oc get gateway maas-default-gateway -n openshift-ingress \
  -o jsonpath='{.status.conditions[?(@.type=="Programmed")].status}'

# ODF: exactly one OperatorGroup, no Failed CSVs
oc get operatorgroup -n openshift-storage --no-headers | wc -l
oc get csv -n openshift-storage --no-headers | grep -c Failed

# broker: the POOL, not the dashboard. A 200 from / proves nothing.
BP=$(oc get pods -n session-broker --no-headers | awk '/^session-broker/ && $3=="Running"{print $1;exit}')
oc exec "$BP" -n session-broker -- node -e \
 'const k=process.env.BROKER_STATUS_KEY||"";fetch("http://localhost:3000/status/api?key="+k).then(r=>r.text()).then(console.log)'
# expect total == number of tenants, and every route with a token_fragment

# seats: Claw Ready, key present, and the agent actually answers
oc get claw -A -o jsonpath='{range .items[*]}{.metadata.namespace}{" "}{.status.conditions[?(@.type=="Ready")].status}{"\n"}{end}'
oc exec deploy/instance -n <tenant-ns> -c gateway -- \
  node /app/dist/index.js --no-color agent --session-id t --message "Name one FantaCo customer." --json

# traces: counters at the collector, not "no errors in the log"
oc port-forward -n openclaw-tracing svc/openclaw-mlflow-collector-monitoring 18888:8888 &
curl -s localhost:18888/metrics | grep -E 'otelcol_(receiver_accepted|exporter_sent|exporter_send_failed)_spans'

# metrics: count families at the endpoint, after at least one agent turn.
# 401 unauthenticated is CORRECT -- the ServiceMonitor sends a Bearer token.
T=$(oc get secret instance-gateway-token -n <tenant-ns> -o jsonpath='{.data.token}' | base64 -d)
oc exec deploy/instance -n <tenant-ns> -c gateway -- sh -c \
 "node -e \"fetch('http://localhost:18789/api/diagnostics/prometheus',{headers:{Authorization:'Bearer $T'}}).then(r=>r.text()).then(t=>console.log(t.split('\n').filter(l=>l.startsWith('# TYPE')).length+' families'))\""
# 1 family = idle seat, not a fault. Expect 13 once a turn has run.

# metrics, end to end: the series actually reached the monitoring stack
TOK=$(oc whoami -t)
HOST=$(oc get route thanos-querier -n openshift-monitoring -o jsonpath='{.spec.host}')
curl -sk -H "Authorization: Bearer $TOK" \
  --data-urlencode 'query=count(group by (__name__) ({__name__=~"openclaw_.+"}))' \
  "https://$HOST/api/v1/query"

# plugins: trust the RUNTIME line, not the config
oc logs deploy/instance -n <tenant-ns> -c gateway | grep -oE '\([0-9]+ plugins: [^)]*\)' | tail -1
```

That last one matters. `openclaw.json` saying `diagnostics-prometheus: true`
while the gateway logs `8 plugins: … diagnostics-otel …` means the config is
set and the plugin is absent — which is what a wrong image looks like.

## Handoff notes

In-flight findings go in `HANDOFF-<topic>.md` at the repo root, one file per
topic, committed. They are for work that is **not finished** — a diagnosis
without a fix, a decision someone else must make, a thing that only reproduces
on a particular platform.

Keep them honest about status. A handoff that says "fixed" when it means
"renders" is worse than no handoff, because the next person skips the check.
Use these words deliberately:

- **renders** — `helm template` succeeds. Proves almost nothing.
- **applied** — it is on a cluster, possibly by hand. Say which, and say if
  you patched rather than synced.
- **verified** — you observed the intended effect, and you say how you
  observed it.

When a finding becomes a settled decision, move it to `ADR.md` and delete the
handoff. When it becomes a fix, the commit message carries the evidence and
the handoff goes away.

## Things that are still open

Tracked here rather than in an issue, because they need a decision rather than
an implementation:

- **AI assets are empty.** Nothing creates a `RegisteredModel`; the registry
  is healthy but unpopulated. Needs a product decision about what metadata an
  external passthrough model should carry.
- **The MCP catalog is platform-level.** One cluster-wide list pointing at a
  single tenant's namespace, so every tenant sees that tenant's MCP endpoints.
  Fine for a demo, wrong if tenants must be isolated. It is also why
  `mcpCatalog.exemplarNamespace` has no correct default: the cluster chart runs
  before any tenant exists.
- **Gating sync on PVC health is unrecoverable from git.** A wrong storage
  class parks the operation on its original revision, which then recreates the
  bad PVC; `storageClassName` is immutable, restarting the controller does not
  clear it, and a cascade finalizer makes deleting the Application dangerous.
  The fix is probably to stop gating on PVC health, but that is a design call.

## Working from another harness

Nothing here depends on Claude Code. `CLAUDE.md` exists only to point Claude
at this file and `AGENTS.md`; it carries no instructions the others lack. If
you add harness-specific guidance, put the substance in `AGENTS.md` and leave
only the harness wiring in its own file — otherwise the harnesses drift and
behave differently on the same repo.
