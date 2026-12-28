# Project 4 – Linux Filesystem Navigation & User Management

**Goal:** Practice essential Linux commands for navigating the filesystem and managing users and groups

**Task**

1. Set up the practice environment:

    ```bash
    # go to root@e5ee6a7a6d6c439f directory. Then, run: 
    mkdir -p code/lab/projects
    mkdir -p code/lab/documents/notes

    echo "Hello World"   > code/lab/projects/index.html
    echo "Meeting Notes" > code/lab/documents/notes/meeting.txt
    echo "Todo List"     > code/lab/documents/notes/todo.txt
    ```

2. **Part A – Filesystem Navigation:**
    - Show your current directory with `pwd`
    - Navigate to `code/lab` then into `projects` using a relative path — run `pwd` after each move
    - Go back one level with `cd ..` — show `pwd`
    - Navigate to `code/lab/documents/notes` using an absolute path — show `pwd`
    - Run `ls` and `ls -la` from that location
    - From `code/lab`, find all `.txt` files using `find`
    - Use `grep -r` to search for the word `"Meeting"` under `code/lab/documents`

3. **Part B – User & Group Management** (requires `sudo`):
    - Create three users: `alice`, `bob`, `carol`
    - Verify `alice` was created with `id alice`
    - Create a group named `dev-team` and verify it with `getent group dev-team`
    - Set `dev-team` as the **primary group** for `alice` — verify with `id alice`
    - Add `bob` and `carol` to `dev-team` as a **supplementary group** — verify with `getent group dev-team`
    - Lock `bob`'s account and verify with `passwd -S bob`
    - Set a password for `bob`, then unlock the account — verify with `passwd -S bob`

**Submit only:** `linux-admin-report.md` — a single markdown file with every command, its full output, and a one-sentence explanation for each result.
