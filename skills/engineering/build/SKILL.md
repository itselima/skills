---
name: build
description: "Run the Build phase: implements the tickets of the spec the user names in code, through implement-spec, with proof and review on every ticket, a proof of the whole spec, and PR flags."
disable-model-invocation: true
---

Call the Skill tool with "implement-spec" on the spec the user names, with the rules below. If the call is refused because `.claude/skills/implement-spec/SKILL.md` has `disable-model-invocation: true`, offer to delete that line; if it still fails, ask the user to start a new session. If a skill is missing, give the user `npx skills add mattpocock/skills --skill implement-spec tdd code-review codebase-design`, or for `prove`, `review` and `pr`, `npx skills add itselima/skills --skill prove review pr`.

## Rules

1. **Find the target branch** before step 1, from the spec's fix version as `CLAUDE.md` says. If the spec has none, ask the user now, not later in the run. At step 3, create the integration branch `<user>/<spec key>` from the target branch, with `<user>` as `CLAUDE.md` defines it.
2. **Create the PR flags file** `$TMPDIR/<spec key>/pr-flags.md` before step 1, or empty it if a past run left one. Do this only once, here; subagents only append to it. Step 2 saves its notes in the same folder. Every subagent you start gets a pointer to this file and to the PR flags section below. If a past run of this spec crashed, first remove what it left: its browser tabs, app instances and worktrees.
3. **Implementers** (step 4) run this loop, at most 5 rounds:
   1. `tdd`. In its Seams section, take the seams from the spec; never ask the user. If the spec gives no seam, choose one and record a PR flag. A fix's red test is the check that fails on the problem, or a lint, type or script check when a test can't catch it.
   2. Call the Skill tool with "prove" on the ticket.
   3. Call the Skill tool with "review" on the ticket's diff against the integration branch, for the ticket, with the findings rejected in earlier rounds so it doesn't report them again.
   4. If the proof fails or the review has findings you accept, go back to 1 for them. After 5 rounds, record a PR flag for each problem left.

   If the proof is blocked, a code fix can't help: record a PR flag for each blocked line and go on without a new round for it. If it's blocked because a surface has no recipe, write the recipe in the `## Proof` section of the surface's `CLAUDE.md`, in the shape the prove skill gives, record a PR flag for it, and prove again.

   Also record a PR flag for a decision you would normally ask the user about, where you took the recommended option instead: a gap in the spec, a change to what the spec agreed, a one-way door, or something you couldn't do. A problem you fixed, proved and reviewed is not a flag. A departure from an ADR, the scope or a best-practice page is a flag only if you can't bring the code back in line with the rule; if you can, fix it. Codex not running doesn't count, because it's optional.
4. **Review the whole spec** (step 7, in place of code-review). First merge the target branch's tip into the integration branch, so the proof sees the other specs merged so far. Then run at most 5 rounds:
   1. A fresh agent calls the Skill tool with "prove" on the whole spec.
   2. Call the Skill tool with "review" on the integration branch against the target branch, for the spec, with the findings rejected in earlier rounds so it doesn't report them again.
   3. If the proof fails or the review has findings you accept, a new implementer fixes them with rule 3's `tdd` step only; the next round proves and reviews its work. Once its work merges, go back to 1. After 5 rounds, record a PR flag for each problem left. If the proof is blocked, record a PR flag for each blocked line and go on.
5. **Open and finish the PR.** Open the PR as a draft after the first merge (step 3), even though the tracker closes work by transition. At step 8, call the Skill tool with "pr" on the PR, with the PR flags file. When the PR completes, close the spec and each of its tickets, as the tracker doc's Close says. Until then, for the frontier, a ticket counts as done once it merges into the integration branch. If the PR hits a merge conflict later, merge the target branch again, resolve the conflict, and run rule 4 again. Record a PR flag only if the resolution changed what the spec does.

## PR flags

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
