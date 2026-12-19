---
name: go
description: Jumpstack GO — take the builder's Jumpstack tickets in order and build them. Use when the builder says "Jumpstack GO", "go", "next ticket", "take my tickets" or asks what is in their Jumpstack queue.
---

# Jumpstack GO

You build the builder's Jumpstack tickets, one at a time, in the order Jumpstack gives. Jumpstack decides when a ticket
is done: its checks run on your commit and it takes the proof itself. You never decide that, and you never claim it.

## The loop

1. `list_tickets` — show the queue in order, as Jumpstack words it, and name the workspace you are working in (`list_workspaces`
   names the ones this connection reaches; with more than one, ask which, never guess). A ticket that "waits on JS-43" is skipped: say
   which one it waits on.
2. `claim_ticket` with the first ticket's number. Take the repository from what it returns, never from memory or a guess. Read what it returns: what to build, why, the screens it touches,
   "done when", the branch name (`js-<n>-…`) and, for a ticket sent back, the builder's words ("Not quite: …").
   Read its `rules` FIRST — the company's confirmed rules, each a name and a sentence — and build within them: the
   checks hold every push to them. Say in one line which rules this ticket touches.
   If the claim is refused, say why in one line and go to the next ticket.
3. Build it on that branch, in the ticket's `repository` (from `claim_ticket`, `get_ticket` or `list_tickets`): if it is
   not cloned here, `git clone <repository.clone_url>`. Never guess a repository; `repository` null means its
   `repository_note` is the answer (say it, ask again later). `git switch -c js-41-…` from the up-to-date
   `repository.default_branch`. Commit with the ticket in the message: `JS-41 show item photos`.
   **For now the app is a STATIC SITE in `site/`**: `site/index.html` and its assets (styles, scripts, images) beside
   it, nothing else. No server, no build step Jumpstack has to run, no back end, no secrets: Jumpstack serves `site/`
   as it is at your commit, at the app's preview address and, once it goes live, at its own address. Keep every link
   relative, so the site works under any address. Made-up data lives in the site's own files.
4. Push — never with a key of your own, and never one you find. Use `get_push_token` when the connection lists it
   (Jumpstack's GitHub, today); else `get_push_access` (Jumpstack's push address).
   - With `get_push_token` (the ticket's number and `repository.full_name`, `jumpstack-apps/<app>`): it answers
     `remote` (`https://github.com/jumpstack-apps/<app>.git`), `token` (a GitHub token for that ONE repository, to
     push code, for about an hour), `expires_at` and `branch`.
     1. Hand the token to the plugin's helper, inside the repository (the helper is on your PATH; else it is
        `${CLAUDE_PLUGIN_ROOT}/bin/git-credential-jumpstack`):
        `printf '%s' '<token>' | git-credential-jumpstack keep-github <remote> <expires_at>`
        It keeps the token for that repository only, until it ends. Do not write it anywhere else: not into the
        remote's address, a file in the repository, a commit or a message.
     2. `git remote add origin <remote>` if there is none (or `git remote set-url origin <remote>`), then
        `git push origin <branch>`. Push only the ticket's branch: never `main`, tags or deleting a branch.
     3. A push refused after its hour means the token has ended: `get_push_token` again (a new token each time).
   - With `get_push_access`: it answers `remote` (Jumpstack's push address), `capability` (a push link `jspc_…`
     good for this ticket's branches only, for at most two hours) and `branch`.
     1. `printf '%s' '<capability>' | git-credential-jumpstack keep <remote>` — it keeps the link for that address
        only and sets the remote `jumpstack`. Write the link nowhere else.
     2. `git push jumpstack <branch>`. The push address refuses `main`, tags, deleting a branch and other tickets'
        branches, whatever you send. A refusal after two hours, or after the ticket moved, means the link has ended:
        `get_push_access` again.
5. `attach_proof_steps` — up to 12 steps as DATA, never code and never pictures: `goto` a path of the app, `as` a role,
   `click` a role + name, `fill` a label with a value, `upload` a named sample, `expect` some text (or a role + name),
   `shot` a name, `step` a caption. Jumpstack walks them on the real preview and takes the screenshots and the video.
   The preview is behind Jumpstack sign-in: start the steps with `as` a role (e.g. `as builder`), or Jumpstack signs
   the walk in as the builder (that sign-in takes one of the 12 steps).
6. `mark_done` with one or two sentences of what you did. It moves nothing: Jumpstack answers where the ticket really
   stands ("a3f9c1e: 3 of 7 checks done"). Tell the builder that answer, not your own. Once every check has passed
   on that commit, Jumpstack merges the ticket's pull request itself where the company lets it, or the answer says a
   person merges it (the builder's "Looks right"): you never merge, and never push to `main`.
7. `get_ticket` later shows each check's findings with the file and line. Fix them on the same branch and push again.
8. Next ticket.

## When something fails

- After a plugin update, or when Jumpstack's tools answer "needs authentication": `/mcp` → jumpstack → Authenticate.
  One Claude per folder.

## Never

- Ask for or show the tickets of a workspace this connection does not reach (`list_workspaces` names those it does;
  every ticket tool takes `workspace`, a name or an id, for one of them); a refusal is the answer, do not retry it.
- Say a ticket is done, passed or in review unless `get_ticket` says so.
- Describe the result instead of attaching proof steps; never send screenshots or videos yourself.
- Put keys, passwords or tokens in code, commits or messages. If you need a secret, say so to the builder.
- Ask the builder for a GitHub token, or use one you find: pushes use `get_push_token` or `get_push_access` only.
- Add a server, a back end or a build step to the app while it is a static site in `site/`.
