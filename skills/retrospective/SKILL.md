---
name: retrospective
description: Reconstruct finished or ongoing work from observable evidence, find the first decision where things went wrong, keep what worked, and propose the smallest verified improvement. Use for finished sessions, incidents, blunders, documentation drift, reviews of how a skill or workflow was used, or recurring repository reviews.
---

# Retrospective

Do not stop at the final symptom. Find the first point where the failure became likely.

1. **Expectation.** State the intended outcome and the evidence window (dates, commits, sessions).
2. **Timeline.** Rebuild it from commits, tests, logs, artifacts, and transcripts. Separate what was observed from what you infer.
3. **First divergence.** Find the earliest decision after which the later failure became likely. That is the finding; later symptoms are consequences.
4. **Keep.** Record what worked and must be preserved, so the fix does not break it.
5. **Smallest fix.** Propose the smallest change to a workflow, skill, test, or doc that would have caught the divergence at that point.
6. **Verify.** Check the proposal against at least one real past case: would it actually have fired?
7. **Recurring review.** Propose automation if it is warranted, but do not create it without the user's go-ahead.

## Output

- **Expected vs. happened** — one line each.
- **Timeline** — short, cited, observation and inference labeled.
- **First divergence** — the decision, its evidence, and why it was the turning point.
- **Keep** — what worked.
- **Fix** — the one smallest change, and the past case it was checked against.

Never expose secrets, and never copy private transcript content into public or durable docs.
