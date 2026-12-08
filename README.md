# Lolly plugins for Claude

The plugin marketplace for [Lolly](https://lolly.tools). This repository holds
one file, the list. Each plugin lives beside the code it describes.

```
/plugin marketplace add lolly-tools/claude-plugins
/plugin install lolly@lolly
/plugin install lolly-work@lolly
```

| Plugin | What it adds | Source |
|---|---|---|
| `lolly` | The Lolly skill and the open Lolly MCP server, which needs no account. Make images, charts, posters, decks, diagrams, QR codes and print files from a design system. | [lolly-tools/lolly](https://github.com/lolly-tools/lolly/tree/main/integrations/claude/lolly) |
| `lolly-work` | The Lolly Work skill and a connection to your organisation's own instance. Asks for the instance address and a service token. | [lolly-tools/lolly-work](https://github.com/lolly-tools/lolly-work/tree/main/integrations/claude/lolly-work) |

Claude fetches only each plugin's folder, so an install takes a few seconds.

Report a problem with a plugin in its own repository. The list is under the
[Mozilla Public License 2.0](https://www.mozilla.org/en-US/MPL/2.0/), as the
plugins are.
