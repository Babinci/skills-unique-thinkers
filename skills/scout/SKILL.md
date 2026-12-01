---
name: scout
description: >
  Run or dispatch a bounded READ-ONLY investigation with a fixed evidence
  contract: file:line citations, a word cap, no mutations. Use when the user asks
  for a "read-only investigation", "scout", "look but don't change anything",
  "verify these claims", "try to refute this", "is this doc stale", or wants an
  investigator subagent or another model to probe a question.
---

# Scout

A scoped, read-only probe that returns cited evidence. Three modes, one contract.
It replaces the constraint block people retype into every investigation prompt.

## The contract

- **Read-only.** Read, search, and read-only shell (`git log`, `ls`, `wc`). No
  edits, test runs, deploys, migrations, service restarts, or writes anywhere.
- **No secrets.** Never print keys, tokens, or `.env` contents.
- **No nested subagents** unless the dispatch grants them.
- **Bounded scope.** Name the files and directories in scope up front. If the
  question needs repo-wide discovery, split it into bounded slices.
- **≤500 words** unless the request sets another cap. Cite every claim
  `file:line`, commit SHA, or command output. Label verified facts separately
  from inference.

## Modes

1. **investigate** (default) — answer one focused question. Several questions
   means several scouts.
2. **verify** — adversarial. Take a list of claims and try to **refute** each.
   Verdict per claim: CONFIRMED / REFUTED / UNVERIFIABLE-BY-SCOPE, with the
   strongest counter-evidence tried. Default to skepticism. Never mutate what you
   verify.
3. **staleness** — given docs, prompts, or configs, find claims the current code
   or state contradicts (dates, paths, names, counts), citing both sides.

## How to run it

- **Inline** for small scope: apply the contract yourself.
- **Subagent**: spawn a read-only agent whose prompt is the brief below.
- **Another model**: use the brief as its prompt and keep the reading slice small
  enough for its time limit: a handful of files, not "scan these directories".

## Brief (fill the brackets, send verbatim)

```
Read-only investigation in [PATH_OR_REPO].
Do not edit files, run tests, deploy, restart services, or print secrets.
Read, search, and read-only git only. No nested subagents.
Scope: [FILES_OR_DIRS].
Mode: [investigate | verify | staleness].
Question / claims: [ONE_QUESTION_OR_CLAIM_LIST].
Return ≤[500] words. Cite every claim file:line (or SHA). Separate VERIFIED
(you read or ran it here) from INFERENCE. If the scope cannot answer something,
say UNVERIFIABLE-BY-SCOPE instead of guessing.
```

## Report

`ANSWER (or verdict table)` → `EVIDENCE (cited)` → `INFERENCE / unknowns` →
`next probe (one line, optional)`.
