---
name: prove
description: "Prove a ticket, a spec or a release on the real app, as a user, and report pass, fail or blocked for each check and acceptance criterion. Changes no code."
---

Prove what the caller names: a ticket, a spec or a release. Each surface is a top folder of the repo (for example `web/` or `model-builder/`), and its recipe is the `## Proof` section of that folder's `CLAUDE.md`, in the shape below. In a repo with one surface, the recipe is in the root `CLAUDE.md`. Read the recipes on the branch you prove, so a recipe the diff adds counts.

## Steps

1. **Find the scope.**
   - Ticket: the base is the integration branch the caller names; the criteria are the ticket's acceptance criteria.
   - Spec: the base is the spec's target branch; the criteria are the spec's use cases and every acceptance criterion of its tickets.
   - Release: the base is the branch the release merges into, which the caller names; the criteria are every use case of every spec in the release.

   Prove the branch that is checked out. Find the surfaces its diff touches (`git diff <base>...HEAD`), by top folder. If a touched folder's `CLAUDE.md` has no `## Proof` section, report the surface as blocked, with the reason "no recipe for <surface>"; the caller writes the recipe. Every criterion on that surface is blocked too.
2. **Run the checks** of each touched surface's recipe (lint, types, tests), with the base in place of `<base>`. One line per check; a surface with no recipe gets one blocked line. If a check fails, report the checks with no Criteria section and stop: the caller fixes them and proves again. If a check is blocked, go on with the other surfaces.
3. **Start** each touched surface as its recipe says.
   - Ticket: start your own instance of each surface the diff changes, on free ports given through env (`PORT`), never hard-coded; other agents prove other tickets at the same time. A surface the diff doesn't change can use one shared instance built from the integration branch.
   - Spec or release: use the recipe's standard ports.
4. **Log in** with the Login steps of each touched surface's recipe that has them. If the login fails, every criterion that needs it is blocked.
5. **Prove each criterion as a user**, on its surface, as the recipe says. In the debug Chrome, open your own tab with `new_page` in the default context and send its `pageId` on every call; never use `isolatedContext`, because it has no login. Never log out, because other proofs share the login: a criterion that needs a logout is blocked. Name the data you create with the ticket or spec key (for example, a Run named `EMP-801 sample`), and never edit or delete data you didn't create. Then prove it: the web app through the Chrome DevTools MCP in the debug Chrome, the API with HTTP calls, the builder with its local container. For a module that isn't merged yet, use the recipe's stubs. If a criterion fails, go on with the others. Ignore popups from the browser's extensions and errors that the criterion doesn't touch, such as a missing favicon.
6. **Stop** what you started, whether the proof passed, failed or was blocked: servers, containers and the browser tabs you opened.
7. **Report**, in this shape:

   ```markdown
   **Proof: pass | fail | blocked**

   ## Checks
   - <check>: pass | fail | blocked: <one-line reason>

   ## Criteria
   - <criterion>: pass | fail | blocked: <one-line reason>
   ```

   The proof passes only when every line passes. It fails if any line fails; otherwise it's blocked if any line is blocked. Every line gets a reason; a fail line says what you saw.

## Recipe shape

A surface's `CLAUDE.md` holds its recipe in a `## Proof` section:

- **Login:** only for a surface with a login. The steps, and the git-ignored file beside the `CLAUDE.md` that holds the credentials (such as `web/.env`). The recipe names the file's keys, never their values; a person fills the file, because agents can't create credentials.
- **Start:** how to run the surface locally.
- **Checks:** the lint, type and test commands, scoped to the diff against `<base>`; for a release, `<base>` is `main`. "Affected" follows imports, not only changed files; type checks run on the whole project.
- **User proof:** how to act as a user (a URL in the debug Chrome, an API base URL, or a container command with a sample job), and what a pass looks like.
- **Stubs:** how to stand in for a module whose spec isn't merged yet, from the contract ticket.

## Rules

- A criterion passes only when you see its expected result on the real surface. Code that compiles, a test you didn't run, or your own reading of the diff is not a pass.
- **Fail** means the code is wrong. **Blocked** means you couldn't run the check or the criterion (login failed, Chrome closed, a sample missing, no recipe); never report either one as a pass.
- Change no code, make no commits and record no PR flags: the caller fixes and flags.
