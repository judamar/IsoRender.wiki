# Quick Start

## 1. Mark the region

1. Aim at one corner of the build and type `/isorender pos1`.
2. Aim at the opposite corner and type `/isorender pos2`.

The chat confirms each point and, once both are set, the size of the region:

```
[IsoRender] Point 1 set at (0, 64, 0) [targeted block].
[IsoRender] Point 2 set at (9, 69, 4) [targeted block].
[IsoRender] Region: 10 × 6 × 5 blocks.
```

- If you are not aiming at a block, the block you are standing on is used and the chat says so.
- The order of the points does not matter; the region is the box containing both, inclusive.
- A yellow outline shows the selection in the world. `/isorender clear` removes the selection.
- The maximum is 64 × 64 × 64 blocks, and every chunk of the region must be loaded (move closer if not).

## 2. Open the menu

Press **K**, or type `/isorender menu`. The menu does not pause the game; it opens only if no other screen (inventory, chat) is open.

Move the sliders, type values, or use the **Isometric / Front / Top** presets while you watch the live preview. The default camera is isometric: rotation 45°, elevation 35.264°. See [[Menu Reference\|Menu-Reference]] for every control.

## 3. Render

Press **Render**. The menu closes and, on the next frame, the mod generates the PNG and prints a message with the path:

```
[IsoRender] Render saved (512x512 px, 1530 blocks): <game directory>/isorender/structure_20261114-152831_0,64,0_9,69,4.png [2340 ms]
```

The path is underlined and clickable: it opens the image with your default program. The PNG is in `<game directory>/isorender/` and has a transparent background (if your viewer shows black or white, it simply does not display transparency). See [[Output Files\|Output-Files]].

## Without the menu

With a complete selection, `/isorender render` renders immediately using the camera, resolution and Y cut you last had in the menu. To render an item instead of a region, use `/isorender item` (see [[Commands]]).

## If something goes wrong

The chat tells you the reason (region too large, chunks not loaded, only air, not enough memory...). Every message and its fix is listed in [[Troubleshooting]].
