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

## Step 4 — Two SEPARATE BMC credential stores — don't confuse them

If the new `DPUDevice`'s `Initialized` condition shows:
```
Error: "failed to initialize password: the default BMC password has been
changed and the given password is wrong"
```
**there are two unrelated BMC credential stores in this stack, and this
error only ever involves one of them:**

1. **NICo's Vault** (`secrets/machines/bmc/<mac>/root`) — read by NICo's
   own `bmc_proxy`/Site Explorer for NICo's own operations (health checks,
   Redfish queries, the pre-"expected-machine-registration" checklist in
   `LAUNCHPAD-DEPLOYMENT.md`). **DPF's provisioning controller never reads
   this at all.**
2. **DPF's `bmc-shared-password` Kubernetes Secret** (plain `Opaque`
   Secret, key `password`, in `dpf-operator-system`) — this is what the
   `Initialized`/password-rotation error above is actually about. Source:
   `doca-platform`'s
   `internal/provisioning/controllers/dpu/state/redfish/client/client.go`,
   function `InitPassword`: it reads this Secret, tries logging into the
   DPU's BMC with that password; if that's `401`, it falls back to
   NVIDIA's hardcoded BF3/BF4 factory-default password (`0penBmc`, user
   `root`/`admin`) and tries to **rotate** the BMC's password to match the
   Secret. If *both* the stored and factory-default logins fail, you get
   exactly this error. This Secret is set once at `make all-zt` time as
   the platform-wide "shared DPU BMC password" — if it doesn't match the
   DPU's actual current password (e.g. it was set wrong at platform
   install, or the DPU's password was changed out-of-band afterward),
   every DPU hits this on first contact.

**We first (incorrectly) tried fixing this by seeding NICo's Vault** — that
did nothing, since DPF's controller doesn't consult it. **The actual fix**
is updating `bmc-shared-password` to the device's real current BMC
password:

```bash
export KUBECONFIG=~/workspaces/skapon/kubeconfig
oc create secret generic bmc-shared-password \
  --from-literal=password='<REAL_DPU_BMC_PASSWORD>' \
  -n dpf-operator-system --dry-run=client -o yaml | oc apply -f -
```

**Do both** — seeding NICo's Vault (per `LAUNCHPAD-DEPLOYMENT.md`'s
existing section) is still a real, separate, needed prerequisite for
NICo's own later operations; it's just not what fixes *this* error.

**The `DPUDevice` controller does not retry immediately** after a password
failure — observed backoff growing (~2min, ~2.5min, ~6min gaps between
retries in `dpf-provisioning-controller-manager`'s logs, controller name
`dpudevice`). Watch for the `Initialized` condition's
`lastTransitionTime` to actually advance, and/or `grep mt2501602kvr` (or
your device name) in that controller's logs, rather than assuming an
instant retry.

---

## Status as of 2026-12-02 09:20 UTC (this run)

- Step 0 (flavor fix): **done** — `nico-deployment-v2` points at
  `carbide-dpu-flavor-rhcos-fix-20261201`.
- Steps 1-2 (backup + delete): **done**.
- Step 3 (DPUNode stale reference): **done** — patched to `mt2501602kvr`,
  `NodeAttached: True (Success)`, new `DPU` object
  `node-18-3d-2d-9b-b3-f4-mt2501602kvr` created, phase `Initialize
  Interface`.
- Step 4a (Vault BMC seed): **done, but this was the wrong store for this
  specific error** — seeded `secrets/machines/bmc/<mac>/root` for both MAC
  casings; real and needed for NICo's own later operations, but DPF's
  provisioning controller doesn't read it at all. Left in place
  deliberately (see Step 4 above), not reverted.
- Step 4b (`bmc-shared-password` Secret, the actual fix): **done** —
  updated to the DPU's real current BMC password at ~09:50 UTC.
- Step 4b result: **confirmed working** — `DPUDevice` flipped to
  `Initialized: True` at `09:43:30Z`, BFB transferred at `09:49:01Z`,
  `OSInstalled: True (OsStarting)` at `09:49:03Z`. BMC Redfish independently
  confirmed the OS actually finished booting (`OemLastState: OsIsRunning`)
  around 10:19Z — further than any previous attempt, which never got past
  OS install at all.
- **New, separate, still-unresolved blocker found:** despite the OS
  actually running, `p0` (`172.16.3.240`) was 100% packet-loss the entire
  time, and `nico-dhcp`'s logs showed **zero DHCP activity from this DPU's
  MAC** (`e0:9d:73:87:03:85`) in the ~20+ minutes the OS was up. At
  `10:22:52Z` (33+ minutes after `OSInstalled: True` — longer than the
  ~20min window in every prior attempt), it flipped to the same
  `Error (DPUAgentNotStarted)` as before.
- **Conclusion: the flavor fix (Step 0) was real and necessary but not
  sufficient.** It fixed whatever was blocking OS install/boot from
  completing at all (prior attempts never got this far). But DPF's
  bootstrap `dpu-agent` still can't report in without network
  connectivity, and `p0` never gets a DHCP lease — producing the identical
  `DPUAgentNotStarted` symptom via a different, still-unidentified root
  cause (DPU-side interface/driver not coming up, or the DHCP
  request/relay path not reaching `nico-dhcp` for this specific physical
  port). This is now the actual blocker to chase, independent of
  everything else fixed in this doc.
