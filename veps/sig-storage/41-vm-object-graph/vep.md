# VEP #41: Object Graph API for VM Dependencies

## VEP Status Metadata

### Target releases

- This VEP targets alpha for version: v1.6
- This VEP targets beta for version: v1.11
- This VEP targets GA for version:

### Release Signoff Checklist

Items marked with (R) are required *prior to targeting to a milestone / release*.

- [x] (R) Enhancement issue created, which links to VEP dir in [kubevirt/enhancements] : https://github.com/kubevirt/enhancements/issues/41
- [x] (R) Alpha target version is explicitly mentioned and approved
- [ ] (R) Beta target version is explicitly mentioned and approved
- [ ] (R) GA target version is explicitly mentioned and approved

## **Overview**

This is a proposal to include an `Object Graph` API in KubeVirt to represent VM and VMI dependencies and their relationships. Given a VM or VMI, the API returns the set of objects it depends on to be defined and to run. It is meant as a general-purpose dependency inventory rather than something tied to a single workflow: backup and restore, cross-cluster migration, GitOps and configuration management, disaster recovery, troubleshooting, and KubeVirt-internal tooling all need the same set of objects.

The alpha implementation shipped in v1.6 behind the `ObjectGraph` feature gate. This revision of the VEP describes the design we intend to graduate to beta. Since the wire format and behavior are much harder to change once we are in beta, and since feedback during alpha surfaced a number of concrete gaps, we take the opportunity to change the wire format and the way options are passed now. These are breaking changes, and they all happen while the feature is still alpha and gated.

## **Motivation**

As new features continue to be added to KubeVirt, the graph of objects related to VMs (DataVolumes, PersistentVolumeClaims, InstanceTypes, Preferences, Secrets, ConfigMaps, NetworkAttachmentDefinitions, backend-storage PVCs, etc.) continues to expand. Any tool or user that needs to reason about a VM as a whole, rather than about a single object, has to reconstruct this set by hand today. This is error-prone and tends to drift as KubeVirt evolves.

Some of the consumers we have in mind:

- **Backup and restore:** the set of objects that must be captured, and later recreated, for a VM.
- **Cross-cluster migration and DR:** the set that must be replicated to a target cluster, telling apart state that has to be copied from resources the target regenerates on its own.
- **GitOps and configuration tooling:** the objects that make up a VM's desired state and should be tracked, exported, or reconciled, separating user-authored config from controller-generated artifacts.
- **Users and cluster admins:** impact analysis and troubleshooting ("what does this VM actually depend on, and what breaks if I delete this ConfigMap?").
- **KubeVirt developers:** a single, maintained place where a VM's dependency relationships live, updated alongside feature work.

Backup and restore vendors were the first to build against the alpha API, and they are also the most demanding consumer, so most of the gaps we know about were reported by them. These gaps are not specific to backup, though; they apply to all of the consumers above, and we would like to address them before the surface is frozen at beta:

- **Fan-out cost.** One `GET` per VM means that namespace-wide or multi-VM operations (backup, migration, inventory) issue N calls, which adds latency and load on the apiserver.
- **Untyped outcomes.** When the feature gate is off, the response is a `400` whose only signal is a human-readable message, so consumers have to substring-match on it. There is no clean way to tell `NotFound` apart from a transient `Unavailable` or from `FeatureGateDisabled`.
- **Coarse filtering.** Options travel in the body of a `GET` request. Labels only expose the coarse `kubevirt.io/dependency-type`, with no way to distinguish durable state from controller-generated runtime artifacts. Invalid selectors currently fail open, and filtering happens after the full graph has already been built.
- **`Kind` vs. plural resource.** The API exposes `Kind` (`PersistentVolumeClaim`), while dynamic clients and tooling such as Velero key off plurals (`persistentvolumeclaims`).
- **Tree ergonomics.** The hierarchical tree duplicates shared referents and nests inconsistently, so every consumer ends up doing its own dedup and flatten.

## **Goals**

- Provide a stable, complete and predictable dependency set for a VM or VMI that any consumer (backup, migration, GitOps, DR, troubleshooting) can treat as the source of truth.
- Make node identity unambiguous and ready for the dynamic client (group, version, resource, kind).
- Classify nodes, both by type and by lifecycle, so a consumer can derive the subset it needs on the server side, without walking the whole graph.
- Support namespace and multi-VM fan-out in a single request, with partial-success semantics.
- Allow computing a graph from a supplied manifest, so consumers can enumerate dependencies for a VM that does not (yet) exist in the cluster.
- Return typed, machine-readable error reasons.
- Keep the graph logic reusable as a library (a pure `spec+status -> graph` core, with the live lookups kept separate) instead of locking it behind the REST handler.

