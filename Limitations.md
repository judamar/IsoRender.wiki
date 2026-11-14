# Limitations

What IsoRender 1.0.0 does not do, or does with caveats.

## Scope

- **Client-side, loaded chunks only.** Only the chunks your client has loaded are captured. On a server, the render distance limits what you can capture. It was tested in single-player.
- **Regions up to 64 × 64 × 64 blocks.** Larger regions are outside version 1. `maxSize` can lower this limit but never raise it.
- **Square image, transparent background.** There is no opaque background, no cropping to the silhouette, no animation or GIF. The preview background option does not affect the PNG.
- **No batch rendering** and no atlas or sprite-sheet output.

## What is drawn

- **Blocks:** vanilla blocks are guaranteed. Blocks from other mods are best-effort: they may be missing or look wrong, and a block that fails is skipped and reported.
- **Entities:** only block entities (chests, beds, signs, heads, banners and similar) and **item frames, paintings and armor stands**. Mobs, animals, players (including you), dropped items and leads are never drawn.
- The special rendering of beacons, structure blocks, mob spawners and moving pistons is skipped.
- **A region with only an armor stand or an item frame and no block is rejected** as "only air", because validation looks at blocks, not entities. An armor stand counts when the block at its position is inside the region; a frame or painting counts when its anchor block is.
- **Fixed lighting:** the render uses full brightness, so the image is the same by day, at night or in a cave. Soft ambient occlusion is always on, and leaves are always drawn with Fancy graphics quality.
- Faces on the edge of the region are drawn. Fence and pane connections toward blocks outside the region are cut.

## Commands and menu

- `/isorender` is case-sensitive (lowercase only) and has no Tab completion.
- `/isorender render` takes no arguments; change the resolution in the menu or in the configuration.
- An **empty resolution field means 512**.
- The **Y cut** only supports a maximum Y (no minimum Y). A cut outside the region is **ignored without a warning**. It is not saved and **Reset does not clear it**.
- The preview is **simplified** (lower quality, no entities) for regions of more than 32,768 blocks of volume. The final PNG is always full quality.
- The configuration file is **rewritten in full** when the menu closes, and editing it while the game is open has no effect.
- The debug commands (`test`, `test-multi`, `stress`) write to `isorender-test/` and ignore `outputFolder`.

## Performance and memory

- **One operation at a time:** renders, tests and stress runs share a lock; a second request is rejected with a message.
- **The game pauses briefly while rendering,** because the render runs on the drawing thread. A 32³ region at 2048 px should take a few seconds.
- **Supersampling:** edge smoothing renders internally at twice the side. At 4096 px that needs an 8192 px texture and about 0.5 GB of video memory. If it does not fit, the chat warns and the image is drawn without smoothing.
- **Video memory** is only checked in advance on NVIDIA GPUs (NVX_gpu_memory_info). On other GPUs a failure is detected when the framebuffer is created, and reported with a message.

## Compatibility

Tested on a vanilla 1.12.2 client with a clean LiteLoader 1.12.2 and no other mods. Compatibility with other mods or with Forge is not guaranteed. The mod is read-only and never modifies the world.

See [[Troubleshooting]] for messages and workarounds.
