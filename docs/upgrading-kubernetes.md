# Kubernetes Version Upgrade Runbook

Step-by-step procedure to upgrade the OKE cluster and roll the worker nodes to
the new version, without downtime and without leaving the Always Free tier.
Validated during the `v1.35.2 → v1.36.4` upgrade (December 2026).

## Why manual rolling?

- The cluster is a **Basic cluster** (the free one). Automated node cycling
  (`node_pool_cycling_details`) and graceful eviction settings
  (`node_eviction_node_pool_settings`) are **Enhanced-cluster-only** features;
  the API rejects them on Basic clusters with
  `400-InvalidParameter ... feature restricted to Enhanced clusters`.
  Enhanced clusters also carry an hourly fee, so upgrading the cluster type is
  not an option for this setup.
- The Always Free A1 budget is **4 OCPU / 24GB**, exactly consumed by the two
  `VM.Standard.A1.Flex` workers (2 OCPU / 12GB each). A third "surge" node
  would exceed the free allocation, so nodes must be replaced **one at a
  time**, never scaled up to 3.
- Longhorn runs with **2 replicas on 2 nodes** (one replica per node). Deleting
  a node leaves every attached volume `degraded` with a single replica until
  the replacement node rebuilds it. Deleting the second node before that
  rebuild finishes **destroys the last healthy replica → data loss**.

Useful naming detail: Kubernetes node names are the **private IPs**
(e.g. `10.0.1.99`), while OKE instance names look like
`oke-<cluster>-<nodepool>-<pool>-<index>`. The OKE API identifies nodes by the
**compute instance OCID**, not by either name.

## Prerequisites

- `terraform`, `oci` CLI (configured via `oci setup config`), `kubectl`
  (or the `k` alias) and `jq` on the client.
- Run the terraform/oci commands from [`terraform/infra/`](../terraform/infra).
- The examples use the `us-ashburn-1` endpoint; adjust the region if yours
  differs (`var.region`).
- Longhorn lives in the `longhorn` namespace (not `longhorn-system`).

## 1. Upgrade the control plane and node pool config

Only upgrade to a version listed by `available-kubernetes-upgrades`; jumping
to unlisted versions can break the upgrade path. The [kubelet skew policy][skew]
allows workers to lag up to three minor versions behind the control plane.

```sh
# list the supported upgrade targets
oci ce cluster get --cluster-id $(terraform output --raw k8s_cluster_id) \
  | jq -r '.data."available-kubernetes-upgrades"'

# bump the version variable (example: v1.36.4)
sed -i '' 's/default = "'$(terraform output --raw kubernetes_version)'"/default = "v1.36.4"/' _variables.tf

# upgrades control plane + node pool config (~10 min)
terraform plan
terraform apply
```

The node image is picked automatically by the `jq_query.latest_image` lookup
in `k8s.tf` (latest `aarch64` OKE image matching the version). **Existing nodes
keep their old version** — the new image/version only applies to nodes created
from now on. That's what the rolling below is for.

## 2. Roll the worker nodes (one at a time)

### 2.1 Map Kubernetes nodes to instance OCIDs

```sh
kubectl get nodes -o wide

oci ce node-pool get --node-pool-id $(terraform output --raw node_pool_id) \
  --query 'data.nodes[].{name:name,id:id,ip:"private-ip",version:"kubernetes-version",state:"lifecycle-state"}' \
  --output table
```

Match the `ip` column against the Kubernetes node name to find the
`ocid1.instance...` of the node you want to replace. Ignore entries in state
`DELETED` (historical records).

### 2.2 Cordon and drain

```sh
kubectl cordon <k8s-node-name>
kubectl drain <k8s-node-name> --ignore-daemonsets --delete-emptydir-data
```

All workloads temporarily fit on the remaining node (it already carries the
whole cluster during each replacement window).

### 2.3 Delete the node via OKE (with automatic replacement)

The public OCI CLI has **no `oci ce node` subcommand**; call the `DeleteNode`
API with `raw-request`. Note the singular `/node/` path segment and the
`--target-uri` flag:

```sh
oci raw-request --http-method DELETE \
  --target-uri "https://containerengine.us-ashburn-1.oci.oraclecloud.com/20180222/nodePools/$(terraform output --raw node_pool_id)/node/<instance-ocid>?isDecrementSize=false"
```

- `isDecrementSize=false` keeps the pool at `size=2`, so OKE terminates the old
  instance and **launches a replacement with the new image automatically**.
- **The default (parameter omitted) decrements the pool size** — the node is
  deleted and *no replacement is created*. If that happens, restore the size:

  ```sh
  oci ce node-pool update --node-pool-id $(terraform output --raw node_pool_id) --size 2 --force
  # or simply: terraform apply
  ```

- OKE also performs its own cordon/drain before terminating (default grace
  period 60 min), so the manual drain above is belt-and-suspenders.
- Never use `kubectl delete node`: it only removes the node object from etcd,
  it does not terminate the instance or update the node pool.

### 2.4 Wait for the replacement node

