# Menu Reference

Open the menu with **K** or `/isorender menu`. It opens only when no other screen is open, does not pause the game, and closes with **Esc** or the **Close** button (the K key does not close it). If K is taken by another function, rebind "Open IsoRender menu" (category "IsoRender") in Options > Controls.

```
              IsoRender
   Region: 10 × 6 × 5 blocks           (green if the selection is complete; orange if something is missing)
 [ Rotation: 45° .......... ] [ 45 ]     +----------------------+
 [ Elevation: 35.3° ....... ] [35.3]     |                      |
 [ Zoom: 100% ............. ] [ 100 ]    |       PREVIEW        |
 [ Offset X: 0% ........... ] [  0  ]    |                      |
 [ Offset Y: 0% ........... ] [  0  ]    |                      |
 [ Background: Checkerboard ][ View: Isometric ]                 |
 [ Resolution: 512 px ..... ] [ 512 ]    +----------------------+
 [Isometric][Front][Top]                       [   Render   ]
 Cut Y (empty = no cut)   [     ]              [   Close    ]
 Valid range: 64..69
 [Reset]  (error message in red)
```

The status line at the top shows `Region: W × H × D blocks`, `Selection not set (use /isorender pos1 and pos2)` or `Point N is missing (use /isorender posN)`.

## Camera

Each setting has a slider (drag with the mouse; it moves in whole steps) and a numeric field (accepts decimals).

| Setting | Range | Default | Effect |
|---|---|---|---|
| Rotation | 0 to 359° | 45° | Turns the camera around the structure. |
| Elevation | 5 to 90° | 35.264° | 5° is almost level, 90° is straight down. |
| Zoom | 25 to 400% | 100% | At 100% the whole structure fits with a 5% margin. |
| Offset X | -100 to 100% | 0% | Moves the structure right (+) or left (-). |
| Offset Y | -100 to 100% | 0% | Moves the structure up (+) or down (-). |

The structure is framed automatically (centered, with a margin) for any rotation and elevation; zoom and offset apply on top. The offset is a percentage of the image half-width.

**Typing a value:** click the field, type a number (point or comma), and confirm with **Enter**, with **Esc** (closes only the field) or by clicking elsewhere. Out-of-range values are clamped. If the text is not a number, the field returns to its previous value and a red message appears next to **Reset**, for example `Rotation is not a valid number: "abc".`

## Presets

Set rotation and elevation at once; zoom, offset and view are kept.

| Preset | Rotation | Elevation |
|---|---|---|
| Isometric | 45° | 35.264° |
| Front | 0° | 5° (the minimum allowed) |
| Top | 0° | 90° |

## View

The **View** button toggles between:

- **Isometric** (default): orthographic projection, no distance distortion.
- **Perspective**: fixed 30° field of view; nearby parts look larger. Zoom and offset move the image window; the camera does not get closer.

It affects both the preview and the PNG. If the label does not fit it is shortened (`View: Persp.` / `View: Iso.`).

## Background (preview only)

The **Background** button cycles through Checkerboard, White, Gray, Black and Chroma green. The checkerboard reveals the transparent areas. It **only changes the preview**: the exported PNG is always transparent. The choice is saved.

## Resolution

The **Resolution** button cycles through 512, 1024, 2048 and 4096 px. The field accepts any integer from **512 to 4096**; an empty field means 512. The image is always square.

- Out of range: `Resolution out of range: N px. Must be between 512 and 4096 px.`
- Not an integer: `Invalid resolution: "abc". Use an integer between 512 and 4096 px.`

In both cases the previous value is kept.

## Cut Y

Type an **absolute Y** (as shown in F3) to draw only blocks with Y less than or equal to it, which lets you see the interior. Preview and PNG both show the cut, and the framing adjusts to what remains.

- Empty = no cut. "Valid range: y1..y2" shows the heights of your region.
- A value below y1, or equal to or above y2, is **ignored without a message** and everything is drawn.
- A non-integer gives `Invalid cut Y: "abc". Enter an integer or leave it empty.` and keeps the previous value.
- The PNG name uses the cut box (y2 = the cut).
- The cut is **not saved** and **Reset does not clear it**; it stays while the game is open.

## Reset

Returns the camera to its defaults: rotation 45°, elevation 35.264°, zoom 100%, offset 0 and Isometric view. It does **not** change the background, the resolution or the Y cut.

## Render and Close

- **Render** is greyed out until the selection is complete. It closes the menu and renders with the current camera, resolution and Y cut (so it cannot be pressed twice).
- **Close** closes the menu. When the menu closes, camera, view, resolution and background are saved to `isorender.properties` if they changed.

## The preview

The box on the right updates live. Instead of the image it can show:

| Text | Meaning |
|---|---|
| `Selection not set (use /isorender pos1 and pos2)` / `Point N is missing (use /isorender posN)` | Incomplete selection. |
| A validation message | Region too large, chunks not loaded or only air. |
| `Preparing preview…` | The region is being read. |
| `A render is in progress; the preview is waiting.` | A real render is running. |
| An error message | The preview failed (for example, out of memory); the menu stays open. |
| `Window too small for the preview` | No room for the box in a very small window. |

**Simplified mode:** for regions of more than 32 × 32 × 32 blocks of volume (after the Y cut), the preview uses a smaller internal image (up to 256 px instead of 512), re-sorts transparent faces at most every 0.3 s, and **does not draw entities**. The note `Simplified view (large region)` appears under the box. The final PNG is always full quality, with entities.

The preview is an approximation: the final PNG uses supersampling for smooth edges.