## **Non-Goals**

- Reimplementation of existing VM/VMI specs.
- Building a generic Kubernetes-wide graph system.
- Prescribing any single consumer's workflow (backup, migration, GitOps). The API returns the classified dependency set and lets consumers decide how to use it.
- Guaranteeing that referents exist by default. Existence resolution is opt-in.

## **User Stories**

1. As a KubeVirt user or admin, I want to retrieve the full set of a VM/VMI's dependencies, so I can understand and troubleshoot what it needs to run.
2. As a backup partner, I want a way to identify a list of a VM's related objects so I can comprehensively back up and restore everything a VM needs.
3. As a consumer operating on many VMs (namespace backup, bulk migration, inventory), I want graphs for all selected VMs in a single call, with per-VM errors, so fan-out stays cheap and resilient.
4. As a consumer, I want to filter the set by classification, for example durable state vs. controller-generated runtime artifacts, or by resource type, without having to post-process the whole graph.
5. As a platform operator, I want to replicate a VM across clusters (migration or DR) and identify which dependencies must be copied and which the target regenerates.
6. As a GitOps or configuration tool, I want the objects that make up a VM's desired state, with user-authored config separated from controller-generated artifacts, so I can track, export or reconcile the right set.
7. As a KubeVirt developer, I want a specific place to keep the object graph code updated when I introduce code that changes the relationship of a VM to its dependent objects.
8. As a consumer, I want to compute a VM's dependency graph from a supplied manifest (a backed-up VM at restore time, or a VM that has not been created yet for pre-apply or migration planning), even though the object does not exist in the cluster.

## **Repos**

