# Tests

Each case in `cases/` has a prompt and a checklist. To run a case, start a fresh agent session with the skill installed, paste the prompt, and tick the checklist against the answer.

The cases came from baseline runs without the skill. Unguided, Claude catches most surzhyk but:

- changes verb aspect or meaning while "fixing" («приймала участь» → «взяла участь»);
- presents disputed norms as hard errors and backs them with folk etymology («вибачаюсь» = "excuse myself");
- mixes required fixes and style preferences without labels.

When you change the skill, re-run every case.
