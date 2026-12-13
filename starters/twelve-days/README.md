# Play The Twelve Days of NativeScript with a coding agent

Open this repository in a coding agent and say "Let's play today's chapter". The agent starts your own copy of the chapter, gives you a link that opens it on your phone in [NativeScript Preview](https://preview.nativescript.org), and changes it as you ask, checking each change in a screenshot of your phone.

You need NativeScript Preview on an iPhone or Android phone. Some chapters run on a Mac, Windows PC or Linux desktop instead; those start from a terminal on that computer.

## Get your own copy

Cloud agents work on a repository of yours, so copy this folder into one:

```sh
npx degit NativeScript/edge-agents/starters/twelve-days twelve-days
cd twelve-days && git init && git add -A && git commit -m "Twelve Days starter"
```

Then push it to a new GitHub repository and open that in your agent. On your own computer, open the folder in your agent and skip the push.

## How it works

The agent uses NativeScript Edge's MCP server, `https://preview.nativescript.org/p/mcp`, which needs no account or key. This repository configures it for each agent:

| Agent | Config |
| --- | --- |
| Claude Code, in a terminal or on the web | `.mcp.json` |
| Codex | `.codex/config.toml` (Codex loads it once the project is trusted) |
| Antigravity | `.agents/mcp_config.json` |
| Grok Build | `.cursor/mcp.json` |
| VS Code (GitHub Copilot) | `.vscode/mcp.json` |

`AGENTS.md` (and `CLAUDE.md`, which points at it) tells the agent how to play. Your project's keys are never written to the repository: keep the IDE link the agent gives you, and paste it into a later session to carry on.

## Cloud agents

Cloud agents run in a sandbox whose network may not reach `preview.nativescript.org` until you allow it:

- **Claude Code on the web:** in the environment's settings, add `preview.nativescript.org` to the allowed domains, or choose full network access.
- **Codex cloud:** turn on internet access for the agent phase and allow `preview.nativescript.org`.
- **Grok Build Cloud Agents:** allow `preview.nativescript.org` in the network settings, and add the MCP server in the Grok Build web app, since hosted agents don't read `.cursor/mcp.json`.
- **GitHub Copilot coding agent:** add the server under the repository's Settings → Copilot → MCP servers:

  ```json
  { "mcpServers": { "nativescript-edge": { "type": "http", "url": "https://preview.nativescript.org/p/mcp", "tools": ["*"] } } }
  ```

- **Jules** only connects to its own list of MCP servers, so it can't use this one.

## Without a repository

The same server works from any MCP client: `claude mcp add --transport http nativescript-edge https://preview.nativescript.org/p/mcp`, or a custom connector in claude.ai or ChatGPT with no sign-in. In a terminal, `npx @nativescript/edge-cli live --from <starter>` starts a chapter in the current folder and sets that folder up for Claude Code, Codex, Antigravity, Grok Build and VS Code.
