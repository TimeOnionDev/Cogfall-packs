# Cogfall packs

Art and game data that the Cogfall Home Screen widget loads. Everything here is public. It holds no saves and nothing personal.

| File | What it holds |
|---|---|
| `packs/test-1.json` | The first test: 1 relic, the Anchor Maul |

A relic is a list of layers, drawn from back to front, with its grip at 0,0 and pointing up:

- `["P", path, fill, line, width]` a shape, as an SVG path
- `["D", x, y, r, metal]` a disc
- `["W", x, y, r, color, strength]` a glow
- `["R", [[x, y], ...]]` rivets

A fill is a color, or `[metal, x0, y0, x1, y1]`. Metals: `m` the relic's own (its finish recasts it), `b` brass, `c` copper, `s` steel.

All rights reserved by the owner of this repository.
