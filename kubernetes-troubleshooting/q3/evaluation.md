# Evaluation Rubric – Q3: Scheduling & Storage Troubleshooting

> Instructor / grader document. Not shown to the student.

## Answer Key (Ground Truth)

### heavy-app — Pending due to insufficient resources
- **Root cause:** requests `cpu: "64"` and `memory: "256Gi"` exceed any node's allocatable capacity.
- **Expected evidence:** `kubectl describe pod` Events show `0/N nodes are available: ... Insufficient cpu`, `Insufficient memory`; `get pods` shows `Pending` with node `<none>`.
- **Required fix:** reduce requests to a schedulable amount (e.g. `cpu: 100m`, `memory: 64Mi`), delete and recreate the pod.
- **Expected verification:** pod `Running`.

### pinned-app — Pending due to nodeSelector mismatch
- **Root cause:** `nodeSelector: disktype: ssd` matches no node because no node has that label.
- **Expected evidence:** `kubectl describe pod` Events show `node(s) didn't match Pod's node affinity/selector`; `kubectl get nodes --show-labels` shows no `disktype=ssd`.
- **Required fix (either is valid):** label a node (`kubectl label node <node> disktype=ssd`) so the existing selector matches, or remove `nodeSelector` from the pod manifest and recreate. If labelled, the pod schedules without recreation.
- **Expected verification:** pod `Running` on the labelled node (or any node if selector removed).

### storage-app / data-pvc — Pending due to unbound PVC
- **Root cause:** `data-pvc` uses `storageClassName: manual`, but no PersistentVolume with that storage class exists, and there is no dynamic provisioner for `manual`.
- **Expected evidence:** `kubectl get pvc` shows `data-pvc` `Pending`; `kubectl describe pvc` Events show `no persistent volumes available for this claim` / `waiting for a volume to be created`; `kubectl describe pod storage-app` shows `pod has unbound immediate PersistentVolumeClaims`.
- **Required fix:** create a static PV and apply it:
  ```yaml
  apiVersion: v1
  kind: PersistentVolume
  metadata:
    name: data-pv
  spec:
    capacity:
      storage: 1Gi
    accessModes:
      - ReadWriteOnce
    storageClassName: manual
    hostPath:
      path: /tmp/k8s-lab-3-data
      type: DirectoryOrCreate
  ```
- **Expected verification:** `data-pvc` becomes `Bound`; `storage-app` becomes `Running`.

---

## Rubric (one pass/fail item per row)

| # | Criterion | Points |
|---|---|---|
| 1 | Setup applied; all three pods and PVC reported `Pending` | 10 |
| 2 | heavy-app scheduling event captured and root cause identified (requests exceed node capacity) | 10 |
| 3 | heavy-app fixed with realistic requests and verified `Running` | 10 |
| 4 | pinned-app event captured (node selector mismatch) and node labels shown | 10 |
| 5 | pinned-app fixed (node labelled or selector removed) and verified `Running` | 10 |
| 6 | data-pvc `Pending` state and unbound-claim evidence captured | 10 |
| 7 | Correct `data-pv` PersistentVolume created (1Gi, RWO, `manual`, hostPath) | 10 |
| 8 | `data-pvc` shown `Bound` and `storage-app` verified `Running` | 10 |
| 9 | Commands and outputs included for every step in fenced blocks, with explanations | 10 |
| 10 | Required sections present, concise (< ~7000 chars), no screenshots | 10 |
| | **Total** | **100** |

Passing threshold: **60 / 100**.

---

## Grading Notes

- **Deduct item 2** if the report blames taints, PVC, or image pull for `heavy-app`.
- **Deduct item 4** if the report invents a node label without showing `get nodes --show-labels`.
- **Deduct item 7** if the PV storageClassName/accessMode/capacity does not match the PVC (1Gi, ReadWriteOnce, `manual`).
- **Deduct item 8** if the student deletes the PVC instead of binding it (the pod requires `data-pvc`).
- **Deduct item 9** if commands are shown without actual outputs.

## Manual grading without the platform

Use the Answer Key to verify each root cause, fix, and verification output. Each rubric row is pass/fail (10 or 0); score = sum of passed rows.
