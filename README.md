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
| `plugin/.mcp.json` | Jumpstack's MCP server (OAuth; the `X-Jumpstack-Plugin` header lets Jumpstack say "out of date"). The address is `JUMPSTACK_MCP_URL` when set (a test or local stack), else `https://api.app.jumpstack.ai/mcp` |
| `plugin/skills/go/` | "Jumpstack GO" (`/jumpstack:go`): list → claim → build → `get_push_access` → push → proof steps → mark done |
| `plugin/skills/brief/` | how Jumpstack apps are built |
| `plugin/bin/git-credential-jumpstack` | git's credential helper for the push address: keeps the per-ticket push link (`jspc_…`) `get_push_access` hands out, for that one address; refuses anything else — never a GitHub key |

## How a push works (no GitHub key on the laptop)

1. `get_push_access` (MCP, for a ticket you are building) answers `remote` (`https://git.jumpstack.ai/<company>/<repo>.git`),
   `capability` (`jspc_…`) and `branch`. The capability opens one repository, branches `js-<n>-*` of that ticket, for
   at most two hours; it ends when the ticket leaves Building or the person leaves the company.
2. `printf '%s' '<capability>' | git-credential-jumpstack keep <remote>` (inside the repository). The helper writes the
   link to `~/.config/jumpstack/push/` (0600), sets the remote `jumpstack`, and tells git — for that address only — to
   ask this helper and no other (`credential.<origin>.helper`, `useHttpPath`). The helper keeps and answers ONLY for the
   push origin `JUMPSTACK_PUSH_ORIGIN` (a local stack sets it, e.g. `http://127.0.0.1:4836`), else
   `https://git.jumpstack.ai` — scheme, host and port exactly; http only on exactly `localhost` / `127.0.0.1` (S4-N6).
3. `git push jumpstack js-<n>-…`. Jumpstack's push proxy checks the push, mints a one-repository GitHub token for that
   one request on its own side, and forwards. `main`, tags, deletes and other tickets' branches are refused.

The plugin's `bin/` is on the Bash tool's PATH while the plugin is enabled, so the skill calls the helper by name.

## Try it locally

`claude plugin validate .` and `claude plugin validate plugin` pass.

Releases: tag `jumpstack--v<version>` (`claude plugin tag --push`) and bump `X-Jumpstack-Plugin` in `.mcp.json` with
`plugin.json` and `marketplace.json` (now 0.2.0).
