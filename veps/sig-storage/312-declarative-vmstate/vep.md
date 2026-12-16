# VEP #312: Declarative VMState PVC

## VEP Status Metadata

### Target releases

- Alpha: v1.10
- Beta: v1.11
- GA: TBD

### Release Signoff Checklist

- [x] (R) Enhancement issue created, links to this VEP dir
- [ ] (R) Alpha target approved
- [ ] (R) Beta target approved
- [ ] (R) GA target approved

## Overview

This VEP introduces a declarative API field (`virtualMachineState`) in the VMI spec to reference or template VMState PVCs. It lets a VMState PVC be reused across VMs (for migration or templating) and gives explicit control over storage properties like size and storage class, replacing the implicit PVC creation that happens today when TPM, EFI, or CBT is enabled.

For Beta, the feature gate is enabled by default. The ownership rules for VMState PVCs become explicit, status always names the PVC that holds the live state, and the PVC's on-disk layout becomes a documented contract that other components can rely on.

## Motivation

VMState PVCs are created implicitly when persistent TPM, persistent EFI, or CBT is enabled. Users cannot reuse an existing VMState PVC in a new VM, pre-provision PVC size (problematic for CBT metadata growth) or declaratively manage all VM resources (breaks GitOps workflows). The PVC is created with a randomly generated name and is not exposed anywhere in the VM manifest, so external tools like migration controllers or backup operators have no straightforward way to discover or manage it.

Exposing the PVC in the API makes it discoverable and allows tools to manage it through standard Kubernetes patterns. This doesn't change what is stored or widen any security boundary, since the data was already persisted and PVCs remain namespace-scoped. The implicit path stays as the default for users who don't need PVC reuse, while the declarative path is opt-in for workflows like cloning, migration, templating and backup/restore.

Alpha left two things implicit. Each flow (adoption, restore, migration) decided on its own who owns a VMState PVC, which let a VM delete or relabel state that wasn't its own. And nothing defined which parts of the PVC other components may rely on, so a tool that works with the state of a stopped VM has no stable interface to target. Offline backup ([VEP 401](../25-incremental-backup/401-offline-incremental-backup/offline-incremental-backup.md)), which wants to establish CBT state for a VM that has none, is one example. A component that writes to the PVC from its own pod brings its own access model, so this VEP alone doesn't widen the security boundary.

## Goals

- Declarative API field to reference existing VMState PVCs or template new ones
- VM migration with full state preservation (TPM and EFI. CBT restarts with a full backup when a different VM adopts the PVC)
- Full VM cloning and templating support
- Explicit control over PVC properties (size, name, storageClass)
- Backward compatibility with implicit PVC creation
- VM-agnostic PVC filesystem structure (no embedded UUIDs or VM identifiers)
- Establish a consistent nomenclature for "VirtualMachineState" across Kubevirt and other projects. Previously, terms like "persistent state", "backend storage" and "VirtualMachineState" were used interchangeably.
- Explicit ownership rules for VMState PVCs across adoption, restore, clone and migration (Beta)
- A documented, versioned on-disk layout that other components can rely on (Beta)

## Non Goals

- Auto-migration of existing VMs to the declarative API
- Removing implicit PVC creation (coexistence is required)
- Multiple VMState PVCs per VM
- Adding `virtualMachineState` to an existing VM. A VM that already ran would need its state migrated. This is a follow-up.
- Provisioning the VMState PVC for a VM that never started. It is still created when the VMI starts, and a user who needs it earlier provides it through `source`. This is a follow-up.
- Designing how a specific component other than virt-launcher gets access to the PVC. Each component does that in its own design.

## Definition of Users

- **VM owners:** manage VM lifecycle and state across clusters
- **Platform operators:** provision storage classes and enforce resource policies
- **GitOps tooling:** declaratively manage all VM resources via Git
- **Tooling and backup vendors:** work with VM state, also for stopped VMs, through a stable interface

## User Stories

