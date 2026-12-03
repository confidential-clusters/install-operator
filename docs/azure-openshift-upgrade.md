# Upgrading OpenShift on a Cluster with Confidential Workers

This guide explains how to upgrade the OpenShift version of a cluster that already runs confidential workers. It covers z-stream, minor and major upgrades, and the order the steps must follow.

For upgrading the operator itself, see [Upgrading the Operator](operator-upgrades.md). For the initial deployment, see [Deploying Confidential Workers on Azure OpenShift](azure-openshift-deployment.md).

## Automated alternative

The **install-operator** repository holds the upgrade tooling:

| Script | Purpose |
|--------|---------|
| `confidential_cluster_full_upgrade.sh` | Runs every step in this guide, in order |

```sh
./confidential_cluster_full_upgrade.sh --list-steps
```

That prints the procedure and touches no cluster. The list is the authoritative copy of the step order; this guide explains what each step does and why.

| Flag | Use |
|------|-----|
| `--list-steps` | Print the procedure and exit |
| `--start-at-step <name>` | Resume a failed run from this step onwards |
| `--skip <name>` | Skip one step, repeatable |
| `--log-file <path>` | Append a timestamped copy of all output |

> **Use `--log-file` on every real run.** An upgrade takes hours. The timestamps tell you how long each step took, which is the only way to learn where the time goes.

> **Resuming and skipping break the guarantees the step order provides.** Use them to recover a run, not to shorten one.

## Why this is not an ordinary upgrade

A confidential worker boots a custom RHCOS image. Its measurements must match what Trustee approved, or the node cannot unlock its root volume. Three consequences drive the whole order:

1. **Trustee must approve the new OS image before any node reboots into it.** Otherwise the node boots an image whose PCR values the key broker does not hold, attestation fails, and the disk stays locked.
2. **The MCO must finish upgrading before the OS image changes.** The OS image carries the kubelet binary. The MCO writes `kubelet.service` through the rendered MachineConfig. A 4.21 unit around a 4.22 binary kills the kubelet, because 4.22 dropped the `--pod-infra-container-image` flag the 4.21 unit passes. So the image version must match the MCO version.
3. **Nothing else may rewrite the boot image reference while this runs.**

Pausing the confidential MachineConfigPool across the cluster upgrade is how the second constraint is met. This is the EUS pattern. A paused pool does not block the CVO: the control plane and the standard worker pool upgrade normally, and the confidential pool catches up afterwards in a single reboot.

## Prerequisites

### A matching image pair

You need two artifacts built from the **same** build:

- a bootable container image, referenced by `@sha256:` digest
- an Azure VHD produced from that container image, published as a **gallery image version**

> **A tag is not acceptable.** The operator computes PCR values from whatever the tag resolved to when it pulled. If the VHD measures a different build, attestation fails at first boot and nothing before that point reports a problem.

> **The VHD must be a gallery image version, not a managed image.** Only a Shared Image Gallery image *definition* carries the `SecurityType=ConfidentialVmSupported` feature a ConfidentialVM needs. The two resource IDs look alike:
>
> ```
> wrong:  /resourceGroups/<rg>/providers/Microsoft.Compute/images/<name>
> right:  /resourceGroups/<rg>/providers/Microsoft.Compute/galleries/<gallery>/images/<definition>/versions/<version>
> ```
>
> Every call the upgrade makes accepts the wrong one. It fails only when a machine is created, which can be days later. Ask Azure for the ID rather than assembling it:
>
> ```sh
> az sig image-version show -g <rg> -r <gallery> -i <definition> -e <version> --query id -o tsv
> ```

> **The image must be replicated to the cluster's region.** Shape and replication are separate problems with the same symptom, a 404 at machine creation. Check both:
>
> ```sh
> oc get machineset <machineset> -n openshift-machine-api \
>     -o jsonpath='{.spec.template.spec.providerSpec.value.location}{"\n"}'
> az sig image-version show -g <rg> -r <gallery> -i <definition> -e <version> \
>     --query "{regions: publishingProfile.targetRegions[].name, state: provisioningState}"
> ```

### Reference values for the image's OS version

