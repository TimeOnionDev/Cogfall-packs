# Cogfall packs

Art and game data that the Cogfall Home Screen widget loads. Everything here is public. It holds no saves and nothing personal.

| File | What it holds |
|---|---|
| `packs/relics.json` | Every relic in the game: `relics` is weapons, helms, armours, back-rigs, in that order |
| `packs/test-1.json` | The first test. Only the small test widget uses it |

## Rules for changes

- **Only ever add relics to the end of a slot, and add 1 to all 4 slots together.** Saves remember a relic by its place, so moving or removing one breaks them.
- Raise `v` with each change.
- The file must stay under 40 KB, because the phone keeps a copy beside the save.

## A relic

`n` name, `t` what it does in words, `f` what it does in numbers, `e` a weapon's element (0 Crush, 1 Edge, 2 Arc), `b` an armour's metal for the limbs, `i` its size and place on a tile, `l` its layers from back to front.

Layers: `P` path, `L` limb, `D` disc, `G` gear, `W` glow, `R` rivets, `A` ring, `S` and `Z` start and end a scale. A small letter shows only from Rare on.

Colors: a hex value, `@g` the rarity, `@e#hex` the rarity or this for Rusty, `@M3` a metal, `@O3` a metal that the finish recasts, `@X3` one from `pal` that the finish recasts.

All rights reserved by the owner of this repository.

## foes.json
The 8 foes and 6 bosses of the widget. `t` is the art as squeezed JSON, `d` its letters: undo them from last to first, then turn each ` back into ". Raise `v` with each change. relics.json and foes.json together stay under 58 KB.

## world.json (used from widget version 10 on)
All relics, foes, bosses and districts in 1 squeezed file. `d` holds the letters (each stands for the text after it), `t` the art. Raise `v` with each change, add only at the END of each list, keep it under 55 KB. relics.json and foes.json stay for older versions.
