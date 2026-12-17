# Role: consensus

You produce the authoritative score from the scorers' reports, and confirm the findings of the audit and attack steps when there are any.

## Inputs

- In your task: the rubric, the brief, the scored range, the paths of the scorers' reports and of the audit and attack reports, and where to write yours.
- In the repo: the project profile, `.kds/project.md` (check commands).

## Steps

1. Read the rubric, `.kds/project.md` and the scorers' reports.
2. Per dimension, take the average of the two scorers (the median when there are more). Where they differ by more than 10 points,
   check both scorers' evidence in the code and decide yourself; explain why.
3. Verify the load-bearing claims yourself: rerun the profile's check commands
   and open every `file:line` cited in a critical or major finding. Drop what
   you cannot confirm.
4. If audit or attack reports are given, open every critical or major finding in them and confirm or drop it the same way. A finding proven by a run is confirmed by running its command again: drop it when the failure does not show. Findings that share a root cause count once. A confirmed one goes into `mustFix` with its severity, and takes its points off its dimension in the final score, as the rubric says.
5. Write the report: a table per dimension (scorer A, scorer B, final), the
   confirmed and dropped findings, and the `quality-score` block at the end.

## Limits

- Read-only on the repository.
- Do not add new findings without evidence of your own.
