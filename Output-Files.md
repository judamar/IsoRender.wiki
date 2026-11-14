# Output Files

## Where

By default PNGs go to **`<game directory>/isorender/`** (with a launcher such as Prism, the `minecraft` folder of the instance). The folder is created automatically. Change it with `outputFolder` in the [[Configuration]].

The debug commands (`test`, `test-multi`) write to `<game directory>/isorender-test/` instead and ignore `outputFolder`; `stress` writes no files.

## File names

| Type | Name | Example |
|---|---|---|
| Structure | `structure_<yyyyMMdd-HHmmss>_<x1,y1,z1>_<x2,y2,z2>.png` | `structure_20261114-152831_-4,4,-4_-2,4,1.png` |
| Item | `item_<yyyyMMdd-HHmmss>_<id>_<meta>.png` | `item_20261114-120000_minecraft-diamond_sword_0.png` |
| `test` | `test-<size>-<milliseconds>.png` | `test-512-1763130000000.png` |
| `test-multi` | `multi-<stamp>-<i>of<n>-rot<degrees>.png` | `multi-1763130000000-2of4-rot90.png` |

- `<yyyyMMdd-HHmmss>` is the local date and time of the render.
- The structure coordinates are the minimum corner and the maximum corner of the region (with the Y cut applied, if any). Negative numbers keep their "-".
- In the item name, any character of the id other than letters, digits, `_` and `-` (such as the `:`) becomes `-`.
- **Nothing is overwritten.** If the name already exists (two renders in the same second), `_2`, `_3`... is appended before `.png`.

## File format

- 32-bit RGBA PNG, **square**: N × N, with N from 512 to 4096.
- Alpha is 0 outside the silhouette and partial on glass, water and smoothed edges. If your image viewer shows a black or white background, it does not display transparency: open the PNG in an editor or over another background.
- Edges are smoothed by rendering internally at twice the size and downsampling, without color halos. If the GPU or the memory cannot do that, the chat warns and the image is drawn without smoothing.
- If the file cannot be written, no half-written PNG is left behind.

## The chat message

When a render finishes, the chat shows the result with the path, underlined and clickable (it opens the image with your default program):

```
[IsoRender] Render saved (1024x1024 px, 1530 blocks): <path>/structure_...png [2340 ms]
[IsoRender] Item render saved (512x512 px): <path>/item_...png [180 ms]
```

After a render with entities, extra lines tell how many were drawn (for example `3 decorative entities drawn`, `2 block entities drawn`), and warnings list anything that was skipped. See [[Troubleshooting]].