```sh
kubectl get nodes -o wide -w
```

A1 launches in `us-ashburn-1` can be slow due to capacity (OKE retries across
the three availability domains of the pool). Expect anywhere from ~5 to
~40 minutes until the new node is `Ready` on the new version. Only start
worrying after ~40 min; then check the pool state:

```sh
oci ce node-pool get --node-pool-id $(terraform output --raw node_pool_id) \
  --query 'data.{state:"lifecycle-state",details:"lifecycle-details",nodes:nodes[].{name:name,state:"lifecycle-state",version:"kubernetes-version",error:error}}' \
  --output json
```

### 2.5 Wait for the Longhorn rebuild

The new node registers in Longhorn a minute or two after becoming `Ready`
(check `kubectl -n longhorn get nodes.longhorn.io`), then replica rebuilds
start automatically. Watch until every **attached** volume is `healthy` again:

```sh
kubectl -n longhorn get volumes.longhorn.io -w
```

`detached` volumes with robustness `unknown` are unused PVCs and are expected
to stay that way. Rebuilding ~40GB takes a few minutes once it starts.

> [!WARNING]
> Do **not** touch the second old node until the replacement is `Ready` on the
> new version **and** all attached volumes are `healthy` again. Otherwise you
> delete the last healthy replica of those volumes.

### 2.6 Repeat and verify

Repeat 2.1–2.5 for the second old node. Done when:

```sh
kubectl get nodes -o wide          # both nodes Ready, both on the new version
kubectl -n longhorn get volumes.longhorn.io   # attached volumes healthy
terraform plan                     # no drift (pool size back to 2)
```

## 3. Optional: clean up ghost Longhorn nodes

Every replaced node leaves a `nodes.longhorn.io` CR behind with
`Ready=False`, reason `KubernetesNodeGone`. The Longhorn admission webhook
only allows deleting such a node when it has **scheduling disabled, zero
replicas and zero engines**:

```sh
# 1. disable scheduling on the dead nodes
for ip in <dead-node-ips>; do
  kubectl -n longhorn patch nodes.longhorn.io $ip --type merge -p '{"spec":{"allowScheduling":false}}'
done

# 2. delete the leftover replicas on those nodes (must NOT be running;
#    verify with: kubectl -n longhorn get replicas.longhorn.io)
kubectl -n longhorn delete replicas.longhorn.io <replica-names>

# 3. delete the node CRs
kubectl -n longhorn delete nodes.longhorn.io <dead-node-ips>
```

If a replica is the **last replica of its volume**, the webhook refuses to
delete it ("no other healthy replica available ... may still contain data for
recovery"). For volumes whose only replica lived on a long-terminated node the
data is already unrecoverable; the clean path is to delete the corresponding
PVC/PV and the Longhorn volume itself, which removes the replicas and unblocks
the node deletion. Otherwise, just leave that ghost node in place — it is
harmless (`Ready=False`, nothing schedules on it).

## Pitfalls & troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `400-InvalidParameter ... feature restricted to Enhanced clusters` on apply | `node_pool_cycling_details` / `node_eviction_node_pool_settings` on a Basic cluster | Remove both blocks; roll nodes manually (this runbook) |
| `No such command 'node'` | Public OCI CLI has no `ce node` group | Use `oci raw-request` against the DeleteNode API |
| `No such option '--target-url'` | Wrong flag name | It's `--target-uri` |
| Node deleted, no replacement created | `DeleteNode` defaults to decrementing the pool size | `oci ce node-pool update --size 2 --force` (or `terraform apply`); next time pass `?isDecrementSize=false` |
| Volumes stay `degraded` after replacement | New node not `Ready`/registered in Longhorn yet, or rebuild still running | Check `kubectl get nodes` and `kubectl -n longhorn get nodes.longhorn.io`; wait |
| Node launch takes forever | A1 `OutOfHostCapacity` in the region, OKE retries across ADs | Wait up to ~40 min before investigating |
| Webhook denies node deletion | `allowScheduling: true` and/or replicas still on the node | Patch `allowScheduling=false`, delete the stopped replicas first |
| Webhook denies replica deletion | Replica is the last copy of its volume | Delete the volume/PVC first (data already lost) or leave it |
| `kubectl delete node` "worked" but instance still runs | It only removes the etcd object | Always delete via the OKE API |

## References

- [Comparing Enhanced Clusters with Basic Clusters][basic-vs-enhanced]
- [OKE Kubernetes versions][oke-versions]
- [Kubernetes version skew policy][skew]
- [DeleteNode API reference][delete-node]

[basic-vs-enhanced]: https://docs.oracle.com/en-us/iaas/Content/ContEng/Tasks/contengcomparingenhancedwithbasicclusters_topic.htm
[oke-versions]: https://docs.oracle.com/en-us/iaas/Content/ContEng/Concepts/contengaboutk8sversions.htm
[skew]: https://kubernetes.io/releases/version-skew-policy/#kubelet
[delete-node]: https://docs.oracle.com/iaas/api/#/en/containerengine/20180222/NodePool/DeleteNode
