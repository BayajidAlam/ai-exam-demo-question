# Q3 – Fix Pending Pods: Resource Requests, Node Selector, and Unbound PVC

**Goal:** Diagnose why three pods in namespace `k8s-lab-3` stay in `Pending`, fix each scheduling/storage issue, and verify all three run successfully.

## Setup

Save the following as `scheduling-lab.yaml` and apply it:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: k8s-lab-3
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc
  namespace: k8s-lab-3
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: heavy-app
  namespace: k8s-lab-3
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: "64"
        memory: "256Gi"
---
apiVersion: v1
kind: Pod
metadata:
  name: pinned-app
  namespace: k8s-lab-3
spec:
  nodeSelector:
    disktype: ssd
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "sleep 3600"]
---
apiVersion: v1
kind: Pod
metadata:
  name: storage-app
  namespace: k8s-lab-3
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "sleep 3600"]
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: data-pvc
```

```bash
kubectl apply -f scheduling-lab.yaml
```

## Tasks

1. Capture the pod and PVC statuses after applying (all three pods should be `Pending`, PVC `Pending`).
2. For each pod, capture the scheduling event that explains why it is `Pending` and identify the root cause.
3. Fix all three:
   - Make `heavy-app` schedulable by lowering its resource requests to values a local cluster can satisfy.
   - Make `pinned-app` schedulable either by labeling a node with `disktype=ssd` or by removing the nodeSelector.
   - Create a matching static PersistentVolume `data-pv` so `data-pvc` can bind: capacity `1Gi`, access mode `ReadWriteOnce`, `storageClassName: manual`, `hostPath: /tmp/k8s-lab-3-data` (`type: DirectoryOrCreate`).
4. Verify all three pods are `Running` and `data-pvc` is `Bound`.
5. Write a short report with commands, outputs, root causes, fixes, and verification.

**Submit only:** `scheduling-report.md` — a single markdown file describing your diagnosis and fixes.