- **Switch-side investigation (2026-12-02, with real switch credentials
  from the LaunchPad environment docs):**
  - Found tray-6's actual real `p0` MAC via `gb300-01-gcn-06` port
    description on `bond3s1`/csl-01: `e0:9d:73:87:03:70` — **not**
    `e0:9d:73:87:03:85`, which NICo's `DPUDevice`, the Vault BMC
    credential, and the `nico-dhcp` reservation had all been using this
    entire deployment. `...85` is actually the DPU's BMC/OOB-side MAC
    (seen only on VLAN 200), not `p0`'s. Corrected `nico-dhcp`'s
    allowlist/reservation and seeded Vault for the real MAC (`...70`).
  - Verified `nico-dhcp`'s relay config on both switches is correct
    (`server-group nico-dhcp → 172.16.3.251` via `vlan300`) — ruled out.
  - Found a real discrepancy in EVPN multihoming state: tray-6's
    `bond3s1` Ethernet Segment shows flags `lf*bs` with no remote-VTEP
    entry, vs. control-plane-3's `bond16s1` showing `lrx*bA` with an
    active remote-VTEP (`172.16.1.2`, `MacCnt=1`) — i.e. EVPN has
    synced control-plane-3's segment between both switches but shows no
    such sync for tray-6's. Significance not fully confirmed — flagged,
    not yet proven causal.
  - **Conclusive negative result:** live `tcpdump` on `bond3s1` filtered
    to `vlan 300 and (udp port 67 or udp port 68)`, running continuously
    through an entire real reprovision's OS install and boot
    (`BFBTransferred` 10:58:44 → `OSInstalled: True` 11:12:37 →
    `Error (DPUAgentNotStarted)` 11:32:38) captured **zero packets**.
    This rules out MAC mismatch, relay misconfiguration, and the EVPN
    discrepancy above as sufficient explanations on their own — a raw
    broadcast DHCP packet doesn't require any of those to be captured
    arriving at a physically-connected switch port. **The DPU itself
    never attempts DHCP on `p0` during boot, full stop.**
  - Reran the entire sequence with the corrected MAC fully in place
    (flavor fix + BMC password fix + correct MAC in Vault/DHCP) —
    identical failure, `DPUAgentNotStarted` at the same ~20-minute mark.
    Confirms the remaining gap is independent of every fix in this repo.
- **FINAL ROOT CAUSE, confirmed 2026-12-02 via live BMC SerialConsole
  capture during an actual boot (passive observation only, no login
  attempted or credential used beyond the already-documented BMC
  credential needed to open the console channel itself):**

  The DPU is **not running RHCOS at all**. The console printed the OS's
  own banner explicitly:
  ```
  Ubuntu 24.04.4 LTS compute-tray-6-dpu-os ttyAMA0
  compute-tray-6-dpu-os login:
  ```
  Boot uses `cloud-init` (`DataSourceNoCloud`), `netplan`,
  `systemd-networkd` → `NetworkManager`, `dnsmasq`, `ubuntu-fan` — the
  standard NVIDIA "DOCA-on-Ubuntu" stack, not RHCOS/Ignition. The
  persistent, deliberately-set hostname (`compute-tray-6-dpu-os`, not a
  generic installer/live name) indicates this is a standing install, not
  a transient first-stage bootstrap environment.

  Cloud-init's own network snapshot during this boot confirmed `p0`'s MAC
  as `e0:9d:73:87:03:70` (matching the switch-side finding above exactly)
  with `Up: True` but **only a link-local IPv6 address — no IPv4 at
  all**, explaining the "zero DHCP ever observed" finding precisely:
  this OS's own network stack never gets an IPv4 lease on `p0` either.

  **This means DPF's own provisioning conditions are misleading, not
  wrong in isolation:** `BFBTransferred: True`, `FWConfigured: True`, and
  `OSInstalled: True (OemLastState)` are all true from DPF's own
  bookkeeping/BMC-telemetry perspective, but **the actual BFB flash to
  RHCOS is not taking effect on this physical hardware** — every reboot
  just re-boots the device's pre-existing Ubuntu install regardless of
  what DPF believes it flashed. None of today's fixes (flavor, BMC
  password, MAC, DHCP allowlist) could possibly have mattered for this
  specific DPU, because the OS they were meant to support was never
  actually running.

  **Separately noted:** `bfvcheck` reported a firmware version mismatch —
  installed `32.49.1014` vs. recommended `32.49.1120` — with an explicit
  warning that a firmware update has been staged but **requires a true
  power cycle (not a `GracefulRestart`/warm reboot) to take effect**. All
  reboots performed today were `ComputerSystem.Reset` with
  `GracefulRestart`, not a power cycle — worth redoing with an actual
  power-cycle action, though this is very unlikely to be the primary
  cause given the OS identity finding above.

- **This is beyond anything fixable from Kubernetes/NICo/DPF config or
  switch config.** It's a BFB/firmware-level flashing problem on this
  specific physical hardware. Next step needs either direct host-level
  reflashing tooling (which itself needs the console access we don't
  have — circular) or escalation to NVIDIA hardware/firmware support for
  this specific tray.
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