- **Migration:** Reuse an existing VMState PVC in a new VM after cross-cluster migration or VM recreation, preserving TPM/EFI state without relying on implicit PVC naming or label manipulation
- **Templating:** Create VM template with pre-configured EFI setup, reused across instantiated VMs
- **Cloning:** Clone VM with existing TPM state to preserve guest OS trust
- **GitOps:** Define all VM resources (including the VirtualMachineState PVC) in Git, apply declaratively
- **CBT:** Pre-provision large VMState PVC to avoid CBT metadata space exhaustion
- **Tooling:** Work with the state of a stopped or never-started VM, using a VMState PVC provided through `source` and a layout that stays stable across releases

## Repos

kubevirt/kubevirt

## Design

### API

This VEP introduces a new `virtualMachineState` field of type `VirtualMachineStateSpec` in `VirtualMachineInstanceSpec`:

```go
type VirtualMachineStateSpec struct {
    // Template the controller uses to create PVCs it owns.
    // Used for the initial PVC when Source is unset, and for every new PVC
    // the controller creates later for operations like live migration.
    // +optional
    VolumeClaimTemplate *v1.PersistentVolumeClaimTemplate `json:"volumeClaimTemplate,omitempty"`
    // Source is an existing PVC to adopt as the starting state.
    // +optional
    Source *VirtualMachineStateSource `json:"source,omitempty"`
}

type VirtualMachineStateSource struct {
    // Name of the source PVC.
    Name string `json:"name"`
    // A struct wrapping a single `name` today so the source can grow later if necessary (other kinds like volume snapshots, namespace, adoption policy) without a breaking change.
}
```

The two fields are not mutually exclusive. At least one must be set:
- `volumeClaimTemplate` only: controller creates and owns the PVC.
- `source` only: adopt an existing PVC as-is.
- both: adopt `source` as the starting PVC, and use the template for every PVC the controller creates afterwards (this is what enables RWO live migration on the adoption path).

VolumeMode must be Filesystem, other values are rejected.

On the `volumeClaimTemplate` path the controller owns the name via `GenerateName` (like generic ephemeral volumes) and records the live name in status. `volumeClaimTemplate.metadata.name` is rejected and users who need a fixed name pre-create the PVC and set `source`.

Each VMState PVC gets two labels, whether it was created from a template or adopted via `source`. One is a lock that tells if the PVC is in use, so two VMs don't write the same state at once. The other maps the PVC to its VM, so the controller can find it again if it crashes before writing status. The lock is the source of truth for concurrent use: another VM may adopt the PVC only when the current holder is not running and no other VM controls the PVC (see [State Adoption](#state-adoption)).

Status reports the live PVC via `VolumeStatus` and is the source of truth for its name, which may differ from `source` after a migration. Every flow that changes the live PVC updates status as part of that change. A VM that never started has no status entry yet, so components that need its PVC use `source`.

```go
  // VirtualMachineStateVolume tracks the live VirtualMachineState PVC
	// (UEFI, TPM, CBT state).
	// +nullable
	// +optional
	VirtualMachineStateVolume *VolumeStatus `json:"virtualMachineStateVolume,omitempty" optional:"true"`
```

Virt-controller populates this for both declarative and implicit paths.

### Validation

