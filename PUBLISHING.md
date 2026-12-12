# Publishing

Steps for the maintainers, in order. The MCP server (`https://preview.nativescript.org/p/mcp`) is live; everything here only lists it.

## 1. Make this repository public

GitHub → Settings → General → Danger Zone → Change visibility → Public. Every install command in the README needs it.

Then add the `gemini-cli-extension` topic (About → ⚙ → Topics), which is how the Gemini CLI gallery finds `gemini-extension.json`.

## 2. MCP Registry (`org.nativescript/edge`)

`server.json` is ready. Proving `nativescript.org` lets us publish any `org.nativescript/*` name.

```sh
brew install mcp-publisher openssl@3
cd edge-agents
OPENSSL=/opt/homebrew/opt/openssl@3/bin/openssl   # macOS's LibreSSL has no Ed25519
$OPENSSL genpkey -algorithm Ed25519 -out mcp-registry-key.pem   # keep it out of git, in a password manager
echo "v=MCPv1; k=ed25519; p=$($OPENSSL pkey -in mcp-registry-key.pem -pubout -outform DER | tail -c 32 | base64)"
```

Add the printed value as a **TXT record on the apex `nativescript.org`** (name `@`, not a subdomain), wait for it to resolve (`dig +short TXT nativescript.org`), then:

```sh
export MCP_PRIVATE_KEY="$($OPENSSL pkey -in mcp-registry-key.pem -noout -text | sed -n '/priv:/,/pub:/p' | sed '1d;$d' | tr -d ' :\n')"
mcp-publisher login dns --domain nativescript.org
mcp-publisher validate
mcp-publisher publish
curl -s "https://registry.modelcontextprotocol.io/v0.1/servers?search=org.nativescript/edge"
```

For a later change, bump `version` in `server.json` and publish again. Keep the TXT record: removing it stops future logins, not the listing.

## 3. Claude: plugin and connector directories

Both are submitted at https://claude.ai/directory/manage → **Submit new**, by an Owner of a paid organization.

- **Plugin bundle:** repository `NativeScript/edge-agents`, plugin path `plugins/nativescript-edge`, branch `main`. Check first with `claude plugin validate --strict plugins/nativescript-edge` (it passes). It asks data-handling questions and a contact email. The privacy policy is OpenJS Foundation's (`https://privacy-policy.openjsf.org`), which nativescript.org links to.
- **MCP connector** (for claude.ai, Claude Desktop and mobile without the plugin): URL `https://preview.nativescript.org/p/mcp`, "no sign-in required". It needs a privacy policy URL, an icon, a docs URL (this README), a support contact, and a test of every tool. It also requires every tool to carry a `title` and a `readOnlyHint` or `destructiveHint` annotation, which the server doesn't send yet.

Without either listing, anyone can already use `claude plugin marketplace add NativeScript/edge-agents`, or add the URL as a custom connector.

## 4. OpenAI: ChatGPT and Codex Plugins Directory

Without a listing, Codex users can run `codex plugin marketplace add NativeScript/edge-agents`, and ChatGPT users can add a custom connector.

For a listing: https://platform.openai.com/plugins → **Upload new or existing plugin**, with this ZIP, which adds `openai/`'s manifest and MCP file to the plugin's skills:

```sh
rm -rf build && mkdir -p build/openai/assets
cp -R plugins/nativescript-edge/skills build/openai/
cp openai/plugin.json openai/mcp.json build/openai/
cp plugins/nativescript-edge/.claude-plugin/icon.png build/openai/assets/logo.png
(cd build/openai && zip -qr ../nativescript-edge-openai.zip .)
```

It needs organization verification and:

- website, support, privacy policy and terms of service URLs;
- domain verification: a token served as plain text at `https://preview.nativescript.org/.well-known/openai-apps-challenge`. That path belongs to the classic Preview Worker, not ns-edge, so it has to be added there;
- for review: five test prompts that should use the plugin and three that shouldn't, a demo recording URL, and release notes.

`openai/mcp.json` already declares `auth.type: "none"`.

## 5. Gemini CLI

Nothing to submit. The gallery indexes public repositories with the `gemini-cli-extension` topic and a root `gemini-extension.json`, daily. Keep `version` in `gemini-extension.json` in step with any GitHub release tag.

## 6. Skills (skills.sh)

Nothing to submit. `npx skills add NativeScript/edge-agents` finds all 24 skills, and skills.sh ranks repositories from the CLI's install counts.

## 7. Antigravity

There's no public plugin directory to submit to. People install from a clone: `agy plugin install ./edge-agents/plugins/nativescript-edge`.

## 8. Twelve Days starter

To offer it as a GitHub template (Use this template), copy `starters/twelve-days` into its own repository, for example `NativeScript/twelve-days-starter`, and tick Settings → Template repository. Until then, `npx degit NativeScript/edge-agents/starters/twelve-days` works.
