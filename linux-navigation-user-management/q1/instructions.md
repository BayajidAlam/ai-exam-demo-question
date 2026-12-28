## Project 4 – Linux Filesystem Navigation & User Management

Practice core Linux navigation commands and user/group administration in a single report.

## Deliverable

One file: `linux-admin-report.md`

Every command must appear in a fenced code block, immediately followed by its full terminal output in a separate code block, and a one-sentence explanation of what the output tells you.

---

## Required Sections in your report

### 1. Environment Setup
- Show the `mkdir` and `echo` commands used to create the directory structure
- Run `find code/lab -type f` to confirm all files exist — include output

---

### 2. Part A – Filesystem Navigation

**2.1 Current location**
- Run `pwd` — show output

**2.2 Directory navigation**
- `cd code/lab` → `pwd`
- `cd projects` (relative path) → `pwd`
- `cd ..` → `pwd`
- `cd code/lab/documents/notes` (absolute path) → `pwd`
- In one sentence: explain the difference between relative and absolute paths

**2.3 Listing contents**
- `ls` from `code/lab/documents/notes` → output
- `ls -la` from the same location → output
- In one sentence: explain what `-la` adds over plain `ls`

**2.4 Finding files**
- From `code/lab`: find all `.txt` files → command + output

**2.5 Searching with grep**
- Recursive search for `"Meeting"` under `code/lab/documents` → command + output
- In one sentence: explain why `-r` is needed

---

### 3. Part B – User & Group Management

**3.1 Creating users**
- `sudo useradd` for `alice`, `bob`, `carol`
- `id alice` → output
- In one sentence: explain what UID and GID mean

**3.2 Creating a group**
- `sudo groupadd dev-team`
- `getent group dev-team` → output
- In one sentence: explain what GID is

**3.3 Setting a primary group**
- `sudo usermod -g dev-team alice`
- `id alice` → output
- In one sentence: explain the difference between `-g` and `-aG`

**3.4 Adding supplementary group members**
- `sudo usermod -aG dev-team bob` and `carol`
- `getent group dev-team` → output
- In one sentence: explain why `alice` does not appear in this output

**3.5 Locking an account**
- `sudo usermod -L bob`
- `passwd -S bob` → output
- In one sentence: explain what the `L` field means

**3.6 Unlocking an account**
- `sudo passwd bob` (set password first)
- `sudo usermod -U bob`
- `passwd -S bob` → output
- In one sentence: explain why the password must be set before unlocking

---

## Formatting Rules
- All commands in ` ```bash ``` ` blocks
- All output in separate ` ``` ``` ` blocks immediately after
- Use `##` and `###` headings matching the structure above
- Do not skip outputs — every command must show its result

Good luck!