- At least one of `source` or `volumeClaimTemplate` must be set. They are not mutually exclusive
- Immutability: `virtualMachineState` fields are immutable after VM creation, except for the template's storage capacity and storageClassName, and adding a template to a VM that only had `source`. Adding or removing `virtualMachineState` on an existing VM is rejected.
- Volume mode: referenced PVCs must use Filesystem volume mode
- Template name: `volumeClaimTemplate.metadata.name` is rejected.
- PVC existence: if a referenced PVC does not exist or is deleted while the VM exists, virt-controller sets a `VirtualMachineStatePVCNotFound` condition on the VM status.
- Exclusive use: if another running VM already uses the same VirtualMachineState PVC, virt-controller prevents the VM from starting and reports a condition. A VM that is refused leaves the PVC unchanged.
- Controller ownership: a `source` PVC whose controller is another VirtualMachine is not adopted. Virt-controller reports a condition on the VM until the PVC is released (see [State Adoption](#state-adoption)).
- Replica sets: `virtualMachineState` is rejected in a VirtualMachineInstanceReplicaSet template. All replicas share one controller, so they can't each own their state PVC.

### VirtualMachineState PVC Structure

The current layout is VM-specific: TPM state lives under a UUID-named directory and EFI vars carry the VM name in the filename, which prevents PVC reuse across VMs.

This VEP introduces a canonical, VM-agnostic layout:

```
/
├── tpm/                  # Canonical TPM root (replaces UUID-named directory)
│   └── tpm2/             # swtpm-managed subdirectory (preserved as-is)
│       └── tpm2-00.permall
├── swtpm-localca/        # Local CA for swtpm EK certificate generation
├── efi/
│   └── efi_vars.fd
├── cbt/
└── meta/
    ├── layout            # Layout version
    └── cbt-owner         # UID of the VM that owns cbt/
```

The `swtpm-localca/` directory is only written during first boot; on subsequent boots and adoptions, `swtpm_setup` runs with `--not-overwrite` and skips certificate generation.

#### Layout contract

The layout is a contract that components other than virt-launcher can rely on. It changes only with a version bump.

- `meta/layout` holds the layout version as a single integer. Beta ships version 1, the same as Alpha.
- `meta/cbt-owner` holds the UID of the VM that owns `cbt/`, on a single line (see [State Adoption](#state-adoption)).
- `cbt/` holds the CBT overlays. Their contents are defined and versioned by CBT ([VEP 25](../25-incremental-backup/vep.md)), not by this layout.
- A PVC without `meta/layout` hasn't been prepared yet. It is either new or still has the legacy layout.
- Preparing the PVC means normalizing a legacy layout, creating missing directories, reconciling CBT ownership and recording the version. virt-launcher does it on every boot. A component other than virt-launcher runs the same preparation, from the same code, before it writes anything, so there is one implementation of the layout and of the ownership rule.
- After preparation, other components write only inside `cbt/`. TPM state, EFI state and `meta/` are written only by virt-launcher and the preparation step.
- A component that finds a layout version it doesn't know doesn't write to the PVC.
- A version bump must stay readable by the previous release, so a rollback or a PVC moved to an older cluster keeps working.

The directory names and the version are defined once in the KubeVirt code, and this section documents them.

### Libvirt Path Mapping

Libvirt expects TPM state at `<stateroot>/<vm-uuid>/tpm2/` and does not expose a configurable state path in domain XML. The VMState PVC is mounted as a whole volume (no SubPath) at `VMStatePVCMountPath`, and virt-launcher creates an ephemeral symlink before starting libvirt:

```
PathForSwtpm(vmi)/<vm-uuid>  →  VMStatePVCMountPath/tpm/
```

Libvirt resolves the UUID directory via the symlink and uses existing state. EFI does not need a symlink as the NVRAM path is directly configurable in domain XML.

This keeps privileges and side effects to a minimum. Creating the symlink with `ln -s` needs no capabilities, and virt-launcher can read it and reach the target volume without a custom SELinux policy. The symlink is ephemeral: it disappears when the pod terminates, and setting it up never modifies the TPM state on the PVC.

### Legacy PVC Migration

A legacy PVC enters the declarative path when a new VM references it through `source`, or when a restore or clone to a different VM moves a legacy VM's state to the declarative API. An existing VM doesn't switch in place, since adding `virtualMachineState` to it is rejected (see [Validation](#validation)). Preparing the PVC triggers a one-time normalization that rewrites the legacy layout to the canonical one. TPM and EFI are handled independently, each guarded by its own idempotency gate so a second boot does nothing.

Virt-launcher identifies a legacy VMState PVC by its `persistent-state-for` label, which carries the original VM name (legacy PVCs also use the `persistent-state-for` GenerateName prefix). Virt-controller checks for that label before treating a referenced PVC as a legitimate legacy PVC.

TPM migration is skipped if `/tpm/` already exists. Otherwise virt-launcher scans the top level for subdirectories, ignores `lost+found`, and keeps only UUID-formatted names (`^[0-9a-f]{8}-...-[0-9a-f]{12}$`). A single match is renamed to `/tpm/` through an atomic two-phase rename (`→ /tpm.migrating → /tpm`), so a crash mid-rename can't leave a half-migrated directory. If more than one UUID directory matches, virt-launcher can't tell which is the real one, so it emits a warning event on the VMI listing the candidates, skips TPM migration, and starts from fresh state, leaving the old directories in place for manual recovery. EFI-only PVCs have no UUID directories, so this step is a no-op.

EFI migration is skipped if `efi/efi_vars.fd` already exists. Otherwise virt-launcher looks in `nvram/` for a `*_VARS.fd` file and renames it to `efi/efi_vars.fd`. The implicit path names that file `nvram/<vmname>_VARS.fd` after `vmi.Name`, which is what ties it to a single VM.

As a concrete example, when VM-B adopts a legacy PVC that VM-A used (`persistent-state-for-abcde`) and released (see [State Adoption](#state-adoption)):

Before:
```
/
├── aaa-111/              # VM-A's UUID directory
│   └── tpm2/
│       └── tpm2-00.permall
├── nvram/
│   └── vm-a_VARS.fd      # VM-A's name embedded in filename
├── swtpm-localca/
└── lost+found/
```

After:
```
/
├── tpm/                  # renamed from aaa-111/
│   └── tpm2/
│       └── tpm2-00.permall
├── efi/
│   └── efi_vars.fd       # renamed from nvram/vm-a_VARS.fd
├── swtpm-localca/
├── cbt/
├── meta/
└── lost+found/
```

Once the renames are done virt-launcher creates any missing canonical directories (`/tpm/`, `/efi/`, and so on). From then on both gates are satisfied, so every subsequent boot skips migration entirely. Normalization never touches `cbt/`.

### Implicit Persistence When `virtualMachineState` Is Set

When `virtualMachineState` is set, any enabled TPM or EFI feature is treated as persistent even without `persistent: true`. Providing a state PVC already implies the state should be kept, so a separate `persistent: true` on each device is unnecessary:

```yaml
spec:
  template:
    spec:
      domain:
        devices:
          tpm: {}              # automatically persistent
        firmware:
          bootloader:
            efi: {}            # automatically persistent
      virtualMachineState:
        volumeClaimTemplate: {}
```

If `virtualMachineState` is set with no TPM/EFI/CBT, the PVC is created with empty canonical directories.

Setting `persistent: false` on a device is not rejected. The device stays ephemeral and KubeVirt does not write its state to the PVC, same as the implicit API today. The PVC is still provisioned or adopted. If the device is later set persistent, or CBT is enabled, KubeVirt uses the PVC as usual.

### State Adoption

Adoption is the case where VM-B starts against a PVC that VM-A used before, once VM-A is stopped and no longer controls the PVC. For TPM state it works without touching the PVC at all:

1. VM-A ran with symlink: `<stateroot>/aaa-111` → `VMStatePVCMountPath/tpm/`. swtpm wrote state to PVC through the symlink.
2. VM-A stopped. Pod terminated, symlink gone. PVC unchanged.
3. VM-B starts with same PVC. Virt-launcher creates symlink: `<stateroot>/bbb-222` → `VMStatePVCMountPath/tpm/`. Libvirt finds existing state through the new symlink.

The PVC filesystem is identical before and after adoption for TPM and EFI state. Only the ephemeral symlink changes. EFI is even simpler and needs no symlink or rename, since the domain XML points straight at `VMStatePVCMountPath/efi/efi_vars.fd` no matter which VM is running, so VM-B just opens the same file VM-A wrote.

The label on the PVC also lets the controller tell whether another VM already uses it, so adoption of a PVC still in use can be detected.

Adoption doesn't transfer ownership. KubeVirt never takes ownership of a PVC the user references through `source`, and never deletes it. Whether a PVC belongs to a VM is decided by its controller OwnerReference alone: a PVC whose controller is the VM is that VM's, and anything else is the user's.

A PVC whose controller is another VM, for example one created from that VM's template, is not adopted. It is still that VM's state and would be deleted with it. The user releases it first, either by removing that VM's OwnerReference from the PVC, or by deleting the VM with `--cascade=orphan`, which also orphans the VM's other dependents such as its DataVolumes. A VM clone or snapshot copies the state instead of moving it. A PVC with no controller, or with a controller that isn't a VM (such as a DataVolume), can be adopted.

A VM that is refused, because the PVC is in use or controlled by another VM, leaves the PVC unchanged. When adoption succeeds, the adopting VM takes over the lock and mapping labels. A legacy PVC adopted this way is not picked up again by the implicit path, for example by a new VM that reuses the old VM's name.

CBT is the exception. Its metadata tracks block changes for one specific VM's disks and means nothing to a different VM. `meta/cbt-owner` records the UID of the VM that owns `cbt/`. Preparing the PVC compares it with the VM's UID, and clears `cbt/` and rewrites the marker when it is missing or different. The cost is a single full backup on the next backup cycle. The owner is the VM's UID (the VMI's, for a standalone VMI), which exists before the first boot, so a component that prepares the PVC for a stopped VM gets the same result virt-launcher would.

### Other components

A component other than virt-launcher may need to write to the PVC from its own pod, for example while the VM is stopped. Each such component designs its own access. Any such component must:

- follow the [layout contract](#layout-contract), including the preparation step;
- never write while a VM uses the PVC, and keep a VM from starting against the PVC while it writes, through a single exclusion mechanism rather than a second signal next to the in-use lock. A crashed writer must not block the VM forever;
- write files that virt-launcher and QEMU can use on any storage, which rules out relying on `fsGroup`, since its handling depends on the storage class and CSI driver;
- work on clusters with SELinux enforcing. This is open (see [Beta decisions, dependencies and open risks](#beta-decisions-dependencies-and-open-risks)).

These requirements only apply when such a component is enabled, so they don't gate the Beta of this VEP.

### Live Migration

Live migration on RWO needs a new PVC on the destination, which the controller can only create if it has a template.

**RWX:** source and target pods mount the same PVC. State moves over the libvirt migration stream, no second PVC.

**RWO with a template:** the controller creates a new PVC on the destination from the template, migrates over the libvirt stream, and records the new name in `status.virtualMachineStateVolume`. This covers `volumeClaimTemplate` alone and the adoption path (`source` + `volumeClaimTemplate`).

**RWO with `source` only (no template):** the controller has no spec to create a destination PVC, so live migration is blocked with a condition and the reason is surfaced on the VM. The VM still starts and cold-migrates. Users who want RWO live migration on an adopted PVC can add a template.

After a migration the live PVC differs from `source`. Its name is authoritative in `status.virtualMachineStateVolume`, and the label on the PVC lets the controller recover the mapping if it crashes before writing status. Status is updated as part of the handoff, so anything that resolves the PVC afterwards, such as a snapshot, uses the PVC that is actually mounted and not the old one.

### Garbage Collection

- PVCs created from `volumeClaimTemplate` get an OwnerReference to the VM and are deleted with it. When a migration replaces one, Kubevirt deletes the old PVC too.
- PVCs that a restore or clone creates for a VM are owned by that VM, following the restore's `VolumeOwnershipPolicy`, like restored disk PVCs. With `VolumeOwnershipPolicy: None` they have no owner and are treated as the user's.
- PVCs the user references via `source` may not have been created by KubeVirt, so it never deletes them. The user owns their lifecycle, including any left behind after a migration.
- KubeVirt deletes a VMState PVC only when the VM it acts for is the PVC's controller. This applies to every path that cleans up state, including restore and migration. A restore with `VolumeRestorePolicy: InPlace` doesn't overwrite a state PVC the VM doesn't own. It restores into a new PVC instead.

### Behavior

When `virtualMachineState` is set, it takes precedence over implicit creation. VMs without `virtualMachineState` continue using the implicit path unchanged.

### Beta decisions, dependencies and open risks

#### Decisions

- **D1.** Ownership is decided by the controller OwnerReference. PVCs KubeVirt creates (template, restore, clone) belong to their VM. PVCs the user references through `source` are never owned or deleted by KubeVirt ([Garbage Collection](#garbage-collection)).
- **D2.** A PVC controlled by another VM is not adopted until it is released, and a refused VM leaves the PVC unchanged ([State Adoption](#state-adoption)).
- **D3.** Status always names the PVC that holds the live state, and every flow that changes it updates status. A VM that never started is resolved through `source`.
- **D4.** The on-disk layout is a versioned contract, with one preparation step that every writer runs ([Layout contract](#layout-contract)).
- **D5.** Components other than virt-launcher meet the requirements in [Other components](#other-components). Their access model is designed in their own VEP.

#### Dependencies

- A component that writes to the PVC from its own pod designs its access model against D3, D4 and D5. That model needs review from KubeVirt's SELinux and virt-handler owners.

#### Open risks

- **SELinux (MCS).** Access to the VMState PVC from a pod that isn't virt-launcher, on an SELinux-enforcing cluster, is not solved, and it is a security boundary. kubevirtci runs with SELinux disabled, so it can't be tested there, while OpenShift enforces it by default. It must be designed with a KubeVirt SELinux / virt-handler expert and validated on CRC/OpenShift before that component's implementation is committed. A reasonable first step is a test matrix (RWO, RWX, CSI drivers with and without SELinux mount support), designing only what it shows is missing. This VEP doesn't propose a mechanism. Nothing in this VEP adds a non-launcher writer, so this doesn't gate its Beta.
- **Exclusion with a writer that isn't a VMI.** Which single mechanism keeps a VM and another writer apart, and how it recovers when the writer crashes. Owned by the design that introduces such a writer.

#### Follow-ups

- Provisioning the VMState PVC for a VM that never started, opt-in, following the shape of `kubevirt.io/immediate-data-volume-creation`. It needs answers for WaitForFirstConsumer binding, quota and failure reporting.
- Adding `virtualMachineState` to an existing VM. One candidate is allowing a stopped VM to add a `source` that points at its own legacy PVC, which normalization already handles.

## API Examples

### Template (owned PVC)

```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: my-vm
spec:
  template:
    spec:
      domain:
        devices:
          tpm: {}
      virtualMachineState:
        volumeClaimTemplate:
          spec:
            resources:
              requests:
                storage: 100Mi
```

### Adopt an existing PVC

```yaml
virtualMachineState:
  source:
    name: existing-vmstate-pvc
```

### Adopt an existing PVC with RWO live migration support

The source PVC seeds the initial state; the template drives any PVC the controller creates on migration.

```yaml
virtualMachineState:
  source:
    name: existing-vmstate-pvc
  volumeClaimTemplate:
    spec:
      storageClassName: fast
      resources:
        requests:
          storage: 100Mi
```

### Migration with State Preservation

Read the state PVC's name from the VM status, stop the VM, and delete it without its dependents:

```bash
kubectl get vm original-vm -o jsonpath='{.status.virtualMachineStateVolume.persistentVolumeClaimInfo.claimName}'
virtctl stop original-vm
kubectl delete vm original-vm --cascade=orphan
```

```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: migrated-vm
spec:
  template:
    spec:
      domain:
        devices:
          tpm: {}
      virtualMachineState:
        source:
          name: original-vm-state-x7k2p  # the name read from status
```

## Alternatives

### Metadata File on PVC to keep track of VM UUID and name

Rejected due to clone/snapshot desync. Not Kubernetes-native.

TPM and EFI state carry no VM identity. CBT is the exception: `meta/cbt-owner` records the owning VM's UID on purpose, because CBT state is only valid for that VM and must be discarded when another VM adopts the PVC, including through a clone or snapshot.

### Ephemeral Bind Mounts

Rejected because it requires `CAP_SYS_ADMIN`. Cleanup is racy on crash. Symlinks provide identical semantics without these drawbacks.

### Directory Renaming on PVC per Adoption

Instead of symlinks, rename the UUID directory on the PVC to match the new VM's UUID each time a different VM adopts the PVC.

Rejected for a few reasons. It mutates persistent storage on every adoption: the PVC filesystem changes each time a VM starts even though the underlying state (TPM keys, EFI vars) is unchanged, whereas the symlink approach leaves the PVC untouched after the initial write. It is also unsafe on crash, because a rename interrupted by a node crash or pod eviction can leave the directory under neither the old nor the new name, requiring a scan for partial renames; the symlink has no such window since it lives outside the PVC. Finally, it breaks snapshots and clones, since a snapshot taken while the directory still carries VM-A's UUID must be renamed before VM-B can use it, while canonical paths are usable by any VM as-is.

### Transfer ownership on adoption

Move the controller OwnerReference from the old VM to the adopting VM. Rejected: it silently takes the state away from an existing VM, which comes back with empty state on its next start, and it can't apply to PVCs controlled by a DataVolume or another controller, since a PVC has a single controller. Requiring the user to release the PVC makes the handoff explicit.

## Update/Rollback Compatibility

The `DeclarativeVMState` feature gate controls **API admission only**, but not PVC or api management. VMs that were created with `virtualMachineState` in their spec continue using the declarative path even if the gate is later disabled.

With Beta the gate is enabled by default, so the API is accepted without opting in. VMs without `virtualMachineState` are unaffected.

Upgrading changes one Alpha behavior: a VM that adopted a PVC still controlled by another VM is refused on its next start, with a condition that tells the user to release the PVC. Alpha allowed this, but the PVC would have been deleted together with the other VM. Rolling back to Alpha lifts the restriction again. Layout version 1 is unchanged from Alpha, so PVCs prepared by either release work with both.

## Functional Testing Approach

- Template creates owned PVC with canonical structure, deleted with VM
- PVC clone/snapshot: new VM boots with cloned state
- Legacy migration: a new VM, or a restore or clone target, that references a legacy PVC through `source` gets it normalized to the canonical layout
- Adoption of existing PVC: new VM boots with existing state.
- Adopting a PVC controlled by another VM is refused and leaves the PVC unchanged. After the PVC is released, adoption works
- A VM refused because the PVC is in use leaves the PVC unchanged, and the running VM keeps its state across a restart
- A legacy PVC adopted by a declarative VM is not picked up by a new implicit VM with the old name
- Restore and clone: state PVCs created for the target are owned by it, and restoring a VM that adopted a PVC never deletes that PVC, also with `InPlace`
- After an RWO live migration, VMI and VM status name the new PVC, and a snapshot captures it
- Layout: CBT state written for a stopped VM after the preparation step survives the first boot, and a PVC with an unknown layout version is not written to
- A VirtualMachineInstanceReplicaSet with `virtualMachineState` is rejected
- Upgrade from Alpha: a VM that adopted a PVC controlled by another VM gets the release condition

## Implementation History

- v1.10: Alpha. The implementation rejects adding `virtualMachineState` to an existing VM, while the Alpha text described that as the opt-in path for legacy PVCs. The text is corrected for Beta.

## Graduation Requirements

### Alpha (v1.10)

- `DeclarativeVMState` feature gate (opt-in)
- `virtualMachineState` field in `VirtualMachineInstanceSpec`, `virtualMachineStateVolume` (`VolumeStatus`) in VM/VMI status

### Beta (v1.11)

- Feature gate enabled by default
- Ownership rules implemented and covered by functional tests: adoption of a PVC controlled by another VM, refused VMs, restore and clone, `InPlace` restore
- Status names the live PVC after every flow that changes it, including RWO live migration
- Layout contract documented, with the preparation step usable by other components
- Replica sets rejected, and the validation text matching the implementation

#### On-By-Default Readiness

- Known Alpha defects in adoption, restore and migration fixed, with their functional tests passing in CI for one release
- Upgrade from Alpha tested, including the condition for VMs that adopted a PVC controlled by another VM
- No change for VMs without `virtualMachineState`: the implicit path is untouched when the gate is on

### GA

- Feature gate removed
- Decisions on the follow-ups: provisioning for a VM that never started, and adding `virtualMachineState` to an existing VM

## References

- Enhancement issue: [VEP #312](https://github.com/kubevirt/enhancements/issues/312)
- VEP #25: [Storage-agnostic incremental backup using QEMU](../25-incremental-backup/vep.md)
- Upstream libvirt TPM documentation: https://libvirt.org/formatdomain.html#tpm-device
