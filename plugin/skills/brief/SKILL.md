---
name: brief
description: How apps built with Jumpstack are made — read before building any Jumpstack ticket. Use when starting work in a Jumpstack project repository or when the builder asks how the app should be built.
---

# Building a Jumpstack app

- The build brief is the source of truth: read `SPEC.md` in the repository and the workspace's brief through the
  Jumpstack connection (the `build-brief` resource, `jumpstack://<workspace>/build-brief`; `get_scope` and
  `get_workflow` for more) before changing anything.
- The app follows the company's checks: secrets, dependencies, code, accessibility, licences, personal data and the
  company's own checks (`claim_ticket` returns the company's confirmed `rules`, each a name and the sentence it came
  from; `get_ticket` shows each check's findings). Write code that passes them:
  no keys in code, labelled form fields, no personal data in logs, analytics, URLs or browser storage.
- Personal data stays where the brief says. Previews run on made-up records only.
- Keep each ticket small and on its own branch. Jumpstack opens the pull request; the builder reviews the proof and
  says "Looks right" before anything reaches `main`.
