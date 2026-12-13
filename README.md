# NativeScript Edge for coding agents

Build NativeScript apps that run live on your phone or computer, with the coding agent you already use. Start your own project from a starter app or a chapter of [The Twelve Days of NativeScript](https://preview.nativescript.org/p/twelve-days), open it on your phone in [NativeScript Preview](https://preview.nativescript.org), and ask for changes. The agent checks each change in a screenshot of your phone.

Everything here talks to one MCP server, `https://preview.nativescript.org/p/mcp` (streamable HTTP, no account or key):

- **Tools:** `campaign`, `listStarters`, `startProject`, `openProject`, and every project tool (`projectGuide`, `listFiles`, `readFile`, `writeFile`, `deleteFile`, `projectInfo`, `readDeviceLogs`, `screenshot`, `viewTree`, `restartApp`).
- **Prompts:** `play-today`, `play-chapter`, `try-starter`.
- In chat apps that support MCP Apps, `startProject` shows the pairing QR code in the conversation.

## What's here

| Path | What it is |
| --- | --- |
| [`plugins/nativescript-edge`](plugins/nativescript-edge) | The plugin: the MCP server, the `nativescript-edge` skill, 23 `ns-*` skills on NativeScript runtime code, and rules |
| [`starters/twelve-days`](starters/twelve-days) | A repository to copy for playing in a cloud agent (Claude Code on the web, Codex cloud, Copilot coding agent) |
| `.claude-plugin/marketplace.json` | The Claude Code marketplace (Codex's desktop app reads it too) |
| `.agents/plugins/marketplace.json` | The Codex marketplace |
| `gemini-extension.json` | The Gemini CLI extension |
| `server.json` | The MCP Registry entry |
| `openai/` | The manifest and MCP file for the OpenAI Plugins Directory upload, kept out of the plugin folder because Claude's directory refuses an `mcp.json` (see PUBLISHING.md) |

## Install

### Claude Code

```sh
claude plugin marketplace add NativeScript/edge-agents
claude plugin install nativescript-edge@nativescript
```

You get the MCP server, its prompts as slash commands, and the skills. The server alone: `claude mcp add --transport http nativescript-edge https://preview.nativescript.org/p/mcp`.

### Codex

```sh
codex plugin marketplace add NativeScript/edge-agents
```

Then install `nativescript-edge` from `/plugins` in Codex or the Plugins Directory in the ChatGPT desktop app. The server alone, in `~/.codex/config.toml`:

```toml
[mcp_servers.nativescript-edge]
url = "https://preview.nativescript.org/p/mcp"
```

### Antigravity

```sh
git clone https://github.com/NativeScript/edge-agents
agy plugin install ./edge-agents/plugins/nativescript-edge
```

The server alone: `agy mcp add --type http nativescript-edge https://preview.nativescript.org/p/mcp`.

### Gemini CLI

```sh
gemini extensions install https://github.com/NativeScript/edge-agents
```

### Grok Build (formerly Cursor)

Open `cursor://anysphere.cursor-deeplink/mcp/install?name=nativescript-edge&config=eyJ1cmwiOiJodHRwczovL3ByZXZpZXcubmF0aXZlc2NyaXB0Lm9yZy9wL21jcCJ9`

### VS Code

```sh
code --add-mcp '{"name":"nativescript-edge","type":"http","url":"https://preview.nativescript.org/p/mcp"}'
```

### Claude (claude.ai, Claude Desktop) and ChatGPT

Add a custom connector with the URL `https://preview.nativescript.org/p/mcp` and no authentication.

### Skills only

```sh
npx skills add NativeScript/edge-agents
```

### In a project folder

`npx @nativescript/edge-cli live` starts a project in the current folder and writes configs for Claude Code, Codex, Antigravity, Grok Build, VS Code and Gemini CLI that start `npx @nativescript/edge-cli mcp`. That server reads the project's keys from `.ns-edge.json`, so its tools need no project id or key.

## Your project's keys

`startProject` returns an IDE link (`https://preview.nativescript.org/p/<id>/#key=<writeKey>`). The write key in it edits the project, so keep it to yourself; open the link once in your browser so the project counts on your Twelve Days tree, and paste it into a later session to carry on. To share a project, share the link without `#key=…`: it opens read-only with Fork to Edit.

## License

[MIT](LICENSE)
