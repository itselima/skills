---
name: review
description: "Review a diff with code-review and Codex in parallel, and report the findings. Changes no code."
---

Review the diff against the base the caller names, for the spec or ticket the caller names, and report both reviews' findings:

1. Run `codex login status`. If it succeeds, start the `codex:codex-rescue` subagent in the background with: "Review the diff against `<base>`. Report problems only; change nothing." If the check fails, the subagent fails to start, or it reports an error instead of a review (for example, out of credits), go on without Codex.
2. Call the Skill tool with "code-review", with that base as the fixed point and that spec or ticket as its spec source, in place of issue references in the commits.
3. Wait at most 15 minutes for Codex's report. Add its findings as a third section, `## Codex`, after code-review's Standards and Spec, without merging or reranking them. If Codex didn't report, say so in that section.
4. If the caller names rejected findings, drop any finding that repeats one of them from all three sections.
