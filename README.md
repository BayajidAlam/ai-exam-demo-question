# ai-exam-demo-question

Sample AI Exam questions. Each question has 3 markdown docs: `question.md` (shown to student), `instructions.md` (student instructions/deliverable), `evaluation.md` (hidden grading rubric / answer key).

## Kubernetes Troubleshooting — Scheduling & Storage Troubleshooting

| File | What is in it (short) |
|---|---|
| `question.md` | Setup manifest for `k8s-lab-3`: `data-pvc`, pods `heavy-app`, `pinned-app`, `storage-app`; tasks to apply, capture Pending pods, diagnose each, fix all three, verify Running/Bound, and write `scheduling-report.md`. |
| `instructions.md` | Deliverable: `scheduling-report.md`. Required report sections (setup, diagnosis of each pod/PVC, fixes, verification), commands + outputs in fenced code blocks with one-sentence explanations, under ~7000 chars, no screenshots. |
| `evaluation.md` | Answer key + rubric: `heavy-app` requests 64 CPU/256Gi are too high; `pinned-app` nodeSelector `disktype=ssd` matches no node; `data-pvc` unbound (no PV for storage class `manual`). Fixes: lower requests to 100m/128Mi, label node `disktype=ssd`, create `data-pv` 1Gi RWO `manual` hostPath `/tmp/k8s-lab-3-data`. 10 pass/fail criteria × 10 = 100 points. |

## Linux Navigation & User Management

| File | What is in it (short) |
|---|---|
| `question.md` | Linux filesystem navigation (`pwd`, `cd`, `ls`, `find`, `grep -r`) and user/group management (`useradd`, `groupadd`, `usermod`, lock/unlock); submit `linux-admin-report.md`. |
| `instructions.md` | Required report sections and formatting: every command + full output in fenced code blocks, one-sentence explanation for each result. |
| `evaluation.md` | Answer key/rubric across setup, navigation, user/group tasks and formatting (110 points, normalized to 100), plus grading deductions. |

## Data Cleaning & Log Analysis

| File | What is in it (short) |
|---|---|
| `question.md` | Use `grep`, `sed`, and `awk` to clean `employees.csv` (case-normalize departments, filter active employees, count per department) and analyze `access.log` (count 500 errors, find failed logins); submit `analysis-report.md`. |
| `instructions.md` | Required report sections mirroring the task steps, explain `-w` and `sed` `I` flag, commands/outputs in fenced blocks. |
| `evaluation.md` | Answer key/rubric (85 points, normalized to 100) with grading notes/deductions. |
