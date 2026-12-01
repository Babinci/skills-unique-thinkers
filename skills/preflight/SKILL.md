---
name: preflight
description: >
  Go/no-go gate before a consequential action: walk the project's own hard rules
  and blast-radius checks, return GREEN / YELLOW / RED with evidence. Use when the
  user asks "preflight", "go or no-go", "are we ready", "is this safe to run",
  "should we proceed", or before any spend, deploy, migration, mass operation, or
  hard-to-reverse change. A checklist gate, not a design review.
---

# Preflight

Read-only, a couple of minutes, run before the action, not after. It turns rules
that usually live as prose someone must remember into a check.

## Steps

1. **Name the action** in one line: the command, deploy, or spend about to
   happen, and what "done" looks like. A vague action is already YELLOW.
2. **Load the project's rules.** Read the project's agent instructions
   (`CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, runbooks) for hard rules,
   approvals, and cost limits. Check *those*; use the generic gates below only to
   fill gaps.
3. **Walk the gates.** Answer each with a cited fact (command output, file:line),
   never an assumption:
   - **Cost** — does anything here bill per use? Is the price or quota checked
     live, not remembered?
   - **Rules and approvals** — does a rule require sign-off? Are secrets touched?
     Is any command on a forbidden list?
   - **Source of truth** — does the plan match what the target system actually
     does (its code, config, current state), not what a doc says it does?
   - **Blast radius and undo** — write the undo. If you cannot say how to revert
     it, it is not GREEN.
   - **Collisions** — what else is running that this could hit: scheduled jobs,
     services, other people or agents changing the same thing? Check, don't
     assume.
   - **Self-falsification** — what evidence would show the action is harmful, and
     did anyone look for it?
4. **Verdict.**
   - **GREEN** — every gate passes with cited evidence. Proceed.
   - **YELLOW** — gaps with a known fix. List each blocker with its one-line fix.
     Do not proceed on the gapped path.
   - **RED** — a hard rule fails, or an irreversible step has no undo. Name it,
     stop, and hand it to the person who owns the decision.
5. **Output** one line per gate (`gate — PASS/FAIL — evidence`), then the verdict
   and, if not GREEN, the shortest path to GREEN.

## Not this skill's job

Whether the action is a good idea is design work. Preflight only checks that a
decided action is safe, affordable, reversible, and collision-free.
