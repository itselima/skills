---
name: prove
description: "Prove a ticket, a spec or a release on the real app, as a user, and report pass, fail or blocked for each check and acceptance criterion. Changes no code."
---

Prove what the caller names: a ticket, a spec or a release. Each surface is a top folder of the repo, and its recipe is the `## Proof` section of that folder's `CLAUDE.md`, in the shape below. In a repo with one surface, the recipe is in the root `CLAUDE.md`. Read the recipes on the branch you prove, so a recipe the diff adds counts. Everything that is particular to a surface (its tools, its ports, its logins, its sample data) lives in its recipe, never in this skill. If a recipe says otherwise for its surface, the recipe wins, except the Rules.

## Steps

1. **Find the scope.**
   - Ticket: the base is the integration branch the caller names; the criteria are the ticket's acceptance criteria.
   - Spec: the base is the spec's target branch; the criteria are the spec's use cases and every acceptance criterion of its tickets.
   - Release: the base is the branch the release merges into, which the caller names; the criteria are every use case of every spec in the release.

   Prove the branch that is checked out. Find the surfaces its diff touches (`git diff <base>...HEAD`), by top folder. If a touched folder's `CLAUDE.md` has no `## Proof` section, report the surface as blocked, with the reason "no recipe for <surface>"; the caller writes the recipe. Every criterion on that surface is blocked too.
2. **Run the checks** of each touched surface's recipe, with the base in place of `<base>`. One line per check; a surface with no recipe gets one blocked line. If a check fails, report the checks with no Criteria section and stop: the caller fixes them and proves again. If a check is blocked, go on with the other surfaces.
3. **Start** each touched surface as its recipe says.
   - Ticket: start your own instance of each surface the diff changes, apart from the instances of other proofs that run at the same time, as the recipe says. A surface the diff doesn't change can use one shared instance built from the integration branch.
   - Spec or release: start the recipe's standard instance.
4. **Prove each criterion as a user**, on its surface, as the recipe's User proof says. Name the data you create with the ticket or spec key, and never edit or delete data you didn't create. For a module that isn't merged yet, use the recipe's stubs. If a criterion fails, go on with the others. List every error you see outside the criteria under Notes in the report, and nothing else; the caller decides.
5. **Shut down** every process you started, whether the proof passed, failed or was blocked, so nothing keeps running.
6. **Report**, in this shape:

   ```markdown
   **Proof: pass | fail | blocked**

   ## Checks
   - <check>: pass | fail | blocked: <one-line reason>

   ## Criteria
   - <criterion>: pass | fail | blocked: <one-line reason>

   ## Notes
   - <an error you saw outside the criteria, and where>, or None
   ```

   The proof passes only when every line passes. It fails if any line fails; otherwise it's blocked if any line is blocked. Every line gets a reason; a fail line says what you saw.

## Recipe shape

A surface's `CLAUDE.md` holds its recipe in a `## Proof` section:

- **Start:** how to run the surface locally, and how a ticket proof keeps its instance apart from other proofs.
- **Checks:** the commands that check the code, scoped to the diff against `<base>`; for a release, `<base>` is `main`.
- **User proof:** how to act as a user, with which tools and sample data, the rules those tools need, and what a pass looks like.
- **Stubs:** how to stand in for a module whose spec isn't merged yet, from the contract ticket.

## Rules

- A criterion passes only when you see its expected result on the real surface. Code that compiles, a test you didn't run, or your own reading of the diff is not a pass.
- **Fail** means the code is wrong. **Blocked** means you couldn't run the check or the criterion (a tool not available, a sample missing, no recipe); never report either one as a pass.
- Never write a credential value into a recipe, a report or a commit.
- Change no code, make no commits and record no PR flags: the caller fixes and flags.
