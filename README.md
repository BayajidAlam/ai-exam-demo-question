# ai-exam-demo-question

Standard AI Exam question format. Each question uses 3 markdown docs (one folder per question):

| File | Purpose | What to put in it |
|---|---|---|
| `question.md` | Task shown to the student (`question_url`) | Goal/scenario, setup steps or manifest, numbered tasks, and the deliverable line: `Submit only: \`file.md\``. |
| `instructions.md` | Detailed student instructions (`instructions_url`) | Deliverable filename (`One file: \`file.md\``), required report sections, and formatting rules: commands + outputs in fenced code blocks, one-sentence explanations, length limit (~7000 chars), no screenshots. |
| `evaluation.md` | Hidden grader rubric / answer key (`evaluation_url`) | Expected root causes/answers, required fixes and verification evidence, a pass/fail checklist/rubric (one row per criterion, equal weight, total 100), and grading notes/deductions. |
