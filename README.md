# Areeb for coding agents

Build screens with the Arabic and English copy your writers wrote in [Areeb](https://areb.app), and bring their latest wording into your app's language files.

This plugin adds Areeb's MCP server (`https://areb.app/mcp`) and two skills:

- **areeb-figma**: build a screen from a Figma link with Areeb's keys, never hard-coded text.
- **areeb-pull**: write the latest language files (`en.json`, `ar.json`…) into your repo.

You need an Areeb account on the project. The first time, your browser opens Areeb: press **Allow**.

## Install

### Claude Code

```
/plugin marketplace add abadLife/areeb-mcp
/plugin install areeb@areeb
```

Then run `/mcp`, pick **areeb**, choose **Authenticate**, and press **Allow**.

### Codex

Plugins → **Add** → **Add a marketplace** → paste `https://github.com/abadLife/areeb-mcp` → install **Areeb**.

Then sign in, in **Terminal** (not in a Codex chat):

```
codex mcp login areeb
```

Press **Allow** in the browser, then start a new Codex chat. With the ChatGPT app and no `codex`
command, use `/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex mcp login areeb`.

### Cursor

[Add Areeb to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=areeb&config=eyJ1cmwiOiJodHRwczovL2FyZWIuYXBwL21jcCJ9), then in **Settings → Tools & MCPs** press **Connect** beside areeb and press **Allow**.

### Gemini CLI

```
gemini extensions install https://github.com/abadLife/areeb-mcp
```

### Any other AI

Add a remote MCP server with this address: `https://areb.app/mcp`

## Try it

With Figma's MCP connected too, copy a frame's link in Figma and ask:

> Build this screen with the Areeb keys: *(Figma link)*

Then:

> Bring the latest Areeb phrases into the code.

## Help

[areb.app/developers](https://areb.app/developers)
