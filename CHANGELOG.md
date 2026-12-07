# Changelog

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
