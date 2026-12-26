# Plan for the first version of Whiteboard

Nothing below is implemented yet. The plan targets plugin API 1, so it uses only
what the [plugin SDK](https://github.com/denote-io/denote-plugin-sdk) offers
today: commands without arguments, a plain-text sidebar view, note events that
carry a path without content, reads and writes of existing notes while a command
runs, HTTPS requests to declared hosts, and declared executables.

"Current note" means the note opened or edited last, tracked as in
[denote-templates](https://github.com/denote-io/denote-templates/blob/main/src/currentNote.ts).
Command titles read `Whiteboard: <action>`, and results go to the sidebar view.
Whatever turns out to be impossible is dropped and listed in the README with the
host capability it needs. Tests use invented data.

## Specification

Read "Sandboxed diagram renderer" in [`docs/plugins.md`](https://github.com/denote-io/denote/blob/main/docs/plugins.md) and
the working example [denote-math](https://github.com/denote-io/denote-math) (manifest, `src/index.ts`,
`src/renderer.ts`, tests). Find what the host SVG sanitizer keeps (search the
Denote source for the diagram sanitizer) before choosing elements; if text
elements are removed, stop and reconsider instead of drawing glyphs.

Fenced code languages:
- `mindmap`: indented outline (2 spaces or a tab per level, optional bullets,
  first line is the root, several roots get an invisible parent). Tidy tree
  to the right: subtree heights bottom-up, 28 px rows, 40 px between levels,
  rounded rectangles sized from an estimated text width (0.55 em per character
  at 14 px, wrap at 28 characters, at most 3 lines), cubic connectors, one
  colour per first-level branch from a fixed palette of 8 that reads on light
  and dark backgrounds, `currentColor` for text. Optional first line
  `direction: right|both`.
- `canvas` and `jsoncanvas`: JSON Canvas 1.0 (`nodes`: `id`, `type` text,
  file, link, group, `x`, `y`, `width`, `height`, `text`, `file`, `url`,
  `label`, `color` "1" to "6" or hex; `edges`: `fromNode`, `toNode`,
  `fromSide`, `toSide`, `toEnd`, `label`, `color`). Groups first, then nodes
  with wrapped plain text, then edges from side midpoints with arrowheads and
  labels; viewBox fitted with 24 px padding. Invalid JSON or fields give an
  error with the reason and the node id.
Limits: 500 nodes, 1,000 edges, deterministic output. Test the layout as pure
functions: positions, sizes, no overlap between sibling subtrees, viewBox,
escaping of `<`, `&`, and quotes.
Permissions: diagram-renderer only.
Not yet possible: an interactive whiteboard (drag, draw, connect, pan, zoom,
freehand), opening `.canvas` files as boards, editing by clicking a node.
