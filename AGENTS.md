# AGENTS.md

Orientation for any coding agent working in this repo — Claude Code, opencode,
Codex, Cursor, or a human with a terminal. Harness-neutral by design, because
the same work is driven from more than one.

Read this before changing anything. Then read `ADR.md` for the decisions that
are already settled, and `HANDOFF.md` for how to leave work for the next person.

## What this repo is

Two Argo app-of-apps for the **tenant** strategy of the OpenClaw demo: one
shared cluster, one namespace per order. `README.md` has the chart layout.

It is **not** the only deployment of this demo. The all-in-one variant (one
cluster, N seats) lives in `blues-man/fantaco-redhat-summit-2026` under
`clawoperator-openclaw/gitops`, and the script-driven fleet lives beside it in
`clawoperator-openclaw/*.sh`. They are deliberately not mirrored. When you fix
something here, ask whether the other two need it; often they do not, because
the scripts solve the same problem differently.

## Where the truth lives

| Thing | Where |
| --- | --- |
| What gets deployed | this repo, branch `main` — **both** AgnosticV catalog items bootstrap `repo_revision: main`, so a push changes the next order immediately |
| Who orders it | `agd_v2/claws-on-openshift-cluster` and `…-tenant` in the AgnosticV repo |
| Settled decisions | `ADR.md` here |
| In-flight findings | `HANDOFF-*.md` here |
| Cluster reality | the cluster. Not this file, not a handoff, not an agent's memory. |

**There is no pinned release.** `main` is live. Anything you push is what the
next cluster order runs, before anyone has reviewed it.

## The one thing to internalise

**A green Argo Application is not evidence that anything happened.**

This has bitten on five separate occasions in this repo, every one of them a
component reporting `Synced/Healthy` while the thing it exists to do had not
happened:

- a Tekton `Pipeline` reported Synced while `oc get pipeline` returned nothing
- the session broker served an empty pool behind five green tenant Applications
- seats exported no traces with the exporter "enabled"
- a `ServiceMonitor` scraped a path that returned 404 on every seat
- a registration hook announced success after doing nothing

The common cause is hooks that `exit 0` on conditions they cannot actually
distinguish — most often *permission denied* read as *not present*.

**So: verify the object, not the Application.** `./verify.sh` (if present) or
the checks in `HANDOFF.md`. When you write a hook, make the failure loud.

## Gotchas that have cost real hours

- `oc get <resource> NAME -A` is rejected outright: *"a resource cannot be
  retrieved by name across all namespaces"*. Use
  `-A --field-selector metadata.name=NAME`.
- On RHOAI, unqualified `oc get pipeline` resolves to **Kubeflow's** CRD, not
  Tekton's, and returns an empty list with exit 0. Always
  `oc get pipelines.tekton.dev`.
- `oc api-resources | grep -q X` makes `oc` die of SIGPIPE on the match; under
  `set -o pipefail` a success is reported as a failure. Ask for the CRD by name.
- Argo owns the objects it renders. Patching a `Claw` CR directly gets reverted
  on the next reconcile — change the chart and sync the Application.
- A sync parked on a resource's health holds the manifests it rendered when it
  *started*. If that resource can never become healthy, pushing a fix changes
  nothing until you terminate the operation.
- Forwarded values exist in **more than one place**. `storage.className` and
  `images.openclaw` each live in `cluster/`, `tenant/` and `components/seat/`.
  Changing one is a silent no-op. Grep for all of them.

## Target platform

RHDP orders are `platform=BareMetal` (CNV): **no cloud LoadBalancer, no DNS
zones, ODF already installed, `gp3-csi` does not exist.** Anything that assumes
AWS will fail here. See `ADR.md` entries 1–4.

## Before you push

1. `helm template` every chart you touched, in **both** states of any flag you
   added.
2. If it is a hook, decide what it does when its precondition is missing — and
   make sure "cannot tell" fails loudly rather than exiting 0.
3. Say in the commit message what you *measured*, not what you expect. Commit
   messages here carry the evidence; they are the reason the next person does
   not repeat the diagnosis.
