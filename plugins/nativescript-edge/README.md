# NativeScript Edge

Build and change NativeScript apps that run live on your phone or computer. Start a sample or a chapter of The Twelve Days of NativeScript, open it on your phone in the free NativeScript Preview app (App Store and Google Play), and ask Claude for changes. Claude checks each change in a screenshot of your phone.

## Install

In Claude Code:

```
/plugin install nativescript-edge --marketplace NativeScript/edge-agents
```

## What it adds

- **The `nativescript-edge` MCP server** at `https://preview.nativescript.org/p/mcp`, with no account or sign-in. Its tools:
  - `campaign`, `listSamples`: what you can start.
  - `startProject`, `openProject`: start your own copy of a sample or template, or carry on with one from its IDE link.
  - `projectGuide`, `listFiles`, `readFile`, `writeFile`, `deleteFile`, `projectInfo`: read and change the project.
  - `screenshot`, `viewTree`, `readDeviceLogs`, `runOnDevice`, `restartApp`: check the app on your paired phone or computer.
- **Prompts:** `play-today`, `play-chapter`, `try-sample`.
- **Skills:** `nativescript-edge` (the workflow) and 23 `ns-*` skills on NativeScript runtime code: CSS, layout, bindings, animations, lists, native APIs.

## Your project's keys

`startProject` returns an IDE link that holds the project's write key. Keep it to yourself: open it once in your browser, and paste it into a later conversation to carry on. To share a project, share its link without `#key=…`; it opens read-only.

## Privacy

https://privacy-policy.openjsf.org

## License

MIT
