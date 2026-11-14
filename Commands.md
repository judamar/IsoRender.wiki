# Commands

All commands start with `/isorender`, in **lowercase**. They are handled by your client (they never reach the server) and have **no Tab completion**. A command line that starts with `/ISORENDER` is not recognized by the mod and the server treats it as an unknown command.

An unknown subcommand, or extra arguments where none are accepted, prints the usage line:

```
[IsoRender] Usage: /isorender pos1 | pos2 | clear | menu | render | test [size 512-4096] [rotation 0-359] [elevation 5-90] [zoom 25-400] [view iso|persp] | test-multi [n 2-8] | stress [n 1-50] | item [id] [meta]
```

| Command | What it does |
|---|---|
| `/isorender pos1` | Set point 1 on the aimed block. |
| `/isorender pos2` | Set point 2 on the aimed block. |
| `/isorender clear` | Clear both points. |
| `/isorender menu` | Open the menu (same as the **K** key). |
| `/isorender render` | Render the region with the menu's camera, resolution and Y cut. |
| `/isorender item [id] [meta]` | Render a single item or block. |
| `/isorender test`, `test-multi`, `stress` | Debug commands. |

## Selection: `pos1`, `pos2`, `clear`

- **Aimed block:** if your crosshair is on a block (within normal interaction reach), that block is used (`[targeted block]`).
- **Not aiming at a block:** the block right under your feet is used, and the chat says `[you are not looking at a block; using the block you are standing on]`.
- Repeating `pos1` or `pos2` replaces the previous point.
- The region is the box that contains both points, **inclusive**. Two equal points give a 1 × 1 × 1 region.
- `clear` answers `Selection cleared.` or `There was no selection to clear.`
- While at least one point exists, a yellow outline of the box is drawn in the world (also visible through blocks, fainter).

Before rendering, the mod checks that both points are set, that no axis exceeds the maximum size (64, or lower if you set `maxSize`), that every chunk of the region is loaded, and that the region is not only air. Failures are explained in [[Troubleshooting]].

## `/isorender menu`

Opens the menu; same as the **K** key. See [[Menu Reference\|Menu-Reference]].

## `/isorender render`

Renders the selected region using the **current camera, resolution and Y cut of the menu** (the ones you last set, which are also what the configuration file stores, except the Y cut). It takes no arguments: to change the resolution use the menu or the [[Configuration]].

## `/isorender item [id] [meta]`

Renders one item or block as it looks in the inventory. It needs no selection and no menu. The background is transparent and the size is the menu's **resolution**; the menu's rotation, elevation, zoom and view are ignored, and there is no Y cut.

| Example | Result |
|---|---|
| `/isorender item` | The item in your main hand; if empty, the one in your off hand. If both are empty: `You are not holding any item.` |
| `/isorender item minecraft:diamond_sword` | That item. The `minecraft:` prefix is optional (`stone` also works). |
| `/isorender item minecraft:wool 14` | Red wool: the second argument is the metadata (integer from 0 to 32767). |
| `/isorender item minecraft:stained_glass 3` | Stained glass, translucent. |

Errors (no file is created in any of them):

| Message | Cause |
|---|---|
| `Unknown item or block "x".` | The id does not exist. |
| `The block "water" has no item form and cannot be rendered.` | A block that has no item. |
| `Invalid metadata: "x". Use an integer between 0 and 32767.` | The metadata is not an integer. |
| `Metadata out of range: 40000. Must be between 0 and 32767.` | The metadata is out of range. |
| `Too many arguments. Usage: /isorender item [id] [meta]` | More than two arguments. |

The item in your hand is never modified (a copy is rendered). Files are named `item_<yyyyMMdd-HHmmss>_<id>_<meta>.png` (see [[Output Files\|Output-Files]]).

## Debug commands

Development tools. They use the current selection, do not go through the menu, and **write to `<game directory>/isorender-test/`, ignoring the configured output folder**.

| Command | Arguments (in this order) | Default | What it does |
|---|---|---|---|
| `/isorender test` | `[size 512-4096] [rotation 0-359] [elevation 5-90] [zoom 25-400] [view iso\|persp]` | 512, 45, 35.264, 100, iso | One PNG, `test-<size>-<milliseconds>.png`. No offset and no Y cut. |
| `/isorender test-multi` | `[n 2-8]` | 4 | `n` PNGs of 512 px with the rotation spread over 360°, `multi-<stamp>-<i>of<n>-rot<degrees>.png`. Reports the geometry build time and the average draw time. |
| `/isorender stress` | `[n 1-50]` | 30 | `n` renders of 512 px, one per frame, saving no files. At the end reports the average time, the JVM memory change and OpenGL errors. |

```
/isorender test                         512 px, default camera
/isorender test 2048 90 35 100 persp    2048 px, rotation 90, elevation 35, zoom 100, perspective
/isorender test-multi 6
/isorender stress 10
```

The view is the **fifth** argument: `/isorender test 1024 persp` is not valid, because "persp" would be read as the rotation. Wrong arguments give a chat message such as `Rotation is not a valid number: "persp".` or `Invalid view: "x". Use iso or persp.`, and no file is created.

Only one render, test or stress run can be active at a time. A second request answers `A render is already running or pending; wait for it to finish.`
