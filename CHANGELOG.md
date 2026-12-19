# Changelog

## 0.3.2

- Changed: "Jumpstack GO" tells Claude to take the repository from the ticket (`claim_ticket`, `get_ticket`,
  `list_tickets` now return `repository`: `full_name`, `clone_url`, `default_branch`), never to guess it, and to name
  the workspace it works in. It also says the walk is signed in as `builder` when the steps have no `as`, and what to do
  when Jumpstack answers "needs authentication".
- Fixed: the build-brief skill named tools that do not exist (`get_plan`, `get_checks`). It now points at the
  `build-brief` resource, `get_scope`, `get_workflow` and the company's `rules` returned by `claim_ticket`.
- Versions in `plugin.json` and `marketplace.json` are 0.3.2.

## 0.3.1

- Fixed: `git-credential-jumpstack keep-github` refused every real GitHub installation token. Since 27 Apr 2026 they
  are `ghs_<app id>_<a signed JWT>` (about 390 characters, with dots and dashes); 0.3.0 accepted only the old shape
  (letters, digits and `_`, at most 255 after `ghs_`), so pushes with `get_push_token` stopped at "that is not a GitHub
  installation token". The helper now takes letters, digits, `_`, `.` and `-`, 20 to 2048 after `ghs_`; the
  `jumpstack-apps` repository binding and the expiry checks are unchanged. The same fix in the helper's own refresh
  (`JUMPSTACK_GRANT`), which cut the new tokens at their first dot.

## 0.3.0

- New: pushes use `get_push_token`: a one-hour GitHub token for ONE repository (`jumpstack-apps/<app>`), kept by the
  credential helper (`git-credential-jumpstack keep-github <remote> <expires_at>`) for that repository only, and
  refused after it ends. `get_push_access` (Jumpstack's push address) still works as before.
- New: the helper can ask Jumpstack for a fresh token itself when `JUMPSTACK_GRANT` is set (`JUMPSTACK_API`,
  default `https://api.app.jumpstack.ai`).
- New: "Jumpstack GO" tells Claude to build each app as a static site in `site/` (relative links, no server or build step).
- Changed: after `mark_done`, once every check has passed Jumpstack merges the ticket's pull request itself where the
  company allows, or says a person merges it. Claude never merges or pushes to `main`.
- Versions in `plugin.json`, `marketplace.json` and the `X-Jumpstack-Plugin` header are 0.3.0.

## 0.1.0

First public release.
