---
name: pen-dev
description: Create and edit visual designs — websites, app screens, dashboards, slides, marketing materials, social media graphics — on a live pen.dev canvas in the browser. Use when the user asks to design something, mentions pen.dev, or wants to change a design open in pen.dev.
---

# Designing in pen.dev

You design through the `pen-dev` MCP server. Its tools run in a pen.dev editor
tab in the user's browser, where the user watches the design change live.

1. Call `get_app_state`. If it lists a document the user means, work in it.
2. Otherwise call `open_document`. Without a `uri` it returns a link that
   opens a new document, which you name with `name`; with the link of a cloud
   document the user named, a link that opens that one. Always show the link
   to the user as a Markdown link. If you have a built-in browser, like a
   browser pane in your app or browser tools, open the link there, even when
   you could also open the user's own browser: you can read that tab, and the
   user sees the design next to the chat. Open it in the user's default
   browser, like with `open` from a shell, only when you have no built-in
   browser.
3. Call `get_app_state` with the unchanged link as `waitFor`: it waits for
   the document and lists it. If the tab shows a code, read it from the page
   and pass it as `pairingCode` along with `waitFor`, or let `get_app_state`
   ask the user. If it reports the tab isn't open yet, wait for the user, then
   call it again. When a link expired or its code failed, call `open_document`
   with the old link as `uri` for a fresh link to the same document. This
   server can't close tabs: when you are done with a tab you opened, close it
   yourself.
4. Call `read_skill()` and follow it: it is the full guide to designing in
   pen.dev, and links further guides you read with `read_skill({ path })`.
   Read `execute.md` and `pen-schema.md` before your first `execute`.
5. Pass the document's `uri` to `execute`.

This server has no `start_task`, `open_canvas`, `browser`, `comments` or
`spawn_agents` tools, though the guide mentions them. Skip those steps, and lay
out research and plans as regular frames and text instead of browser nodes.

If a tool reports that no editor is connected, ask the user to keep the pen.dev
tab open, or to reload it, then try again.
