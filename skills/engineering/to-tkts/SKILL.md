---
name: to-tkts
description: "Cut a spec into tickets: runs to-tickets, with a contract ticket first for each operation between a module this spec builds and one it does not, when the code does not have it yet."
disable-model-invocation: true
---

Call the Skill tool with "to-tickets" on the spec the user names, with the rules below. If the call is refused because `.claude/skills/to-tickets/SKILL.md` has `disable-model-invocation: true`, offer to delete that line; if it still fails, ask the user to start a new session. If the skill is missing, give the user `npx skills add mattpocock/skills --skill to-tickets`.

Specs for different modules are built in parallel by agents that never talk. A contract ticket gives them one shared definition of each operation until the code exists; after that, the code is the source of truth.

## Rules

1. **List the cross-spec operations** (step 2). From the spec's API contracts section, list each HTTP call or queue message between a module this spec builds and one it does not. Use the module names from the project's tracker doc.
2. **Check the code.** In the code and unchanged: skip it. Changed by this spec: it needs an entry, and a rename or removal uses to-tickets' expand–contract steps. Missing: it needs an entry. If nothing needs one, run to-tickets unchanged.
3. **Name each operation** `<term>: <verb>` (`Run: start`), with the term a single noun spelled as in `GLOSSARY.md`.
4. **Find the open contract and cleanup tickets** for each module pair: label `contract`, title naming both modules. Before adding an entry, read every entry with the same term; if one serves the same use case, reuse it, even under another verb.
5. **Put the contract ticket first** (step 3). Title `Contract: <A> and <B>`, alphabetical; label `contract`. Its description holds the contract; building it commits that as `contracts/<a>-<b>.yaml`, with module names in lowercase and spaces as hyphens (`api-web-app.yaml`). It blocks every ticket that uses or provides its operations. With it comes `Contract cleanup: <A> and <B>`, label `contract`, blocked by those same tickets: it checks that both sides of each entry are in the code, then deletes the file. Every later ticket that uses or provides an entry also blocks the cleanup ticket.
6. **Show every contract change in the quiz** (step 4), and ask there about any field, type or provider the spec leaves open. Write to the tracker only after approval; a change to an open contract ticket gets a comment saying why.

## Contract file

```yaml
"Run: start":
  via: POST /datasets/{datasetId}/runs
  request: { kind: string }
  response: { runId: string }
"Run: finished":
  via: queue run-status
  message: { runId: string, status: string, flagsFile: string }
```

Each module writes its own types from it.
