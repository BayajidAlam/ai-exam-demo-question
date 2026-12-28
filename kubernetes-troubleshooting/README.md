# Kubernetes Troubleshooting — Live Problemset

This folder matches the **live** AI Exam exam. The live exam currently has **1 question**: Scheduling & Storage Troubleshooting (original Q3; shown as question 1 in the student UI).

## Exam metadata (live)

| Field | Value |
|---|---|
| slug | `kubernetes-troubleshooting` |
| title | Kubernetes Troubleshooting |
| description | Diagnose and fix Pending Kubernetes pods caused by resource requests, node selector, and unbound PVC |
| difficulty | medium |
| time_limit_minutes | 90 |
| max_attempts | 5 (default) |
| plan | Paid |
| publication | false (not published yet) |
| exam_configuration_id | `0a12175f-6fb8-4977-ae1e-d40d0d813354` (`Exam-VM-2C-4R-20D`) |

## Questions (1)

| # | Folder | Task | Difficulty | Points | Deliverable |
|---|---|---|---|---|---|
| 1 | `q3/` | Scheduling & Storage Troubleshooting — fix Pending pods caused by resource requests, nodeSelector, and unbound PVC | medium | 100 | `scheduling-report.md` |

Each question folder has:

- `question.md` → `question_url`
- `instructions.md` → `instructions_url`
- `evaluation.md` → `evaluation_url` (hidden from students; answer key + pass/fail checklist)

### Live document URLs

| Doc | URL |
|---|---|
| question_url | `https://s3.brilliant.com.bd/readme-bucket/readme/14da8f5a-9d23-44b5-a222-3382622ea919.md` |
| instructions_url | `https://s3.brilliant.com.bd/readme-bucket/readme/4697e40c-d3a6-4cd9-b0c9-cdf54e88ed06.md` |
| evaluation_url | `https://s3.brilliant.com.bd/readme-bucket/readme/373e4562-77d6-4ff0-94a9-a79ac20e5d14.md` |

## Verified result

Tested end-to-end on production and submitted `scheduling-report.md`:
- **100% / 10/10 passed**, all rubric items passed.

## Run offline (team review)

Prerequisites: `kubectl` and a local single-node cluster (kind, minikube, or k3s) able to pull `busybox:1.36`.

1. Read `q3/question.md` and apply the setup manifest in namespace `k8s-lab-3`.
2. Follow the tasks (break → diagnose → fix → verify).
3. Write `scheduling-report.md`, then grade it against `q3/evaluation.md` (answer key + 10-row checklist).
4. Reset between runs:

```bash
kubectl delete namespace k8s-lab-3 --ignore-not-found
```

## Put on the platform / update

1. In `admin-frontend-v4` → AI Exams → Edit `kubernetes-troubleshooting`.
2. Live exam has only the Scheduling & Storage question; upload `q3/question.md`, `q3/instructions.md`, `q3/evaluation.md` if docs change.
3. Test one full session before setting `publication: true`.
