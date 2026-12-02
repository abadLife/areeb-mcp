---
name: areeb-pull
description: >
  Bring the copy writers synced in Areeb into the code: write the latest language files (en.json,
  ar.json…) into the repo. Use when the user says "areeb pull", "update the copy", "get the latest
  copy from Areeb", "bring the latest Areeb phrases", "sync translations", or invokes /areeb-pull.
---

Bring the synced copy from Areeb into this repo.

## Steps

1. `get_status`, with the `projectId` from the repo's `areeb.json` if it has one. Tell the
   developer in one line which Areeb project this is ("Areeb: Workspace › Project"). No
   `areeb.json`: ask which project once and save `{ "projectId": "<id>" }` in `areeb.json` at the
   repo root.
2. `get_guide` with topic `"pull"`, and follow it.

Never write copy into the language files by hand: the words come from Areeb.

If Areeb's tools aren't available, ask the developer to sign in to Areeb in their AI's plugin or
MCP settings.
