# IsoRender

IsoRender is a client-side mod for **Minecraft 1.12.2** (loaded with **LiteLoader**) that turns a region of your world into an isometric PNG render with a transparent background.

![Example render](https://raw.githubusercontent.com/judamar/IsoRender/main/docs/images/example-isometric.png)

You mark two corners of a build, open a menu with a live preview, adjust the camera (rotation, elevation, zoom, offset, isometric or perspective view, resolution) and press **Render**. The mod saves a square PNG, 512 to 4096 px, with real transparency and smoothed edges.

- Client-side only and read-only: it never modifies blocks or entities in your world.
- A failure in selection, render or menu is reported in the chat and does not close the game.
- Version **1.0.0**, MIT license. Requires LiteLoader 1.12.2; Forge is not used.

## Where to start

| I want to... | Read |
|---|---|
| Install the mod | [[Installation]] |
| Make my first render in two minutes | [[Quick Start\|Quick-Start]] |
| Look up a command | [[Commands]] |
| Understand every control of the menu | [[Menu Reference\|Menu-Reference]] |
| Change the defaults or the output folder | [[Configuration]] |
| Know where the PNG goes and how it is named | [[Output Files\|Output-Files]] |
| Fix a problem or understand a chat message | [[Troubleshooting]] |
| See what the mod cannot do | [[Limitations]] |
| Understand how it works inside | [[Technical Overview\|Technical-Overview]] |
| Build it from source | [[Building from Source\|Building-from-Source]] |

## Features at a glance

- Two-point selection with commands (`/isorender pos1`, `/isorender pos2`) and a yellow in-world outline.
- Interactive menu (key **K**) with a live preview, presets (Isometric / Front / Top), preview background and a height cut (**Cut Y**).
- Isometric view by default (rotation 45°, elevation 35.264°) and an optional perspective view.
- Blocks with their real state and biome tint, block entities (chests, beds, signs, heads, banners...), item frames, paintings and armor stands.
- `/isorender item` renders a single item or block as it looks in the inventory.
- Settings are remembered; files are never overwritten.

Source code, releases and issues: [github.com/judamar/IsoRender](https://github.com/judamar/IsoRender).
