# skills

Adapter skills for my delivery workflow. Each adapter adds my rules and calls an original skill, which stays untouched.

## Install

```bash
npx skills add itselima/skills --skill to-tkts review build -a claude-code
```

## Skills

- **to-tkts**: cuts a spec into tickets with `to-tickets` (from `mattpocock/skills`), and puts a contract ticket first when the spec shares an operation with a module that another spec builds.
- **review**: reviews a diff with `code-review` (from `mattpocock/skills`) and Codex in parallel, and reports the findings. It changes no code.
- **build**: runs the Build phase on a spec with `implement-spec` (from `mattpocock/skills`), with proof and review on every ticket, a proof of the whole spec, and PR flags.
