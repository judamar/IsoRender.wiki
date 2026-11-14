# Technical Overview

A summary for people who want to understand or extend the code. The full version is `docs/TECNICA.md` in the repository (English); the internal project documents in `docs/` (ERS, PLAN, test cases) are in Spanish. Class and method names in the code are Spanish identifiers; the commands, configuration keys, file names and in-game text are English.

## Stack

Minecraft 1.12.2, LiteLoader (no Forge), Java 8, MCP mappings `snapshot_20170624`, fixed-function OpenGL through LWJGL 2 (no modern shaders). The result is a single `.litemod` with `litemod.json` and `LICENSE`, and no bundled dependencies.

Ground rules: the world is read-only; a failure in selection, render or menu never closes the game (it is reported in the chat and the graphics state is restored); pure logic is separated from the code that touches Minecraft so it can be unit-tested with JUnit (about 150 tests).

## Packages

Root: `com.judamar.isorender`.

| Package | Responsibility |
|---|---|
| (root) `LiteModIsoRender` | Entry point: key binding, chat filter, frame hooks, orchestration. |
| `seleccion` | Selection state, command parsing (`Subcomando`), validation (`ValidacionRegion` pure, `ValidacionMundo` uses the world). |
| `configuracion` | Immutable `Configuracion`, read/write of `isorender.properties`, global access (`Ajustes`). |
| `menu` | The menu screen, own slider, the camera state it edits, presets. |
| `render` | Camera and framing, geometry cache, entities, framebuffer, PNG conversion, preview, memory estimates, GL state, chat output. |

## How it hooks into the game

LiteLoader discovers the entry class by its name prefix (`LiteMod*`). There are no client commands in LiteLoader, so `/isorender` is intercepted with an `OutboundChatFilter` (which cancels sending to the server) and the work is deferred to the next frame:

```
onTick          greeting, K key, opens the menu when no other screen is open
chat filter     parses /isorender, sets flags; pos1/pos2/clear are answered immediately
onRender        BEFORE the frame: runs the deferred render, test, stress or item work
onPostRender    draws the selection outline with the world camera
```

Rendering is deferred to `onRender` because the offscreen render needs a GL context at a controlled point of the frame. A single guard allows one render, test or stress run at a time.

## Render flow

1. **Validate** (points, maximum size, loaded chunks, not only air) and apply the Y cut.
2. **Build geometry once:** read the region (read-only) with vanilla's block renderer into four layers (solid, cutout-mipped, cutout, translucent), outside the region counted as air and light always at maximum. The three opaque layers become display lists; the raw translucent faces are kept so they can be re-sorted. Block entities and decorative entities are collected without creating or moving anything.
3. **Draw** into an offscreen framebuffer (FBO) at twice the output size when the GPU and memory allow: automatic framing by the 8 corners of the box, then opaque blocks, block entities, decorative entities and finally translucent faces sorted back to front.
4. **Read back in strips** and downsample each 2×2 block with premultiplied alpha (so edges are smooth and have no halo), then write the PNG with a unique name.
5. **Always** release the FBO and display lists and restore the exact previous GL state, even on failure.

The menu preview reuses steps 2 and 3 with its own smaller FBO, repainting only when the camera changes.

## Main decisions

| Decision | Why |
|---|---|
| No `glPushAttrib/glPopAttrib` | They desynchronize `GlStateManager`'s cache (the world turned black). The real GL state is captured with `glGet*` and restored through `GlStateManager`. |
| Re-bind the FBO after `framebufferClear()` | In 1.12.2 the clear unbinds the framebuffer. |
| Display lists instead of VBOs | It is vanilla 1.12's non-VBO path and leaves no pending GL state. |
| Geometry built once, drawing repeatable | The preview and the render share it; moving the camera does not re-read the world. |
| Premultiplied alpha end to end | No color halos and correct accumulated alpha on translucent blocks. |
| 2× supersampling instead of MSAA | Works without MSAA and with alpha; costs 4× pixels. |
| Isometric = orthographic; translucent sorting by view depth | Sorting by distance to the eye (vanilla) is wrong in orthographic mode. |
| Full light, forced smooth AO | Reproducible PNGs, independent of time of day. |
| Read-only world access | Only `getBlockState`, `getLoadedChunk` and `getEntitiesWithinAABB`; never `setBlockState` or `getTileEntity` (which could create entities). |
| Memory estimated before rendering | Rejects or reduces supersampling instead of throwing `OutOfMemoryError`. |
| Own slider | `GuiSlider` belongs to Forge, which is not used. |

## Configuration persistence

`java.util.Properties`, strict UTF-8, written through a temporary file and renamed. Each key is validated separately: an invalid value takes its default and logs a warning. See [[Configuration]].

## Tests

JUnit 4.12 covers the pure logic only (selection, validation, camera limits, file names, configuration, image conversion, memory, translucent ordering, menu parameters). Everything that touches OpenGL or the game is checked by hand in a vanilla 1.12.2 client with a clean LiteLoader.

## Extending

To add a subcommand: add it to `Subcomando` (with a test), handle it in `LiteModIsoRender.onSendChatMessage`, defer drawing to `onRender`, respect the guard, and update the usage message and the manual. To add a camera setting: `ParametrosCamara`, the menu row, the configuration key and tests. To add a drawing step: `RenderPrueba.dibujarEscena`, in the right place of the order and with the GL state set and restored inside the step. Changing the 64³ limit is a scope decision.

Build instructions: [[Building from Source\|Building-from-Source]].
