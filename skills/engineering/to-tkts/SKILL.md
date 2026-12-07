---
name: to-tkts
description: "Cut a spec into tickets: runs to-tickets, with a contract ticket first for each operation between a module this spec builds and one it does not, when the code does not have it yet."
disable-model-invocation: true
---

Call the Skill tool with "to-tickets" on the spec the user names, with the rules below. If the call is refused because `.claude/skills/to-tickets/SKILL.md` has `disable-model-invocation: true`, offer to delete that line; if it still fails, ask the user to start a new session. If the skill is missing, give the user `npx skills add mattpocock/skills --skill to-tickets`.

Specs for different modules are built in parallel by agents that never talk. A contract ticket gives them one shared definition of each operation, in the contract files that `contracts/README.md` describes.

## Rules

1. **List the cross-spec operations** (step 2). From the spec's API contracts section, list each HTTP call, SignalR push or queue message between a module this spec builds and one it does not. Use the module names from the project's tracker doc. If the spec lists one operation twice (its current shape and a change), treat it as one change.
2. **Check the contract file** `contracts/api/openapi.yaml` on the target branch. Match an HTTP call by method and path, with path parameter names ignored (`POST /datasets/{}/runs`); match a message by its name and transport.
   - In the file and unchanged, built or planned: skip it. A ticket of this spec that uses or provides a planned entry is blocked by the contract ticket that wrote it, if that ticket is still open.
   - Built (no planned mark) and changed by this spec: no contract entry. The API ticket makes the change through the update script (`contracts/README.md`), and every ticket that uses the change is blocked by it. If this spec has no API ticket, put the change in the contract ticket's description as a pending API change, not in the file; the API spec's cut turns it into an API ticket and blocks the users on it. A rename or removal uses to-tickets' expand–contract steps.
   - Planned and changed, or missing: it needs an entry.
   If nothing needs an entry, run to-tickets with only the blocking above.
3. **Name each operation** `<term>: <verb>` (`Run: start`, `Run: finish`), with the term a single noun spelled as in `GLOSSARY.md`.
4. **Find the open contract ticket** for each module pair: label `contract`, title starting `Contract:` and naming both modules, in any status but Done. If it is still To Do, add this spec's entries to it with a comment saying why; reuse any entry with the same term that serves the same use case, even under another verb, and block this spec's tickets that use a reused entry on it. If it has any later status, leave that pair's entries out of this cut and tell the user to run this skill again once it is merged; the other pairs go on.
5. **Put the contract ticket first** (step 3), when step 4 found none to add to. Title `Contract: <A> and <B>`, alphabetical; label `contract`. Its description holds the entries; building it writes them by hand into the contract file, marked planned. It blocks every ticket of this spec that uses or provides its operations; tickets of other specs that are already started stay as they are.
6. **Show every contract change in the quiz** (step 4), and ask there about any field, type, sender, provider or consumer the spec leaves open. Write to the tracker only after approval.
