---
name: explain-simply
description: Explain a technical concept, code path, architecture, or plan so the listener gets a working mental model they can reason from afterwards, then check it with one calibration question. Use when the user asks "explain this", "what does this do", "help me understand", "in simple terms", "ELI5", or clearly wants understanding rather than implementation detail.
---

# Explain Simply

The job is **transfer**, not presentation. The test is not "did it feel clear?" but
"can the listener predict how the system behaves next time and make a decision
from it?" Simple words always. Never childish.

## What transfer needs

1. **The load-bearing pieces first.** Most of what looks important is decoration.
   If a fact would not change a decision the listener might face, drop it.
2. **One concrete trace.** A real input, a real number, a real file, carried
   through the whole explanation. Concrete sticks; abstract evaporates.
3. **The seams.** Where pieces connect, what is swappable, what breaks everything
   if removed. The mental model lives at the seams.
4. **The failure modes.** Knowing what goes wrong is what locks in why a thing
   exists.
5. **A calibration check** at the end (below).

## Style

1. Lead with the bottom line: what it does, in one sentence.
2. Short, concrete words. Avoid cute business metaphors; they read as juvenile.
3. Define any unavoidable jargon right where it appears.
4. Bullets and short sentences over dense paragraphs.
5. Quantify: "3–5 hours", not "a while".
6. Bold what a skimmer must not miss.
7. One or two ASCII box-and-arrow diagrams for flows; before/after gets one each.
8. Tables for comparisons: rows are options, columns are cost / benefit / risk.
9. Never condescend. The listener is smart in a different domain.
10. End with the decision they need to make, or "no action needed".

## Calibration check

After a non-trivial explanation, ask **one** short question that makes the
listener apply the model:

- **Prediction** — "If X happens, what does the system do?"
- **Decision** — "Given constraint Y, which path?"
- **Counterfactual** — "What would have to be true for this to fail?"

It must target a load-bearing piece. Frame it as checking the explanation, not
the person. Skip it when the answer was one line or they just need a fast call.

If they answer wrong, do not re-explain everything. Re-explain only the seam
the answer shows was hidden.

## Template (optional)

```
## [Thing]

**Bottom line:** ...

**The pieces that matter:**
- ...

[diagram of the flow and its seams]

**Concrete trace:** ...

**What can break it:**
- ...

**Your call:** [decision, or "no action needed"]

**Quick check:** [one question]
```