The operator computes PCR values in a `compute-pcrs` Job. That image ships MOK variables for a fixed set of OS versions, taken from the `reference-values` revision pinned in the operator's `Cargo.lock` at build time.

An image whose `/etc/os-release` names a version the build does not ship cannot be approved. A RHEL 9.8 based image fails against a build that stops at `rhel-9.6`, and the next RHEL minor will fail against a build that stops at the current one.

Check before you start:

```sh
oc get deployment trusted-cluster-operator -n <namespace> \
    -o jsonpath='{.spec.template.spec.containers[0].env}' | tr ',' '\n' | grep -i COMPUTE_PCRS

oc run rvcheck --rm -i --restart=Never -n <namespace> \
    --image=<that image> --command -- ls /reference-values/mok-variables
```

If the version is missing, bump the pin and rebuild:

```sh
cargo update -p reference-values
make compute-pcrs-image push-compute-pcrs
```

### A reachable target version

```sh
oc adm upgrade
```

This answers three things at once: whether the target is offered, whether the channel needs changing, and whether an administrator acknowledgement is outstanding.

> **A minor or major upgrade needs an admin ack.** The CVO gates it behind acknowledging the APIs the new Kubernetes release removes, and reports it as `Upgradeable=False` with reason `AdminAckRequired`. Acknowledge it before you start:
>
> ```sh
> oc -n openshift-config patch cm admin-acks --type=merge \
>     -p '{"data":{"<ack-key>":"true"}}'
> ```

> **A version listed only under conditional updates does not count.** The procedure accepts versions in `availableUpdates`. If your target appears only as a conditional update, decide deliberately whether to accept the stated risk, rather than discovering it mid-run.

### Time

A z-stream upgrade of a two-node confidential pool took **82 minutes** end to end. A minor upgrade takes longer, and a major one longer still. Set `--timeout` accordingly; 180m for a minor upgrade is a reasonable starting point.

## The procedure

The section numbers match the step names in `--list-steps`.

### 1. `step_disable_mco_boot_image_management`

