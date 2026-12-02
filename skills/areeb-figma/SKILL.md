---
name: areeb-figma
description: >
  Build a screen from a Figma design with Areeb's keys instead of hard-coded text. Use when the
  user shares a Figma link and asks to build or implement a screen, mentions "Areeb keys", or the
  Figma design context shows Areeb notes ("Areeb key: …", data-areeb-annotations).
---

The text on the screen belongs to the writers in Areeb. Never copy the words from Figma into the code.

## Steps

1. Read the frame with Figma's own tools first. The layout comes from Figma; don't rebuild it by
   guesswork.
2. Each text layer on a screen marked Ready for dev has an Areeb note reading `Areeb key: <key>`
   (in Figma's design context, `data-areeb-annotations`). That note is the key: use what follows
   `Areeb key: ` as written, without backslashes. Only for layers without a note, or when Figma
   isn't connected, call `get_figma_phrases` with the Figma link: it gives each text layer's key,
   its text in every language, and the exact call to write.
3. Write the call for the key (for example `t("<key>")`), never the layer's text.
4. A key not in the app's language files yet: write the call anyway, then bring the latest
   phrases in (`areeb-pull`). If it's still missing, tell the developer the writer has to Sync it
   in Areeb.
5. A text layer with no key: the designer hasn't imported that screen into Areeb yet. Say so; don't invent a key.

If Areeb's tools aren't available, ask the user to sign in to Areeb in their AI's plugin or MCP settings.
Don't fall back to hard-coded text.
