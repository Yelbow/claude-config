---
name: Paper MCP tools reference
description: How to use the Paper MCP server tools to read and write designs on the Paper canvas
type: reference
---

## Key workflow

1. Call `get_basic_info` first to get page ID, root node ID, and artboard list.
2. Use `write_html` with `mode: "insert-children"` and `targetNodeId` to add elements.
   - To add to the canvas root (not inside an artboard), use the `root_node_<pageId>` ID.
   - To add inside an artboard, use the artboard's node ID.
3. Circles: `border-radius: 50%` on a fixed-width/height div renders as a circle.
4. After 2–3 changes, call `get_screenshot` on the relevant node to review the result.

## write_html rules

- Use inline styles only (`style="..."`).
- `display: flex` is the primary layout mode.
- All Google Fonts are available by family name.
- `border-radius: 50%` creates circles.
- Write incrementally — one visual group per call, not everything at once.
- To reuse existing nodes, use `<x-paper-clone node-id="..." />`.

## Node IDs

- Root node ID format: `root_node_<pageId>`
- Artboard IDs are short strings like `"77-0"`, `"12-0"`, etc.
- `write_html` returns `createdNodes` with the new node IDs.
