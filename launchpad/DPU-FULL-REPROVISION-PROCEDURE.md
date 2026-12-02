# Full DPU Reprovision Procedure — LaunchPad tray-6

Manual, step-by-step walkthrough of taking a stuck DPU (`DPUAgentNotStarted`
hang, or any case needing a from-scratch reprovision) all the way through to
a working provision, as actually executed on 2026-12-01/02. Captures every
command run, every bug hit along the way and its fix, and the exact point
where this specific run is currently stuck.

Read `LAUNCHPAD-DEPLOYMENT.md` first for the deployment architecture and the
individual bug writeups this procedure references.

---

## When to use this

- A DPU is stuck in `PHASE: Error`, `OSInstalled: False (DPUAgentNotStarted)`
  for an extended period (the DPF bootstrap `dpu-agent` hang — see
  `LAUNCHPAD-DEPLOYMENT.md`'s "DPU provisioning" section for the root cause).
- Any other case needing a clean re-discovery of the physical DPU.

**Prefer `nico-admin-cli dpu reprovision` if it's working** — it updates
NICo's internal database and the Kubernetes CRs together, avoiding the
stale-reference bug in Step 3 below entirely. This manual procedure is for
when that's not available yet (see `LAUNCHPAD-DEPLOYMENT.md`'s "Admin CLI
access" section for getting it working).

---

## Step 0 — Fix the DPUFlavor first, if this is a `DPUAgentNotStarted` hang

If the DPU hung on `DPUAgentNotStarted`, check whether `nico-deployment-v2`
is still pointed at NICo's auto-generated flavor rather than the
RHCOS-corrected one (see `LAUNCHPAD-DEPLOYMENT.md`'s flavor-fix section for
the full root cause — summary: NICo's generated flavor sets
`HIDE_PORT2_PF=True`/`NUM_OF_PF=1`, contradicting its own `serviceChains`
which require `p1`/`pf1hpf`):

```bash
export KUBECONFIG=~/workspaces/skapon/kubeconfig
oc get dpudeployment nico-deployment-v2 -n dpf-operator-system -o jsonpath='{.spec.dpus.flavor}{"\n"}'
```

If it's not already `carbide-dpu-flavor-rhcos-fix-20261201` (or doesn't
exist yet), create and apply the fix:

```bash
mkdir -p ~/workspaces/skapon/flavor-fix-backup-<date>
oc get dpuflavor <current-flavor-name> -n dpf-operator-system -o yaml \
  > ~/workspaces/skapon/flavor-fix-backup-<date>/current-flavor-before.yaml
oc get dpudeployment nico-deployment-v2 -n dpf-operator-system -o yaml \
  > ~/workspaces/skapon/flavor-fix-backup-<date>/nico-deployment-v2-before.yaml
```

Build the corrected flavor (nvconfig matching DPF's proven `flavor-zt`,
keeping NICo's own HBN/OVN-encap `configFiles` and `PF_TOTAL_SF=30` for
NICo's SF needs):

```bash
oc get dpuflavor <current-flavor-name> -n dpf-operator-system -o json \
  > /tmp/current-flavor.json
python3 - <<'PYEOF'
import json
with open("/tmp/current-flavor.json") as f:
    fl = json.load(f)
new = {
    "apiVersion": fl["apiVersion"], "kind": fl["kind"],
    "metadata": {"name": "carbide-dpu-flavor-rhcos-fix-20261201", "namespace": fl["metadata"]["namespace"]},
    "spec": fl["spec"],
}
for dev in new["spec"]["nvconfig"]:
    params = dev["parameters"]
    params = [p for p in params if not p.startswith("HIDE_PORT2_PF") and not p.startswith("NUM_OF_PF=")]
    params = ["NUM_OF_VFS=46" if p.startswith("NUM_OF_VFS=") else p for p in params]
    dev["parameters"] = params
with open("/tmp/new-flavor.json", "w") as f:
    json.dump(new, f, indent=2)
PYEOF
oc apply -f /tmp/new-flavor.json
oc patch dpudeployment nico-deployment-v2 -n dpf-operator-system --type merge \
  -p '{"spec":{"dpus":{"flavor":"carbide-dpu-flavor-rhcos-fix-20261201"}}}'
```

Verify: `oc get dpudeployment nico-deployment-v2 -n dpf-operator-system -o jsonpath='{.spec.dpus.flavor}{"\n"}'`
should now show the fixed flavor name.

---

## Step 1 — Back up the stuck DPU's objects

```bash
export DPU_NAME=<e.g. node-18-3d-2d-9b-b3-f4-device-e0-9d-73-87-03-85>
export DPUDEVICE_NAME=<e.g. device-e0-9d-73-87-03-85>
mkdir -p ~/workspaces/skapon/pre-reprovision-backup-<date>
oc get dpu $DPU_NAME -n dpf-operator-system -o yaml \
  > ~/workspaces/skapon/pre-reprovision-backup-<date>/dpu.yaml
oc get dpudevice $DPUDEVICE_NAME -n dpf-operator-system -o yaml \
  > ~/workspaces/skapon/pre-reprovision-backup-<date>/dpudevice.yaml
oc get dpunode <node-name> -n dpf-operator-system -o yaml \
  > ~/workspaces/skapon/pre-reprovision-backup-<date>/dpunode.yaml
```

## Step 2 — Delete the DPU and DPUDevice (NOT the DPUNode)

```bash
oc delete dpu $DPU_NAME -n dpf-operator-system
oc delete dpudevice $DPUDEVICE_NAME -n dpf-operator-system
```

Keep `DPUNode` — it represents the physical slot identity and shouldn't be
recreated.

## Step 3 — Fix the orphaned DPUNode reference (known bug)

Deleting the `DPUDevice` CR directly (rather than via `nico-admin-cli dpu
reprovision`) does **not** tell NICo's internal database the device went
away. BMC-based hardware rediscovery creates a **new** `DPUDevice` keyed by
serial number (not the old MAC-based name), and `DPUNode.spec.dpus` still
points at the deleted name — the new device sits stuck at
`NodeAttached: False ("No DPUNode found")` indefinitely; it does not
self-heal. Full root cause in `LAUNCHPAD-DEPLOYMENT.md`.

Find the new device name and patch the reference:

```bash
oc get dpudevice -n dpf-operator-system   # find the new serial-based name
oc patch dpunode <node-name> -n dpf-operator-system --type merge \
  -p '{"spec":{"dpus":[{"name":"<new-device-name>"}]}}'
```

Verify `NodeAttached` flips to `True` and a new `DPU` object appears
(`oc get dpu -n dpf-operator-system`) — this can take ~20-30s.

## Step 4 — Vault BMC credential (likely needed)

If the new `DPUDevice`'s `Initialized` condition shows:
```
Error: "failed to initialize password: the default BMC password has been
changed and the given password is wrong"
```
this device's real BMC credential was never seeded into Vault (see
`LAUNCHPAD-DEPLOYMENT.md`'s "Manual step: Vault BMC credential seeding"
section — this is a known, deliberately-manual gap, not specific to this
reprovision). Seed it with the device's real site BMC credential (**never
commit the real password anywhere** — pull it from the site's secure
credential source, same convention as `LAUNCHPAD-DEPLOYMENT.md`):

