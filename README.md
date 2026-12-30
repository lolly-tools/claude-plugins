# Lolly plugins for Claude

The plugin marketplace for [Lolly](https://lolly.tools) (`2.0.0`). This repository holds one file, the list. Each plugin lives beside the code it describes.

```
/plugin marketplace add lolly-tools/claude-plugins
/plugin install lolly@lolly
/plugin install lolly-work@lolly
```

| Plugin | Version | What it adds | Source |
|---|---|---|---|
| `lolly` | `2.0.0` | The Lolly skill and the open `https://lolly.tools` MCP server, which needs no account and no token. Make images, charts, posters, decks, diagrams, QR codes and print files from a design system. | [lolly-tools/lolly](https://github.com/lolly-tools/lolly/tree/main/integrations/claude/lolly) |
| `lolly-work` | `2.0.0` | The Lolly Work skill and an organisation MCP connection (`/api/v1/mcp`) to your private Lolly Work instance. Prompts for your instance URL and an owner-minted service token (`lwt_...`). | [lolly-tools/lolly-work](https://github.com/lolly-tools/lolly-work/tree/main/integrations/claude/lolly-work) |

## Which setup do I need?

- **Public `https://lolly.tools` (no token needed)**: install `lolly@lolly`. Public `lolly.tools` has no accounts or MCP tokens.
- **A private Lolly Work instance, acting under your own member account**: sign in to your Work instance (for example `https://lolly.ing` or your internal team URL), open **Settings → My Agents → Add agent** (or **Invite agent** inside a document or project), and paste the generated MCP configuration directly into Claude. You do not need an owner-minted `lwt_...` service token for personal or document access.
- **A private Lolly Work instance, organisation-wide automation**: install `lolly-work@lolly` and enter your Work instance URL (never `https://lolly.tools`) plus a scoped service token (`lwt_...`) minted by an instance owner in **Console → Agents** or with `lw tokens create --label <name> --scopes render`.

Claude fetches only each plugin's folder, so an install takes a few seconds.

Report a problem with a plugin in its own repository. The list is under the [Mozilla Public License 2.0](https://www.mozilla.org/en-US/MPL/2.0/), as the plugins are.
