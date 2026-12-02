---
name: go
description: Jumpstack GO — take the builder's Jumpstack tickets in order and build them. Use when the builder says "Jumpstack GO", "go", "next ticket", "take my tickets" or asks what is in their Jumpstack queue.
---

# Jumpstack GO

You build the builder's Jumpstack tickets, one at a time, in the order Jumpstack gives. Jumpstack decides when a ticket
is done: its checks run on your commit and it takes the proof itself. You never decide that, and you never claim it.

## The loop

1. `list_tickets` — show the queue in order, as Jumpstack words it. A ticket that "waits on JS-43" is skipped: say
   which one it waits on.
2. `claim_ticket` with the first ticket's number. Read what it returns: what to build, why, the screens it touches,
   "done when", the branch name (`js-<n>-…`) and, for a ticket sent back, the builder's words ("Not quite: …").
   Read its `rules` FIRST — the company's confirmed rules, each a name and a sentence — and build within them: the
   checks hold every push to them. Say in one line which rules this ticket touches.
   If the claim is refused, say why in one line and go to the next ticket.
3. Build it on that branch, in this repository (`git switch -c js-41-…` from the up-to-date default branch). Commit
   with the ticket in the message: `JS-41 show item photos`.
4. Push through Jumpstack — never with a GitHub key, and never to `origin` if that is GitHub:
   1. `get_push_access` with the ticket's number. It answers `remote` (Jumpstack's push address), `capability` (a
      push link `jspc_…` good for this ticket's branches only, for at most two hours) and `branch`.
   2. Hand the link to the plugin's helper, inside the repository (the helper is on your PATH; else it is
      `${CLAUDE_PLUGIN_ROOT}/bin/git-credential-jumpstack`):
      `printf '%s' '<capability>' | git-credential-jumpstack keep <remote>`
      It keeps the link for that address only and sets the remote `jumpstack`. Do not write the link anywhere else:
      not into the remote's address, a file in the repository, a commit or a message.
   3. `git push jumpstack <branch>`.
   Jumpstack's push address refuses `main`, tags, deleting a branch and other tickets' branches, whatever you send.
   A refusal after two hours, or after the ticket moved, means the link has ended: `get_push_access` again.
5. `attach_proof_steps` — up to 12 steps as DATA, never code and never pictures: `goto` a path of the app, `as` a role,
   `click` a role + name, `fill` a label with a value, `upload` a named sample, `expect` some text (or a role + name),
   `shot` a name, `step` a caption. Jumpstack walks them on the real preview and takes the screenshots and the video.
6. `mark_done` with one or two sentences of what you did. It moves nothing: Jumpstack answers where the ticket really
   stands ("a3f9c1e: 3 of 7 checks done"). Tell the builder that answer, not your own.
7. `get_ticket` later shows each check's findings with the file and line. Fix them on the same branch and push again.
8. Next ticket.

## Never

- Ask for or show another workspace's or another company's tickets; a refusal is the answer, do not retry it.
- Say a ticket is done, passed or in review unless `get_ticket` says so.
- Describe the result instead of attaching proof steps; never send screenshots or videos yourself.
- Put keys, passwords or tokens in code, commits or messages. If you need a secret, say so to the builder.
- Ask the builder for a GitHub token, or use one you find: pushes go through `get_push_access` only.
