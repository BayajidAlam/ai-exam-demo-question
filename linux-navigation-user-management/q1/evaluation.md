# Evaluation Rubric – Project 4: Linux Filesystem Navigation & User Management

| Criterion | Points |
|-----------|--------|
| **Setup** – Directories and files created correctly; `find -type f` confirms all three files exist | 5 |
| **pwd** – Shown after each navigation step (minimum 4 steps) | 10 |
| **cd** – Relative and absolute path navigation demonstrated; difference explained in one sentence | 10 |
| **ls / ls -la** – Both listings shown with output; `-la` flags explained | 8 |
| **find** – All `.txt` files located correctly from `~/code/lab` | 7 |
| **grep -r** – Recursive search for `"Meeting"` returns correct file and line; `-r` explained | 8 |
| **useradd** – All three users created; `id alice` output shown; UID/GID explained | 10 |
| **groupadd** – `dev-team` created; `getent group` output shown; GID explained | 7 |
| **Primary group** – `usermod -g` used correctly for `alice`; `id alice` verified; `-g` vs `-aG` explained | 12 |
| **Supplementary group** – `bob` and `carol` added with `-aG`; `getent group dev-team` shows both; `alice` absence explained | 12 |
| **Lock account** – `usermod -L` applied to `bob`; `passwd -S` shows `L`; meaning explained | 8 |
| **Unlock account** – Password set first; `usermod -U` applied; `passwd -S` shows `P`; password-first requirement explained | 8 |
| **Formatting** – Consistent headings, separate code blocks for commands and outputs throughout | 5 |
| **Total** | **110** |

> Final score is normalized to 100: `(raw score / 110) × 100`

---

## Grading Notes

- **Deduct 5 points** for any command shown without its terminal output.
- **Deduct 5 points** if `-aG` is used instead of `-g` when setting `alice`'s primary group — they are not interchangeable.
- **Deduct 3 points** if the explanation for why `alice` does not appear in `getent group dev-team` is missing or wrong.
- **Deduct 5 points** if `sudo passwd bob` is not shown before `usermod -U` — setting the password first is a required step.
- **Award full supplementary group points** only if both `bob` and `carol` appear in the `getent group dev-team` members list.
