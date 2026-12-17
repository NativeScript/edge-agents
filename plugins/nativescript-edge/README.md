# NativeScript Edge

Build and change NativeScript apps that run live on your phone or computer. Start your own project from a starter app or a chapter of The Twelve Days of NativeScript, open it on your phone in the free NativeScript Preview app (App Store and Google Play), and ask Claude for changes. Claude checks each change in a screenshot of your phone.

## Install

In Claude Code:

```
/plugin install nativescript-edge --marketplace NativeScript/edge-agents
```

## What it adds

- **The `nativescript-edge` MCP server** at `https://preview.nativescript.org/p/mcp`, with no account or sign-in. Its tools:
  - `campaign`, `listStarters`: what you can start from.
  - `startProject`, `openProject`: start your own project from a starter app or template, or carry on with one of yours from its IDE link.
  - `projectGuide`, `listFiles`, `readFile`, `writeFile`, `deleteFile`, `projectInfo`: read and change the project.
  - `screenshot`, `viewTree`, `readDeviceLogs`, `restartApp`: check the app on your paired phone or computer.
- **Prompts:** `play-today`, `play-chapter`, `try-starter`.
- **Skills:** `nativescript-edge` (the workflow) and 23 `ns-*` skills on NativeScript runtime code: CSS, layout, bindings, animations, lists, native APIs.

## Your project's keys

`startProject` returns an IDE link that holds the project's write key. Keep it to yourself: open it once in your browser, and paste it into a later conversation to carry on. To share a project, share its link without `#key=…`; it opens read-only.

## What it sends, and what it runs

The plugin connects to one server, `https://preview.nativescript.org/p/mcp`, run by NativeScript on Cloudflare.

- **Sent to it:** what Claude passes to the tools. That is the content of files it writes to your project, the project's id and write key, and your search words for starter apps.
- **Returned from it:** your project's files, and screenshots, view trees and logs from the phone or computer you paired with the project. `projectGuide` returns a reference on how the project's code is written. The plugin's skill carries those rules itself, for phone and desktop projects.
- **Kept there:** your project, so your devices can load it. Anyone with the project's link can read its files. Free projects are deleted after 30 days with no edit, no open IDE and no connected device.
- **Run on your computer:** nothing. The plugin has no hooks, scripts or local servers, and it installs no packages. Desktop projects need a separate command-line tool; Claude shows you its command, and you decide whether to run it.

Privacy policy: https://privacy-policy.openjsf.org

## License

MIT
