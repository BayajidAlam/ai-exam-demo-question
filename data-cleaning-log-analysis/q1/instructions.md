## Project 3 – Data Cleaning & Log Analysis with grep, sed, and awk

Use grep to filter and count, sed to standardize text, and awk to extract and summarize structured data.

## Deliverable

One file: `analysis-report.md`

Every command must appear in a fenced code block, immediately followed by its full terminal output in a separate code block, and a one-sentence explanation of what the result tells you.

---

## Required Sections in your report

### 1. Environment Setup
- Show the commands to create both data files
- Run `cat textlab/data/employees.csv` and `wc -l loglab/access.log` — include outputs

---

### 2. Part A – Employee Data Cleaning

**2.1 grep**
- Case-insensitive search for all Engineering employees → command + output
- Count of active employees with `grep -cw` → command + output
- Count of inactive employees with `grep -cw` → command + output
- Explain in one sentence why `-w` matters here

**2.2 sed**
- Single `sed` command normalizing all three departments to Title Case → command
- Save result to `employees_clean.csv`
- Run `cat textlab/data/employees_clean.csv` → include full output
- Explain in one sentence what the `I` flag does

**2.3 awk** (run on `employees_clean.csv`)
- Print name and department of active employees → command + output
- Count employees per department → command + output

---

### 3. Part B – Log Analysis

**3.1 grep**
- Count total 500 errors with `grep -c` → command + output
- Find all failed login attempts (pipe two greps) → command + output

---

## Formatting Rules
- All commands in ` ```bash ``` ` blocks
- All output in separate ` ``` ``` ` blocks immediately after
- Use `##` and `###` headings matching the structure above

Good luck!