- [KubeVirt](https://github.com/kubevirt/kubevirt)
- [KubeVirt Velero Plugin](https://github.com/kubevirt/kubevirt-velero-plugin)

## **Design**

### Summary of changes from alpha

| Area | Alpha (v1.6) | Beta |
|---|---|---|
| Graph shape | Hierarchical tree (`children`), duplicated referents | Flat, deduped node list with `parentRef` |
| Node identity | `TypedObjectReference` (`apiGroup`, `Kind`, name, ns) | `group`/`version`/`resource` (plural)/`kind`/`ns`/`name`/`uid` |
| Labels | `kubevirt.io/dependency-type` (one axis) | `objectgraph.kubevirt.io/type` and `objectgraph.kubevirt.io/lifecycle` |
| Options transport | Body on `GET` | Query params on `GET`, body on batch `POST` |
| Fan-out | 1 GET per object | Batch endpoint, partial success |
| Errors | `400` with message only | Typed reasons (`FeatureGateDisabled`/`NotFound`/`Unavailable`/`Invalid`) |
| Bad selector | Fails open (includes all) | Fails closed (`Invalid`) |
| Node completeness | Missing sysprep, ephemeral | Adds sysprep, ephemeral; memoryDump labeled `runtime`; containerDisk as external ref |

### Graph Representation

For beta we return a **flat, deduplicated list** of dependency nodes in a deterministic order. This reverses the hierarchical decision made for alpha (see *Alternatives Considered*). The one relationship that is actually meaningful in practice, "this object is materialized or owned by that one" (for example a PVC by its DataVolume), is kept through an optional `parentRef` instead of nesting. This way every consumer gets exactly one node per real object and no longer has to flatten and dedup the tree itself.

#### API Schema

```go
// ObjectGraphObjectID uniquely identifies a referenced object and is dynamic-client-ready.
type ObjectGraphObjectID struct {
    Group     string `json:"group"`               // "" for core
    Version   string `json:"version,omitempty"`   // best-effort
    Resource  string `json:"resource"`            // PLURAL, e.g. "persistentvolumeclaims"
    Kind      string `json:"kind"`                // e.g. "PersistentVolumeClaim"
    Namespace string `json:"namespace,omitempty"` // empty => cluster-scoped
    Name      string `json:"name"`
    UID       string `json:"uid,omitempty"`       // set only when resolved from a live object
}

// ObjectGraphNode represents an individual dependency.
//
// +k8s:deepcopy-gen:interfaces=k8s.io/apimachinery/pkg/runtime.Object
type ObjectGraphNode struct {
    ObjectGraphObjectID `json:",inline"`
    // Labels carries the classification axes. See "Labels".
    Labels map[string]string `json:"labels,omitempty"`
    // Optional indicates the referent may legitimately not exist. Pointer so consumers can
    // distinguish "explicitly required" (false) from "unset" for reporting.
    Optional *bool `json:"optional,omitempty"`
    // ParentRef points at the node this one is materialized/owned by, if any.
    ParentRef *ObjectGraphObjectID `json:"parentRef,omitempty"`
}

// ObjectGraph is the graph for a single VM/VMI.
//
// +k8s:deepcopy-gen:interfaces=k8s.io/apimachinery/pkg/runtime.Object
type ObjectGraph struct {
    metav1.TypeMeta `json:",inline"`
    Root  ObjectGraphObjectID `json:"root"`  // which node is the VM/VMI itself
    Nodes []ObjectGraphNode   `json:"nodes"` // deduped by identity, deterministically ordered
}

// ObjectGraphOptions holds filtering/behavior options (query params on GET; body on batch).
type ObjectGraphOptions struct {
    // IncludeOptional includes nodes whose referent may legitimately be absent. Default true.
    IncludeOptional *bool `json:"includeOptional,omitempty"`
    // LabelSelector filters nodes by their labels. Invalid selectors fail closed (Invalid).
    LabelSelector *metav1.LabelSelector `json:"labelSelector,omitempty"`
    // ResolveExistence, when true, sets ObjectGraphObjectID.UID / presence by checking the
    // cluster. Opt-in because it adds live reads and latency. Default false.
    ResolveExistence *bool `json:"resolveExistence,omitempty"`
}

// --- Batch types ---

// ObjectGraphList is returned by the batch endpoint.
//
// +k8s:deepcopy-gen:interfaces=k8s.io/apimachinery/pkg/runtime.Object
type ObjectGraphList struct {
    metav1.TypeMeta `json:",inline"`
    Items []ObjectGraphResult `json:"items"`
}

// ObjectGraphResult is a per-object outcome (partial success).
type ObjectGraphResult struct {
    Ref   ObjectGraphObjectID `json:"ref"`
    Graph *ObjectGraph        `json:"graph,omitempty"`
    Error *ObjectGraphError   `json:"error,omitempty"`
}

// ObjectGraphError is a machine-readable per-item failure.
type ObjectGraphError struct {
    Reason  string `json:"reason"` // FeatureGateDisabled|NotFound|Unavailable|Invalid
    Message string `json:"message"`
}

// ObjectGraphBatchRequest is the body of the batch endpoint. Callers may supply an explicit
// list of names, a VM/VMI label selector, and/or inline manifests (union). Names/Selector
// resolve objects that exist in the cluster; Objects are computed from the supplied manifest
// and need NOT exist (restore / DR).
type ObjectGraphBatchRequest struct {
    Kind          string                `json:"kind"`                    // VirtualMachine | VirtualMachineInstance
    Names         []string              `json:"names,omitempty"`         // must exist in cluster
    Selector      *metav1.LabelSelector `json:"selector,omitempty"`      // must exist in cluster
    // Objects carries inline VM/VMI manifests (decoded per Kind). These need NOT exist in the
    // cluster; the graph is computed purely from the supplied spec+status. Enables restore/DR
    // when the VM has already been deleted.
    Objects       []runtime.RawExtension `json:"objects,omitempty"`
    Options       *ObjectGraphOptions   `json:"options,omitempty"`
}
```

### Node identity and the Kind/plural contract

Every node carries both `kind` (`PersistentVolumeClaim`) and `resource`, the plural `persistentvolumeclaims`, along with `group` and a best-effort `version`. With those a consumer can build a `GroupVersionResource` and use the dynamic client without guessing. `uid` is only populated when the node was resolved from a live object (always for the launcher pod and the backend-storage PVC, and for spec-derived nodes only when `resolveExistence` is set), which lets restore detect when a referent has been recreated. We document the plural-vs-Kind contract and keep it stable for beta.

### Labels

Every node carries two orthogonal, documented axes with a fixed set of values:

| Label key | Values | Meaning |
|---|---|---|
| `objectgraph.kubevirt.io/type` | `storage`, `network`, `compute`, `config` | categorization by domain |
| `objectgraph.kubevirt.io/lifecycle` | `persistent`, `runtime` | durable state vs. controller-generated |

The `lifecycle` axis is deliberately kept consumer-neutral: it describes the object itself, and each consumer maps it to its own workflow.

- **`persistent`:** durable state or config that the user, or an operation, has to own, because KubeVirt does not regenerate it. This includes DataVolumes, PVCs, the backend-storage PVC, ConfigMaps, Secrets, ServiceAccounts, ControllerRevisions, NADs, instancetypes and preferences, the sysprep source, and the VM/VMI object itself.
- **`runtime`:** things reconstructed by KubeVirt controllers from the persistent set, such as the launcher pod, the child VMI node in a VM graph, and the memoryDump.

Together with `optional`, these two axes let a consumer derive the subset it cares about on the server side:

| Consumer intent | Filter |
|---|---|
| Full dependency inventory | all nodes |
| Objects to replicate or recreate (backup capture, migration copy, GitOps desired state) | `lifecycle=persistent` |
| Controller-generated artifacts to skip (do not copy or recreate) | `lifecycle=runtime` |
| Only storage or only network dependencies | `type=storage` / `type=network` |
| Hard requirements (must exist) | `optional != true` |

Labels are an open map, and consumers are expected to ignore keys and values they do not recognize. That way we can add more axes after beta without breaking anyone.

### Optional semantics

`Optional` only means that the referent may legitimately not exist, for example a ConfigMap volume that is marked optional in the spec, or a cluster-scoped instancetype the VM points at. It does not mean "not required for the VM to run"; that distinction is what `lifecycle` is for. So NADs are not marked optional, since a VM does need its NAD, and volume-level `Optional` on ConfigMap and Secret volumes is honored.

### API Endpoints

Single object, with options passed as query parameters (no body on `GET`):

```
GET  /apis/subresources.kubevirt.io/v1/namespaces/{ns}/virtualmachines/{name}/objectgraph
        ?includeOptional=true&labelSelector=...&resolveExistence=false
GET  /apis/subresources.kubevirt.io/v1/namespaces/{ns}/virtualmachineinstances/{name}/objectgraph
        ?includeOptional=true&labelSelector=...&resolveExistence=false
```

Batch, for namespace or multi-VM fan-out (`POST` with a body, partial success):

```
POST /apis/subresources.kubevirt.io/v1/namespaces/{ns}/objectgraphs
     body: ObjectGraphBatchRequest  ->  ObjectGraphList
```

### Filtering behavior

An invalid `labelSelector` returns `Invalid` rather than silently including everything. Filtering also reduces the work the server does, not just the size of the response: when the effective filter excludes `lifecycle=runtime` (or `type=compute`), the server skips the launcher-pod lookup entirely.

### Error model

We return stable, machine-readable reasons, both on `metav1.Status` for the single-object endpoint and in each `ObjectGraphResult.Error` for the batch endpoint:

| Situation | HTTP | Reason |
|---|---|---|
| Feature gate off | 400 | `FeatureGateDisabled` |
| VM/VMI not found | 404 | `NotFound` |
| Transient live-read failure | 503 | `Unavailable` |
| Bad selector / options | 400 | `Invalid` |

A VM that needs backend storage but whose backend PVC has not been created yet returns a partial graph (the backend-PVC node is omitted or marked `optional`) rather than an error. A read should not fail just because something is still being provisioned.

### Computing a graph from a supplied object

Several consumers need a graph for an object that is not present in the cluster:

- **Restore:** the VM was deleted after being backed up and has to be re-derived at restore time.
- **GitOps / pre-apply:** enumerate what a VM will need before it is created.
- **Migration / DR planning:** enumerate dependencies from a manifest to stage on a target cluster.

We cover this with two mechanisms, without weakening the live subresource:

1. **The graph as a point-in-time artifact.** The graph is a snapshot of dependencies at the moment it was taken. A consumer that already has one (for example, a backup that captured and stored it) should reuse it directly, without reading the (possibly absent) VM from the cluster. This is the most accurate option, since it reflects the exact live-resolved dependencies (uids, the backend-storage PVC a live lookup found) as they were, and is not affected by changes in the graph logic between KubeVirt versions. This is the recommended path where it is available.

2. **Compute from manifest.** The batch endpoint accepts inline VM/VMI manifests through `ObjectGraphBatchRequest.Objects`. The server computes the graph as a pure function of the supplied `spec + status`, so the object does not need to exist in the cluster. The per-object subresource is unchanged and still requires the object to exist; this capability lives only on the collection `POST`, so nothing is removed.

   Because the object is absent, live-only nodes cannot be resolved: the launcher pod is `runtime` (controllers regenerate it) and is omitted, and the VM backend-storage PVC is currently a live lookup, so it will be missing unless it is already present in the supplied status. To close that last gap we plan to surface the backend-storage PVC name in the VM status (this addresses the existing TODO in `pkg/storage/utils/volumes.go`), which makes the VM graph fully derivable from `spec + status`. Together with `resolveExistence`, this also lets consumers check which referents currently exist, for example for drift detection in GitOps or for pre-restore checks.

Since `Objects` is client-provided, the pure graph library has to be defensive against partially populated or arbitrary specs and must not panic.

### Included Resources

#### KubeVirt-native / Kubernetes resources

The object graph tracks the core KubeVirt and Kubernetes resources that are critical to VM lifecycle and behavior:

- **Instance type and preference `ControllerRevision`** (`status.instancetypeRef` / `status.preferenceRef`, falling back to the spec `revisionName`).
- **Instancetype and Preference** (namespaced and cluster-scoped), marked `optional`.
- **VirtualMachineInstance** (in VM graphs), marked `runtime`.
  - **virt-launcher Pod**, matched by label plus ownerRef/annotation, marked `runtime`.
- **Volumes:**
  - **DataVolume** (plus its materialized PVC, linked through `parentRef`)
  - **PersistentVolumeClaim**
  - **ConfigMap** (honoring volume-level `optional`)
  - **Secret** (honoring volume-level `optional`)
  - **ServiceAccount**
  - **cloudInitNoCloud / cloudInitConfigDrive** user- and network-data Secrets
  - **Sysprep** (Secret or ConfigMap), new at beta
  - **Ephemeral** backing PVC, new at beta
  - **MemoryDump** PVC, labeled `runtime`
  - **ContainerDisk**, represented as an external reference (an image, not a Kubernetes object)
- **AccessCredentials:** SSH and user-password Secrets.
- **Backend-storage PVC** (persistent TPM/EFI/NVRAM), identified from the VMI status, or by the persistent-state PVC label for VMs.

The code keeps a `default` branch that logs any unrecognized volume source or access-credential source, so that future additions cannot silently fall out of the graph.

#### External Resources

KubeVirt does not own all of the resources involved in VM operations. Some critical ones are managed by other components or projects (for example Multus and IPAM extensions), but are still essential to VM functionality in operations like backup and restore or cross-cluster live migration. Examples include network-related resources like **NetworkAttachmentDefinitions** and **IPAMClaims**.

We include these through a generic mechanism, using the dynamic client on unstructured objects, so KubeVirt does not have to import downstream CRDs. To qualify for inclusion, an external resource has to be:

1. **Relevant** to a KubeVirt-supported VM/VMI operation (for example cross-cluster live migration).
2. **Referenced** in the VM/VMI spec (such as NADs in `networks[*]`), or handled by a KubeVirt-owned project (such as IPAMClaims from [`kubevirt/ipam-extensions`](https://github.com/kubevirt/ipam-extensions)).
3. **Discoverable**, meaning there is a reliable way to associate it with a VM or VMI (a spec/status reference, or a KubeVirt-defined label, as in the [`ipam-extensions` controller logic](https://github.com/kubevirt/ipam-extensions/blob/5030f613e1d1aa372e38946686392989500fb79c/pkg/vminetworkscontroller/vmi_controller.go#L95)).
4. **Dependency-free**, accessed via the dynamic client as an unstructured object, without importing any external dependencies into the KubeVirt codebase.
5. **Limited in scope**, meaning we only need its metadata, and the inclusion logic stays isolated to the object graph package.

`containerDisk` images are represented under this same external-reference model (no group or resource, with a distinct kind), so that consumers can see the image reference a VM depends on.

#### Example Output

```json
{
  "root": {
    "group": "kubevirt.io", "version": "v1", "resource": "virtualmachines",
    "kind": "VirtualMachine", "namespace": "default", "name": "vm-cirros"
  },
  "nodes": [
    {
      "group": "kubevirt.io", "version": "v1", "resource": "virtualmachines",
      "kind": "VirtualMachine", "namespace": "default", "name": "vm-cirros",
      "labels": { "objectgraph.kubevirt.io/type": "compute",
                  "objectgraph.kubevirt.io/lifecycle": "persistent" }
    },
    {
      "group": "cdi.kubevirt.io", "version": "v1beta1", "resource": "datavolumes",
      "kind": "DataVolume", "namespace": "default", "name": "cirros-dv",
      "labels": { "objectgraph.kubevirt.io/type": "storage",
                  "objectgraph.kubevirt.io/lifecycle": "persistent" }
    },
    {
      "group": "", "version": "v1", "resource": "persistentvolumeclaims",
      "kind": "PersistentVolumeClaim", "namespace": "default", "name": "cirros-dv",
      "labels": { "objectgraph.kubevirt.io/type": "storage",
                  "objectgraph.kubevirt.io/lifecycle": "persistent" },
      "parentRef": {
        "group": "cdi.kubevirt.io", "version": "v1beta1", "resource": "datavolumes",
        "kind": "DataVolume", "namespace": "default", "name": "cirros-dv"
      }
    },
    {
      "group": "", "version": "v1", "resource": "pods",
      "kind": "Pod", "namespace": "default", "name": "virt-launcher-vm-cirros-frn9h",
      "uid": "3f2b...",
      "labels": { "objectgraph.kubevirt.io/type": "compute",
                  "objectgraph.kubevirt.io/lifecycle": "runtime" }
    }
  ]
}
```

## Alternatives Considered

### Hierarchical tree (the alpha design)

The alpha implementation returned a tree, with each node carrying its `children`. We reverse this for beta because in practice, for every consumer we know of:

- Shared referents ended up duplicated, and the nesting was inconsistent. A DataVolume's PVC was nested, while a plain PVC volume was top-level, and the launcher pod was nested under the VMI in a VM graph but top-level in a VMI graph. Every consumer had to flatten and dedup this itself.
- Consumers iterate over the dependency set. Where order does matter, such as recreate order at restore time, the `lifecycle` labels and `parentRef` express it better than tree depth does.
- A flat, deduped list is simpler to filter on the server side, and easier to reason about as the number of dependencies grows.

`parentRef` keeps the one relationship that is actually useful (materialization and ownership) without bringing the tree back.

### Naming

We keep the `ObjectGraph` name for continuity with the alpha subresource, even though the output is now flat. `DependencyList` was considered but did not seem worth the churn of a rename.

## **Scalability**

Each single-object graph is scoped to a single VM or VMI and is generated on demand by virt-api. The batch endpoint folds the fan-out for any namespace or multi-VM operation (backup, migration, inventory) into one request, which reduces apiserver load and latency. Filters that exclude runtime nodes let the server skip the live pod lookups, so filtered queries also do less work.

## **Update/Rollback Compatibility**

- The beta wire-format and options-transport changes are breaking, but they land while the feature is still alpha and gated, so no released stable surface changes.
- Non-intrusive addition via subresources, and safe to enable or disable per version.
- The one spec/status change is additive: surfacing the backend-storage PVC name in the VM status (a new status field). No existing field changes, and it is safe to roll back, since the field is simply re-derived on the next reconcile.
- No changes to existing VM/VMI specs.

### API Stability Guarantees (committed at beta)

Once beta ships, the following become contractual and will not change without a new major-version migration:

- The **node identity fields** (`group`, `version`, `resource`, `kind`, `namespace`, `name`, `uid`) and the plural-`resource`/`kind` contract.
- The **label keys** `objectgraph.kubevirt.io/type` and `objectgraph.kubevirt.io/lifecycle`, and their documented value sets. New values or new label keys may be added, and consumers are expected to ignore keys and values they do not recognize, which is what keeps those additions non-breaking.
- The **`optional` semantics** ("the referent may legitimately not exist"), as distinct from `lifecycle`.
- The **error reason strings** (`FeatureGateDisabled`, `NotFound`, `Unavailable`, `Invalid`).
- The **consumer-derivable subsets** (full inventory, the `lifecycle`-based replicate/skip split, the `type`-based storage/network split, and the `optional`-based hard-requirement set) and the filters that produce them.

Node coverage, meaning which dependency types show up, may expand across versions. We publish a required-vs-optional matrix per CNV version so that consumers can reason about the differences.

## **Security Considerations**

- **Authorization:** the per-object subresources are guarded by the existing `virtualmachines/objectgraph` and `virtualmachineinstances/objectgraph` RBAC. The batch collection endpoint needs an analogous verb on the `objectgraphs` collection resource, and callers must be authorized in the target namespace.
- **Compute from manifest:** the batch endpoint accepts client-supplied VM/VMI manifests and runs the dependency logic over them. There is precedent for this in the `expand-spec` subresource, which likewise processes a supplied VM. It is read-only and persists nothing, but the graph library has to be hardened against partial or malformed input (no panics, bounded work). It does not read arbitrary cluster objects on the caller's behalf beyond the same live lookups the normal path performs, and only when the referenced object exists.
- **Information exposure:** the graph only returns object references (identity and labels), never the contents of objects (no Secret or ConfigMap data), so it does not widen data exposure beyond what listing those objects would already allow.

## **Graduation Criteria**

### Alpha to Beta

- Wire format, labels, `optional` semantics, transport, the batch endpoint, typed errors and node completeness are all implemented behind the gate (Implementation Phases 1 to 5).
- The VM graph is fully derivable from `spec + status` (the backend-storage PVC name is surfaced in status), so compute-from-manifest works for both VM and VMI.
- Test coverage closes the alpha gaps: VM/VMI parity, dedup, deterministic ordering, cross-namespace references, non-existent referents, persistent EFI and TPM backend PVCs, feature-gate-disabled behavior, and the partial-graph path.
- User-facing documentation is published (the contract page and the required-vs-optional matrix).
- At least one partner (for example the Velero plugin, or Cohesity) validates the beta API against a real backup and restore flow, including restore of a deleted VM through compute-from-manifest.

### Beta to GA

- The API stays stable across at least one release, with no breaking changes forced by feedback.
- The external-resource inclusion mechanism is finalized (NADs, and an explicit decision on IPAMClaims).
- The Velero plugin, and possibly other partners, ship on the API.
- The batch endpoint is validated at namespace-sized fan-out.

## **Functional Testing Approach**

- Unit tests against the pure, reusable graph library (`spec+status -> graph`), covering every volume, credential and network node type, dedup, deterministic ordering, `optional` and `lifecycle` labeling, and the partial-graph path when the backend PVC has not been created yet.
- E2E tests covering the single and batch endpoints, query-param options, partial success, fail-closed selectors, work-reducing filters, typed error reasons, VM/VMI parity, and feature-gate-disabled behavior.

## **Implementation Phases**

1. **Library extraction (non-breaking).** Move the graph logic into a reusable `pkg/objectgraph` package, with a pure `Build(spec+status)` core and the live enrichers (launcher pod, VM backend-storage PVC) kept separate. Lock the current behavior with golden tests first.
2. **Wire format, labels, completeness and fixes (breaking).** The flat deduped node list, identity with a plural resource and uid, the two-axis labels, the corrected `optional` semantics, the new node types (sysprep, ephemeral, memoryDump, containerDisk), the `default` log branches, and the backend-PVC partial-graph fix. Surface the backend-storage PVC name in the VM status so the VM graph is fully derivable from `spec + status` (needed for compute-from-manifest).
3. **Transport (breaking).** Query-param options for the single-object endpoint, and the batch `POST` endpoint with partial success and all of the selection modes (names, selector, and inline `Objects` manifests for restore and deleted VMs), fail-closed selectors, work-reducing filters, and opt-in existence resolution.
4. **Typed errors.** Stable reasons on both the single and batch responses.
5. **virtctl and client-go.** Update the flags and output, add batch support, fix the `--selector` example, and regenerate the clients and mocks.
6. **Docs.** A contract page covering the label values, the derived sets, the plural/Kind contract, the error reasons, the required-vs-optional-per-version matrix, the VM/VMI differences, and a note on migrating from the tree to the flat format.
7. **Beta flip.** Verify the graduation criteria and flip the `ObjectGraph` gate to beta.

## **Feature Lifecycle Phases**

- **Alpha (v1.6+):**
  - Initial hierarchical implementation with basic filtering.
  - Generic inclusion mechanism for external resources (NADs) explored.
- **Beta (v1.11):**
  - Flat deduped wire format, two-axis labels, batch API, and typed errors (this revision).
  - Finalized external-resource inclusion (NADs, and a decision on IPAMClaims).
  - Adapt external repos (for example the Velero plugin) to the beta API.
  - Documented required-vs-optional matrix and stability guarantees.
- **GA:**
  - Improvements based on feedback, and possibly watch semantics and informer-backed reads.
