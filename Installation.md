# Installation

## Requirements

| You need | Detail |
|---|---|
| Minecraft | Java Edition **1.12.2** (client) |
| LiteLoader | **LiteLoader 1.12.2** installed in that profile. **Forge is not used.** |
| Graphics | A GPU with OpenGL and framebuffer support (any machine that runs 1.12.2). For 4096 px with smoothed edges the GPU needs a maximum texture size of 8192 px; otherwise the image is still produced, without edge smoothing. |

IsoRender is **client-side only**. Nothing is installed on a server, and the `/isorender` commands are handled by your client and never sent to the server. It was tested in single-player; on a server it can only see the chunks your client has loaded.

## Steps

1. Install LiteLoader 1.12.2 in your Minecraft 1.12.2 profile, following LiteLoader's own instructions ([liteloader.com](https://www.liteloader.com/)).
2. Download `mod-isorender-1.0.0-mc1.12.2.litemod` from the [Releases](https://github.com/judamar/IsoRender/releases) page.
3. Copy the file, **without unzipping it**, into the `mods` folder of your game: `<game directory>/mods/`. With a launcher such as Prism, that is the `minecraft` folder of the instance.
4. Start the game with the LiteLoader profile. LiteLoader's mod list should show "IsoRender 1.0.0".
5. Enter a world. The chat shows `[IsoRender] Mod loaded (v1.0.0).` every time you enter a world.

If the greeting does not appear, see [[Troubleshooting]].

## Files the mod creates

| Path | What |
|---|---|
| `<game directory>/liteconfig/common/isorender.properties` | Configuration, created on first start. See [[Configuration]]. |
| `<game directory>/isorender/` | Output folder for the PNGs, created when needed. See [[Output Files\|Output-Files]]. |
| `<game directory>/isorender-test/` | Only if you use the debug commands. |

## Uninstalling

Delete the `.litemod` from `mods/`. You can also delete `liteconfig/common/isorender.properties` and the `isorender` folder if you do not want to keep your settings and renders.

Next: [[Quick Start\|Quick-Start]].
