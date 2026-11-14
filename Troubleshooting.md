# Troubleshooting

Every chat message from the mod starts with `[IsoRender]`. When something fails, the mod reports a short message in the chat, writes the details to the game log (`logs/latest.log`) and **does not close the game**.

## Chat messages

| Message | Cause | What to do |
|---|---|---|
| `No selection: set the points with /isorender pos1 and /isorender pos2.` | No point is set. | Set both points. |
| `Point 1 is missing: set it with /isorender pos1.` (or point 2) | Incomplete selection. In the menu, Render is greyed out. | Set the missing point. |
| `The 70 × 10 × 10 region exceeds the maximum allowed size of 64 × 64 × 64 blocks.` | An axis exceeds the maximum (64, or the `maxSize` you configured). | Shrink the region or render it in parts. |
| `Part of the region is not loaded; move closer so the chunks load.` | Part of the region is outside the render distance. | Move closer (or raise the render distance) until it loads, then repeat. |
| `The region contains only air: there are no blocks to render.` | There is no block at all. An armor stand or item frame with **no block** in the region gives this message too. | Include at least one block in the region. |
| `The region contains only air.` | The region has blocks, but none of them produced anything to draw. | Include blocks with a visible model. |
| `A render is already running or pending; wait for it to finish.` | You asked for another render before the previous one ended. | Wait a few seconds. |
| `Not enough memory: about X MB are needed and only Y MB are free. Use a smaller region or a lower resolution.` | Little free Java memory before starting. | Lower the resolution or the region; if possible give Java more RAM (`-Xmx` in your launcher). |
| `Not enough memory while exporting the render; use a smaller region or a lower resolution.` | Java ran out of memory during the render. | Same as above. The game does not close. |
| `Warning: low memory for supersampling at N px; drawing without edge smoothing.` | Warning, not an error: the PNG is produced without edge smoothing. | More RAM or a lower resolution if you want smooth edges. |
| `Warning: your GPU does not support supersampling at N px; edges will not be smoothed.` | The GPU cannot do twice the internal resolution (4096 px needs an 8192 px texture). | Use 2048 px or less for smooth edges. |
| `Warning: not enough memory for supersampling (...). Retrying without edge smoothing.` | The internal image could not be created; the mod retries without supersampling. | Same as above. |
| `Your graphics card does not support N px (maximum M px). Choose a lower resolution.` | The GPU does not support that resolution. | Lower the resolution. |
| `OpenGL error (0x…) while creating the N px framebuffer; possibly out of video memory.` / `Incomplete framebuffer (0x…) at N px; possibly out of video memory.` | Not enough video memory. | Lower the resolution. |
| `Could not save the file (...). Check permissions and disk space.` | The folder has no write permission, the disk is full, or the path cannot be created. | Point `outputFolder` to a folder you can write to and check the disk space. No partial file is left. |
| `N blocks could not be drawn and were skipped` (or `1 block could not be drawn and was skipped`) | Some blocks (usually from other mods) failed to draw. | Nothing; the rest of the image is fine. |
| `Warning: N block entities could not be drawn and were skipped` | Some chests, beds, signs... failed to draw. | Nothing; they are left out of the image. |
| `Warning: OpenGL reported an error (GL_...) during the render; it has been cleared.` | OpenGL logged an error that the mod cleared. | If it repeats or you see visual glitches, check the log. |
| `Unexpected error while exporting the render (ErrorType). Details are in the game console.` | An unforeseen failure. | The game keeps working. Look at `logs/latest.log` and report it on the issue tracker. |
| `Error drawing the selection outline; disabled until the game restarts: ...` | The in-world outline failed to draw. | Restart the game; renders are not affected. |
| `Usage: /isorender pos1 \| pos2 \| clear \| menu \| render \| test ...` | A mistyped command, or extra arguments. | See [[Commands]]. |

Messages for `/isorender item` and the debug commands are listed in [[Commands]].

## Symptoms

| Symptom | What to try |
|---|---|
| The mod does not appear / no greeting in the chat | Check that you are using the LiteLoader 1.12.2 profile (not plain vanilla), that the `.litemod` is in `<game directory>/mods/` and that the Minecraft version is 1.12.2. Look for "IsoRender" in `logs/latest.log`. |
| `/isorender ...` is sent as a chat message or gives "unknown command" | Type it in lowercase with the leading slash. If there is no greeting, the mod is not loaded. |
| The K key does not open the menu | It may be bound to another function: find "Open IsoRender menu" (category IsoRender) in Options > Controls and rebind it. The menu does not open if another screen is open (inventory, chat). Alternative: `/isorender menu`. |
| Render is greyed out | The selection is not complete; the status is shown at the top of the menu. |
| The preview says "not loaded" or "only air" | See the corresponding messages above. |
| The image has a black or white background | Your viewer does not display transparency. Open the PNG in an editor or over another background; the PNG has alpha 0 outside the silhouette. |
| Blocks or entities are missing | Read the chat: it warns about what was skipped. Blocks from mods are best-effort. The simplified preview does not draw entities, but the PNG does. Entities other than item frames, paintings and armor stands are never drawn. |
| Fences or panes at the edge look cut | Connections toward the outside of the region are cut on purpose (the outside neighbor counts as air). |
| I cannot find the PNG | The path is in the chat (clickable). By default: `<game directory>/isorender/`. The debug commands write to `isorender-test/`. |
| The menu does not remember my settings | They are saved when the menu closes. If `isorender.properties` cannot be written, the game continues and the reason is in `logs/latest.log`. The Y cut is never saved. |
| The configuration is ignored | Look in `logs/latest.log` for lines starting with `Configuration:`. Each invalid value is replaced by its default. Edit the file with the game closed. |
| A Y cut seems to have no effect | A cut below the region's lowest Y, or at or above its highest Y, is ignored without a message. The menu shows "Valid range: y1..y2". |
| Black or odd screen after a render | It should not happen: the mod restores the graphics state. If it does, note the steps and `logs/latest.log` and open an issue. |
| The game pauses while rendering 4096 px | A short pause is normal because the render runs on the drawing thread. Use 2048 px or less on a modest machine. |

When reporting a problem, include the exact chat message, your Minecraft/LiteLoader versions, the region size, the resolution and the relevant lines of `logs/latest.log`.
