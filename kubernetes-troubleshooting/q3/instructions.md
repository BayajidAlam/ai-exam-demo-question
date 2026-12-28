## Q3 Instructions — Scheduling & Storage Troubleshooting

## Deliverable

One file: `scheduling-report.md`

Put every command in a fenced ` ```bash ``` ` block, immediately followed by its full terminal output in a separate ` ``` ``` ` block, and a one-sentence explanation. Do **not** use screenshots. Keep the whole report under ~7000 characters.

---

## Required sections in your report

### 1. Setup and initial state
- Show `kubectl apply -f scheduling-lab.yaml` and its output
- Run `kubectl get pods -n k8s-lab-3 -o wide` — include output showing all pods `Pending`
- Run `kubectl get pvc -n k8s-lab-3` — include output showing `data-pvc` `Pending`

### 2. Diagnosis (all three issues)
For each, include the command, output, and root cause in one sentence:
- **heavy-app:** `kubectl describe pod heavy-app -n k8s-lab-3` — quote the event about insufficient resources and compare requested CPU/memory to the node's allocatable capacity (`kubectl describe node <node> | grep -A5 Allocatable`)
- **pinned-app:** `kubectl describe pod pinned-app -n k8s-lab-3` — quote the event about node affinity/selector mismatch; run `kubectl get nodes --show-labels` to show no node has `disktype=ssd`
- **storage-app / data-pvc:** `kubectl describe pvc data-pvc -n k8s-lab-3` and `kubectl describe pod storage-app -n k8s-lab-3` — quote the event about no matching PersistentVolume / unbound PVC

### 3. Fixes
- **heavy-app:** show the updated `resources.requests` values and how you applied them (recreate the pod after deleting it)
- **pinned-app:** show the command you used (e.g. `kubectl label node <node> disktype=ssd` or the updated manifest without `nodeSelector`) and apply/recreate
- **data-pvc:** show the `data-pv` PersistentVolume manifest you created and `kubectl apply -f data-pv.yaml`
- Run `kubectl get pvc -n k8s-lab-3` — show `data-pvc` is `Bound`

### 4. Verification
- `kubectl get pods -n k8s-lab-3 -o wide` — all three pods `Running`
- One sentence for each pod confirming it is scheduled and running

---

## Formatting rules
- Commands in ` ```bash ``` ` blocks, outputs in separate ` ``` ``` ` blocks immediately after
- Use `##` and `###` headings matching the structure above
- One-sentence explanation for every finding
- No screenshots, no extra files