```bash
export KUBECONFIG=~/workspaces/skapon/kubeconfig
VAULT_TOKEN=$(oc get secret vault-unseal-secret -n nico-system -o jsonpath='{.data.root-token}' | base64 -d)
for MAC in "<mac-lowercase>" "<MAC-UPPERCASE>"; do
  oc exec vault-0 -n nico-system -- sh -c \
    "export VAULT_TOKEN=$VAULT_TOKEN VAULT_SKIP_VERIFY=true && \
     printf '{\"UsernamePassword\":{\"username\":\"root\",\"password\":\"<REAL_DPU_BMC_PASSWORD>\"}}' \
     | vault kv put secrets/machines/bmc/$MAC/root -"
done
```

This is the correct, documented mechanism (NICo's `bmc_proxy` reads
credentials from exactly this `secrets/machines/bmc/<mac>/root` path) — not
a workaround. It's the same prerequisite `LAUNCHPAD-DEPLOYMENT.md` lists
before "expected-machine registration"; we're just doing it reactively,
per-device, instead of ahead of time for all 8.

**The `DPUDevice` controller does not retry immediately** after a password
failure — it's on some reconcile backoff (observed: still showing the
pre-seed error message 25+ seconds after the Vault write landed). Watch for
the `Initialized` condition's `lastTransitionTime` to actually advance
rather than assuming an instant retry.

---

## Status as of 2026-12-02 09:20 UTC (this run)

- Step 0 (flavor fix): **done** — `nico-deployment-v2` points at
  `carbide-dpu-flavor-rhcos-fix-20261201`.
- Steps 1-2 (backup + delete): **done**.
- Step 3 (DPUNode stale reference): **done** — patched to `mt2501602kvr`,
  `NodeAttached: True (Success)`, new `DPU` object
  `node-18-3d-2d-9b-b3-f4-mt2501602kvr` created, phase `Initialize
  Interface`.
- Step 4 (Vault BMC seed): **done** — seeded the real BMC credential
  (already independently confirmed working via Redfish/SSH earlier in this
  deployment effort) for both MAC casings of the tray-6 DPU's p0 MAC,
  confirmed written (`vault kv put` returned a new version for both).
- **Currently stuck:** `DPUDevice mt2501602kvr`'s `Initialized` condition
  still shows the pre-seed error (`lastTransitionTime: 09:01:41Z`,
  unchanged 25+ seconds after the Vault write) — waiting for the
  controller's next reconcile/retry to pick up the new credential. Being
  watched; not yet confirmed whether this clears on its own or needs a
  nudge (e.g. an annotation bump on the `DPUDevice` to force a requeue, not
  yet attempted).
- **Not yet reached:** `InterfaceInitialized`, `OSInstalled`,
  `Ready`/`Operational` for this DPU object — the original hang this whole
  reprovision was meant to test (whether the flavor fix clears
  `DPUAgentNotStarted`) has not yet been re-exercised, since this run is
  still blocked earlier in the sequence (BMC password) than where the
  original bug occurred (DPU agent startup, post-OS-install).

### Next steps when resuming

1. Check if `DPUDevice.status.conditions[Initialized]` has advanced past
   the password error.
2. If still stuck after several minutes, consider whether the `DPUDevice`
   controller needs an explicit nudge (e.g. a harmless annotation change)
   to force reconciliation rather than waiting out a long backoff —
   untested, would need to confirm this doesn't trigger anything
   destructive first.
3. Once `Initialized: True`, continue watching through
   `InterfaceInitialized` → `OSInstalled` → `Ready`/`Operational` — this is
   the actual test of whether Step 0's flavor fix resolves the original
   `DPUAgentNotStarted` hang.