Keeps the MCO away from the confidential boot image. See [section 1 of the deployment guide](azure-openshift-deployment.md#1-configure-mco-boot-image-management) for what this configures and why.

This runs at upgrade time as well as install time, because the upgrade is when both settings actually bite: skew enforcement blocks minor upgrades, and the boot image controller would replace the custom VHD while the cluster rolls out. It is idempotent.

### 2. `step_check_upgrade_preconditions`

Everything that can refuse the upgrade is checked here, **before any later step changes the cluster**.

- reads the `Upgradeable` condition and stops on `AdminAckRequired`
- switches to `--channel` if one was given
- waits until the target appears in `availableUpdates`

> **This step exists because of a real incident.** An earlier version checked the channel next to `oc adm upgrade`, by which time the pool was already paused and an ApprovedImage already created. A target that never became recommended stranded the pool. Switching a channel is reversible. Leaving a pool paused is the failure that costs a cluster.

> **A channel switch does not update status at once.** Immediately afterwards, `availableUpdates` still describes the old channel, or is empty. The step ignores both for a grace period rather than acting on a stale answer.

> **An empty list is not always "wait longer".** With `RetrievedUpdates=True`, an empty `availableUpdates` is a final answer: the channel was read and offers no update from this version. That is a path problem, not a slow cluster.

### 3. `step_approve_new_os_image`

Creates an `ApprovedImage` for the new OS image and waits for `Committed=True`. The operator computes PCR values in a Job and syncs them to KBS.

> **A previous ApprovedImage and its Job are deleted first, with `--cascade=foreground`.** The operator derives a fixed Job name from the image pullspec and treats an existing Job as success, so a Job that outlives its owner blocks the retry.

> **Approval is a precondition of the reboot, not a stage of the upgrade.** The only hard rule is that it completes before any node boots the image, so it can equally be done days earlier, for every image at once. It runs here because it takes minutes and can fail, and a failure before the pause strands nothing.

### 4. `step_deploy_test_workload`

Deploys a workload on the confidential nodes that must survive the upgrade. This is the point of the exercise: the cluster upgrading is not the same as the workloads surviving it.

### 5. `step_pause_machine_config_pool`

Waits for the pool to settle, then pauses it.

> **Settle before pausing.** A pause does not abort an update already in flight. The MCD finishes the node it holds, and that includes a reboot.

> **A pool left paused by a failed run never reaches `Updated=True`.** It reports `UPDATED=False` with `UPDATING=False`. Finish or roll back that run before starting a new one:
>
> ```sh
> oc get mcp <pool>
> oc patch machineconfigpool <pool> --type merge -p '{"spec":{"paused": false}}'
> ```

### 6. `step_start_cluster_upgrade`

Runs `oc adm upgrade --to=<version>`. The channel switch and the reachability check already happened in step 2, so nothing should refuse it by now.

### 7. `step_wait_for_cluster_upgrade`

Polls `clusterversion` until the target reports `Completed`. The paused pool does not block this.

> **Expect `watch ended with error` during this step.** See [Expected noise](#expected-noise).

### 8. `step_reassert_mco_boot_image_management`

Repeats step 1, now that the new MCO is in place and may have reapplied its own defaults.

It runs here, rather than at the end, for two reasons. The risk it guards against materialises during the cluster upgrade, not during the node rollout. And it must precede step 10: a boot image controller that has taken the machineset back would otherwise overwrite that patch.

> **Whether this is load-bearing has not been measured.** Capture the MCO config before this step runs and compare. Identical means the re-assertion is redundant; different means we have evidence for a step currently taken on faith.

### 9. `step_set_os_image_url`

Patches `osImageURL` on the pool's MachineConfig to the newly approved image. Nothing reboots yet, because the pool is still paused.

### 10. `step_point_machineset_at_new_vhd`

Points the machineset at the new VHD, so machines created later boot the new image directly. Running nodes do not change.

> **These two patches stay adjacent, and in this order.** While `osImageURL` and the machineset image disagree, a machine created in that window boots one image and is rebased to the other, which replaces the custom initramfs. `osImageURL` moves first on purpose: a machine created between the two boots the old image and is rebased forward to the new one, whereas the reverse order rebases it backwards.

### 11. `step_resume_machine_config_pool`

Unpauses the pool. The nodes now reboot once, applying the new rendered config and the new OS image together.

> **Patch first, then resume.** The other order reboots every node twice.

### 12. `step_wait_for_node_rollout`

Waits for the pool to report the pending change, then to finish it.

> **The first wait can miss.** A pool still reports `Updated=True` for several seconds after `osImageURL` changes, and a re-run with an unchanged image renders no new config at all. The step reports the ambiguity instead of hiding it, and step 13 settles it.

### 13. `step_verify_nodes_run_approved_image`

Reads each node's `currentConfig` annotation and compares that MachineConfig's `osImageURL` with the approved image. This is the real proof that the rollout happened:

```sh
for n in $(oc get nodes -l node-role.kubernetes.io/<pool>= -o name); do
  cfg=$(oc get $n -o jsonpath='{.metadata.annotations.machineconfiguration\.openshift\.io/currentConfig}')
  echo "$n -> $(oc get mc $cfg -o jsonpath='{.spec.osImageURL}')"
done
```

### 14. `step_verify_test_workload`

Confirms the workload from step 4 still serves traffic.

### 15. `step_delete_test_workload`

Removes it.

## Known problems this procedure works around

The script header carries these as P-codes, and `--list-steps` cites them against the steps that exist because of them.

| Code | Problem | Handling |
|------|---------|----------|
| P1 | The boot image controller would replace the custom VHD with stock RHCOS | Exclusion label plus a `Partial` selector (steps 1 and 8) |
| P2 | That opt-out may not survive a minor upgrade | Asserted twice; not yet measured |
| P3 | Skew enforcement blocks minor upgrades | Disabled cluster-wide; the alert then fires permanently |
| P4 | A `compute-pcrs` Job that outlives its owner blocks its own retry | Foreground cascade delete before each create (step 3) |
| P5 | A pool can report `Updated=True` before the rollout starts | Settled by per-node verification (step 13) |
| P6 | The extended ignition secret is an unmanaged copy | Measured, not reproduced; see [After the upgrade](#after-the-upgrade) |
| P7 | Superseded `ApprovedImage`s are never revoked | Open |

## What has been measured

Three upgrades on Azure: a z-stream, a minor upgrade to 4.22.22, and a major upgrade to 5.0.1.

| Question | Answer |
|----------|--------|
| Does the MCO ignition stub drift across an upgrade? | No. Byte-identical every time, including the major upgrade |
| Does the extended ignition secret need rebuilding? | No, on the evidence so far |
| Do new nodes still boot and attest afterwards? | Yes, confirmed by scaling the machineset up |
| Does the workload survive? | Yes, on every run |
| Cost | 82 minutes for a z-stream on a two-node pool, one reboot per node, no observed downtime |

Every release so far, including 5.0, still emits ignition spec `3.5.0`. The `3.6.0` pin in the extended secret is load-bearing and must not be removed.

## Planned code changes

Three of the awkward parts of this procedure exist because a script writes something the MCO continuously reconciles. The MCO is level-triggered; a script is edge-triggered. Those two always drift. The fix is to move the writer to the same side as the MCO.

### The extended ignition secret, moving into the operator

**Today.** `<machineset>-user-data-managed-cocl` is a one-time copy of the MCO-owned `<pool>-user-data-managed` stub, plus a register-server merge entry, the root CA, and a pinned ignition version. It is a plain Secret with no owner reference and no controller.

**Planned.** The operator will watch the MCO stub and rebuild the extended secret whenever an input changes: the fresh stub, plus the register-server merge entry, the current CA, and the ignition version pin. Designed, not yet implemented.

**What changes for you.** The post-upgrade capture-and-diff below disappears. More importantly, CA rotation stops being a dated hazard: a renewed CA becomes just another input change rather than something that silently invalidates the secret for every machine created afterwards.

> **No new permissions are required.** The operator's `ClusterRole` already grants `secrets` with `create, get, list, patch, watch` cluster-wide, so it can already patch secrets in `openshift-machine-api`. An earlier version of this guide called that a privilege expansion; it is not.

> **The secret cannot be an owned resource.** It lives in `openshift-machine-api` while the `TrustedExecutionCluster` CR lives in the operator namespace, and Kubernetes forbids a namespaced owner in another namespace. Lifecycle will be marked with a `managed-by` label instead, and deletion handled explicitly rather than by garbage collection.

**Open decision.** Whether the operator only keeps an existing copy current, or also creates it when missing. Creating it means the operator must decide which pools are confidential and must discover the register-server address, which needs MachineSet RBAC or a new CR field. Reconciling an existing copy needs neither, because the register-server URL can be carried over from the copy itself and the CA read from the secret named by `registerServerSecret`.

### managedBootImages, moving into the operator

**Today.** A script labels the machineset and patches `machineManagers`, then asserts the same thing again after the upgrade in case the new MCO undid it.

**Planned.** The operator will reconcile both continuously, writing with **server-side apply** under its own field manager. `machineconfigurations.operator.openshift.io/cluster` is a singleton the MCO operator also writes, and server-side apply lets two controllers co-own disjoint fields with explicit conflicts, instead of the read-modify-write the script does today to avoid clobbering other entries.

**What changes for you.** Steps 1 and 12 both disappear, and so does the open question in step 12.

### bootImageSkewEnforcement, staying where it is

**This will not move into the operator, deliberately.** It is a cluster-wide switch with no per-pool granularity. An operator that silently disables a cluster-wide safety feature hides the trade-off, and would switch it off again every time an administrator re-enabled it.

**Planned instead.** An upstream request for per-pool skew enforcement, or for the same exclusion-label mechanism the boot image controller already honours. The asymmetry is the argument: the MCO supports a per-machineset opt-out for boot image management and offers nothing equivalent for skew, though both break for the same reason.

Until then the step stays in the script, where the trade-off stays visible, and the `MCCBootImageSkewEnforcementNone` alert stays lit.

## After the upgrade

### Check whether the ignition stub drifted

Until the operator owns the extended secret, confirm the copy still matches the stub it was derived from:

```sh
NS=openshift-machine-api
for s in <machineset>-user-data-managed <machineset>-user-data-managed-cocl; do
  oc get secret $s -n $NS -o jsonpath='{.data.userData}' | base64 -d | jq -S . > $s.json
done
diff <machineset>-user-data-managed.json <machineset>-user-data-managed-cocl.json
```

Expect exactly three differences: the register-server merge entry, the CA entry, and the ignition version. A fourth means the stub changed and the copy needs rebuilding.

> **`jq -S` is required.** Without it, key ordering produces differences that are not real.

**Measured so far:** across a z-stream, a minor upgrade and a major upgrade, the MCO stub did not change — not one byte. Every release so far, including 5.0, still emits ignition spec `3.5.0`, so the `3.6.0` pin is load-bearing and must not be removed. Do not rebuild the copy on principle; rebuild it when the diff says to.

### Prove a new machine still boots

The diff shows the copy did not change. It does not show that it still works.

```sh
oc scale machineset <machineset> -n openshift-machine-api --replicas=<n+1>
oc get machines -n openshift-machine-api \
    -l machine.openshift.io/cluster-api-machineset=<machineset> -w
```

A node that boots, attests and joins proves three things at once: the new VHD works as a ConfidentialVM, the gallery image ID is correct, and the ignition secret is still valid. Scale back afterwards.

> **Do this after every upgrade.** Each of those three fails only at machine creation. Without a deliberate scale-up you discover them when a node dies and its replacement never arrives.

## Expected noise

These look like failures and are not.

**`watch ended with error ... client connection lost`** from `oc wait`. The watch drops when the API server restarts, which a cluster upgrade guarantees. client-go relists and the wait completes normally. Confirmed on a real run: the warning appeared during the node rollout and the step finished without intervention. Do not kill the run over it.

**`MCCBootImageSkewEnforcementNone` firing.** The intended consequence of disabling skew enforcement, not a fault.

**`the pool reported no pending change within 180s`** in step 10. The tolerated ambiguity described there; step 11 settles it.

## Troubleshooting

### The run stopped and the pool is still paused

Any failure after step 4 leaves the pool paused. Nothing else is half-done if the failure came before step 6.

```sh
oc get mcp <pool>
oc patch machineconfigpool <pool> --type merge -p '{"spec":{"paused": false}}'
```

Then fix the cause and re-run, or resume with `--start-at-step`.

### `ApprovedImage` never reaches `Committed`

```sh
oc get approvedimage <name> -n <namespace> -o yaml | tail -20
oc get jobs,pods -n <namespace>
oc logs job/<compute-pcrs-job> -n <namespace>
```

The usual cause is missing reference values for the image's OS version. See [Reference values for the image's OS version](#reference-values-for-the-images-os-version).

> **A failed Job is not currently reported as failed.** The operator checks only for a completion time, which a failed Job never sets, so the ApprovedImage keeps reporting `Computing`. Read the Job and pod directly rather than trusting the condition. Both this and a missing-file panic in `compute-pcrs` are being fixed.

### The cluster upgrade will not start

Check the `Upgradeable` condition and the channel:

```sh
oc adm upgrade
oc get clusterversion version -o jsonpath='{range .status.conditions[?(@.type=="RetrievedUpdates")]}{.status} {.reason} {.message}{"\n"}{end}'
oc get clusterversion version -o jsonpath='{range .status.availableUpdates[*]}{.version}{"\n"}{end}'
```

`RetrievedUpdates=True` with an empty list means the channel offers no update from this version. Pick a different channel or a different target.

### A node did not take the new image

Step 11 reports which node and which config. A node stuck on the old image usually means the rollout did not actually happen, and step 10's first wait missed the change. Check the pool, then the node:

```sh
oc get mcp <pool>
oc describe node <node> | grep -i machineconfiguration
```

### A new machine never appears after a scale-up

Read the machine's `errorMessage`:

```sh
oc describe machine <machine> -n openshift-machine-api | tail -40
```

A message about the security type means the VHD is a managed image rather than a gallery image version. A 404 means the shape is wrong, or the image is not replicated to the cluster's region.
