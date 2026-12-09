---
name: build
description: "Run the Build phase: implements the tickets of the spec the user names in code, through implement-spec, with proof and review on every ticket, a proof of the whole spec, and PR flags."
disable-model-invocation: true
---

Call the Skill tool with "implement-spec" on the spec the user names, with the rules below. If the call is refused because `.claude/skills/implement-spec/SKILL.md` has `disable-model-invocation: true`, offer to delete that line; if it still fails, ask the user to start a new session. If a skill is missing, give the user `npx skills add mattpocock/skills --skill implement-spec tdd code-review codebase-design`, or for `prove`, `review` and `pr`, `npx skills add itselima/skills --skill prove review pr`.

The repo's `CLAUDE.md` says which branch the spec targets, how branches are named, and how PRs complete. If it leaves out something you need before you start, ask the user then, not later in the run.

## Rules

1. **At the start**, create the PR flags file `$TMPDIR/<spec key>/pr-flags.md`, or empty it if a past run left one; keep exploration notes in the same folder. Every subagent you start gets a pointer to the file and to the PR flags section below, and only appends to it. If a past run of this spec crashed, first remove what it left running.
2. **Each ticket:** the implementer runs this loop, at most 5 rounds:
   1. `tdd`, with the seams the spec gives; never ask the user. If the spec gives no seam, choose one and record a PR flag.
   2. Call the Skill tool with "prove" on the ticket.
   3. Call the Skill tool with "review" on the ticket's diff against the integration branch, with the findings rejected in earlier rounds.
   4. If the proof fails or the review has findings you accept, go back to 1 for them. After 5 rounds, record a PR flag for each problem left.

   If a proof line is blocked, a code fix can't help: record a PR flag for it and go on. If the block is a missing recipe, write the recipe as the prove skill says, record a PR flag, and prove again.
3. **The whole spec**, in place of the final code review: merge the target branch's tip into the integration branch, then run rule 2's loop on the whole spec: a fresh agent proves the spec, "review" checks the integration branch against the target branch, and a new implementer fixes what they find with `tdd` only.
4. **The PR:** open it as a draft as soon as the integration branch has a commit. When every ticket is merged and rule 3 is done, call the Skill tool with "pr" on the PR, with the PR flags file. When the PR completes, close the spec and its tickets as the tracker doc says; until then, a ticket counts as done once it merges into the integration branch. If the PR hits a merge conflict later, merge the target branch, resolve it, and run rule 3 again; record a PR flag only if the resolution changed what the spec does.

## PR flags

Record a PR flag for each decision you would normally ask the user about, where you took the recommended option instead: a gap in the spec, a change to what the spec agreed, a one-way door, or something you couldn't do. A problem you fixed, proved and reviewed is not a flag. A departure from an ADR, the scope or a best-practice page is a flag only if you can't bring the code back in line with the rule; if you can, fix it. An optional tool that isn't running is not a flag.

Before you append, read the PR flags file; if an entry already covers the same thing, skip yours. Append one entry per PR flag with a shell `>>`; never rewrite the file, because other subagents write to it at the same time:

```markdown
### <one-line title>
- Where: `<file path>:<line>` and a one-line quote of that code, or `general` when no code location fits
- Context: <the question, gap or finding that triggered it>
- Chosen: <what you did>
- Other options: <what else you could have done>
- Why: <reason>
- Cost if wrong: <what breaks, and how hard it is to undo>
```

A small call gets short lines; a big gap spells out the options and the risk.
