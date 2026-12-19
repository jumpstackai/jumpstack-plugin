# Jumpstack plugin for Claude Code

Jumpstack's plugin for Claude Code: link your Claude to Jumpstack, take the tickets you are handed, and push what you
build through Jumpstack. This repository is both the marketplace and the plugin.

## Install (Claude Code)

```
/plugin marketplace add jumpstackai/jumpstack-plugin
/plugin install jumpstack@jumpstack
```

Then `/mcp` → `jumpstack` → sign in once with your company account in the browser. Your Claude reaches your company's
workspaces and nothing else; Jumpstack never sees your Claude key.

Company-managed alternative (Claude Team / Enterprise owners): in managed settings add the marketplace and enable the
plugin for everyone, so builders do nothing:

```json
{
  "extraKnownMarketplaces": { "jumpstack": { "source": { "source": "github", "repo": "jumpstackai/jumpstack-plugin" } } },
  "enabledPlugins": { "jumpstack@jumpstack": true }
}
```

## Contents

| Path | What |
|---|---|
| `.claude-plugin/marketplace.json` | the marketplace (one plugin) |
| `plugin/.claude-plugin/plugin.json` | the plugin (semver; bump it, or `claude plugin update` says "already latest") |
| `plugin/.mcp.json` | Jumpstack's MCP server (OAuth). Its `X-Jumpstack-Plugin` header is the **connection version**, frozen at `"0.3.1"` — not the release (see Releases). The address is `JUMPSTACK_MCP_URL` when set (a test or local stack), else `https://api.app.jumpstack.ai/mcp` |
| `plugin/skills/go/` | "Jumpstack GO" (`/jumpstack:go`): list → claim → build the static site in `site/` → `get_push_token` (or `get_push_access`) → push → proof steps → mark done |
| `plugin/skills/brief/` | how Jumpstack apps are built |
| `plugin/bin/git-credential-jumpstack` | git's credential helper: keeps the one-hour, one-repository GitHub token `get_push_token` hands out (`keep-github`), or the per-ticket push link (`jspc_…`) `get_push_access` hands out (`keep`), each for that one address only; refuses anything else — never a personal GitHub key |

## What Claude builds (for now)

Each app is a **static site in `site/`**: `site/index.html` and its assets (styles, scripts, images), with relative
links and no server, back end or build step. Jumpstack serves `site/` as it is at the pushed commit, at the app's preview
address and, once the app goes live, at its own address. The "Jumpstack GO" skill tells Claude so.

## How a push works today (a one-hour token for one repository)

1. `get_push_token` (MCP, for a ticket you are building, with the app's repository `jumpstack-apps/<app>`) answers
   `remote` (`https://github.com/jumpstack-apps/<app>.git`), `token`, `expires_at` and `branch`. The token is a GitHub
   App installation token for that ONE repository, allowed to push code only, for about an hour. It is refused for
   any other repository, another company's workspace, a ticket someone else is building, or a connection that has
   ended.
2. `printf '%s' '<token>' | git-credential-jumpstack keep-github <remote> <expires_at>` (inside the repository). The
   helper writes it to `~/.config/jumpstack/github/` (0600) and tells git — for `https://github.com` only, this
   repository's path only — to ask this helper and no other. It answers git only for that repository of
   `jumpstack-apps` (`JUMPSTACK_GITHUB_ORG`), and only until the token ends; then git's push is refused and Claude asks
   again. Set `JUMPSTACK_GRANT` to your connection's access token and the helper asks Jumpstack for the new token itself
   (`JUMPSTACK_API`, by default `https://api.app.jumpstack.ai`), for the ticket of the branch you push (`js-<n>-…`).
3. `git push origin js-<n>-…`.

## How a push works through Jumpstack's push address (when it is switched on)

1. `get_push_access` (MCP, for a ticket you are building) answers `remote` (`https://git.jumpstack.ai/<company>/<repo>.git`),
   `capability` (`jspc_…`) and `branch`. The capability opens one repository, branches `js-<n>-*` of that ticket, for
   at most two hours; it ends when the ticket leaves Building or the person leaves the company.
2. `printf '%s' '<capability>' | git-credential-jumpstack keep <remote>` (inside the repository). The helper writes the
   link to `~/.config/jumpstack/push/` (0600), sets the remote `jumpstack`, and tells git — for that address only — to
   ask this helper and no other (`credential.<origin>.helper`, `useHttpPath`). The helper keeps and answers ONLY for the
   push origin `JUMPSTACK_PUSH_ORIGIN` (a local stack sets it, e.g. `http://127.0.0.1:4836`), else
   `https://git.jumpstack.ai` — scheme, host and port exactly; http only on exactly `localhost` / `127.0.0.1`.
3. `git push jumpstack js-<n>-…`. Jumpstack's push proxy checks the push, mints a one-repository GitHub token for that
   one request on its own side, and forwards. `main`, tags, deletes and other tickets' branches are refused.

The plugin's `bin/` is on the Bash tool's PATH while the plugin is enabled, so the skill calls the helper by name.

## When something fails

- After a plugin update, or when Jumpstack's tools answer "needs authentication": `/mcp` → jumpstack → Authenticate.
  One Claude per folder.

## Try it locally

`claude plugin validate .` and `claude plugin validate plugin` pass.

Releases: tag `jumpstack--v<version>` (`claude plugin tag --push`). The release's version lives in `plugin.json`,
`marketplace.json` and `CHANGELOG.md` — bump those. **Never change the `X-Jumpstack-Plugin` header in `.mcp.json`: it
is frozen at `"0.3.1"` from 12 Dec 2026, for the whole line.** Claude Code keeps a server's sign-in under a key made
from the server's configuration, headers included, so a new header value most likely leaves every builder's saved
sign-in behind after an update ("needs authentication" until they Authenticate again). The header is therefore the
connection version, not the release: what Jumpstack shows as the "plugin version" (the MCP audit, a linked Claude) is
`0.3.1` whatever is installed. Follow-up: a real version carrier (a `plugin_version` the skill passes on its first
call).
