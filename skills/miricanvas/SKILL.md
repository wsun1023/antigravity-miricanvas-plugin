---
name: miricanvas
description: >-
  Create, edit, search, and manage designs in MiriCanvas (미리캔버스) such as
  presentations, card news, posters, banners, and thumbnails via the official
  MiriCanvas MCP server, with browser fallback for fine-grained canvas editing.
  Use when the user mentions MiriCanvas, 미리캔버스, or asks to generate or
  manage designs in their MiriCanvas workspace.
---

# MiriCanvas

Use this skill to work with **MiriCanvas (미리캔버스)** through the bundled
`miricanvas_mcp` MCP server (`https://mcp.miricanvas.com/mcp`).

## Workflow

1. **Check available MCP tools**
   - Look at the `miricanvas_mcp` MCP server tools listed in your session context.
   - If the tools are lazy-loaded, read the relevant tool schema file under
     `<appDataDir>/mcp/miricanvas_mcp/<toolName>.json` before calling `call_mcp_tool`.
   - If `miricanvas_mcp` tools are missing or return an authentication error,
     instruct the user to sign in / authorize their MiriCanvas account and
     select a target workspace from the plugin page
     `[MiriCanvas](customization://miricanvas)` or **Additional Options (...) >
     MCP Servers**.

2. **Prepare design inputs before generating**
   - When creating a new design (presentation, card news, poster, thumbnail,
     banner), make sure the following are clear — infer sensible defaults when
     the user gave enough context, or ask briefly if ambiguous:
     - **Format / purpose**: e.g., 16:9 presentation, 1:1 / 4:5 Instagram card
       news, vertical poster, YouTube thumbnail.
     - **Page / slide structure**: outline the title and concise copy for each
       page so the generated draft is clean and readable.
     - **Style & tone**: brand mood, color direction, target audience, and
       language (default to the user's language).

3. **Execute via MCP and return links**
   - Call the appropriate `miricanvas` MCP tool to generate, inspect, or update
     the design in the user's workspace.
   - Present the resulting MiriCanvas design link(s) clearly so the user can
     open and review them right away.

4. **Browser fallback for fine-grained canvas edits**
   - If the user asks for pixel-level layout adjustments, custom font/element
     tweaks, or export actions that are not exposed by the MCP server, open the
     MiriCanvas web editor (`https://www.miricanvas.com`) or the returned design
     URL using the available browser tool (`ego-browser` if installed, otherwise
     the built-in browser).
