# Evaluation Rubric – Project 3: Data Cleaning & Log Analysis with grep, sed, and awk

| Criterion | Points |
|-----------|--------|
| **Setup** – Both files created; `cat` and `wc -l` outputs included | 5 |
| **grep** – Case-insensitive Engineering search with correct output | 8 |
| **grep** – Active and inactive counts correct; `-w` flag explained | 8 |
| **sed** – Single command normalizes all three departments to Title Case using `I` flag; `I` flag explained | 12 |
| **sed** – Cleaned file saved as `employees_clean.csv`; `cat` output correct | 5 |
| **awk** – Active employees (name + department) listed correctly from cleaned file | 10 |
| **awk** – Employee count per department is accurate | 10 |
| **grep** – 500 error count correct | 10 |
| **grep** – Failed login attempts found by piping two greps | 10 |
| **Formatting** – Consistent headings, fenced code blocks for all commands and outputs | 7 |
| **Total** | **85** |

> Final score is normalized to 100: `(raw score / 85) × 100`

---

## Grading Notes

- **Deduct 5 points** if any command is shown without its actual output.
- **Deduct 5 points** if `sed` uses separate commands instead of a single chained rule for all three departments.
- **Deduct 3 points** if `awk` commands run on the original uncleaned file instead of `employees_clean.csv`.
