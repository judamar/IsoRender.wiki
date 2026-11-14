# Configuration

The mod stores its settings in **`<game directory>/liteconfig/common/isorender.properties`**. The file is created automatically the first time you start the game with the mod. The exact path is logged at startup (a line `Configuration at <path>` in `logs/latest.log`).

It is a plain text file in `.properties` format (UTF-8), with one `key=value` per line. Key names are case-sensitive.

> **Edit it with the game closed.** The mod reads the file at startup and rewrites it completely when you close the menu (only if something changed). Changes made while the game is open are lost.

## Keys

| Key | Values | Default | Example | Effect |
|---|---|---|---|---|
| `outputFolder` | folder path | empty | `outputFolder=renders` | Empty = `<game>/isorender`. A relative path is taken from the game directory; an absolute path is used as is. |
| `resolution` | integer 512 to 4096 | `512` | `resolution=2048` | Side of the square image, in pixels. |
| `rotation` | 0 to 359 | `45.0` | `rotation=90.0` | Camera rotation, in degrees. |
| `elevation` | 5 to 90 | `35.264` | `elevation=30.0` | Camera elevation, in degrees. |
| `zoom` | 25 to 400 | `100.0` | `zoom=150.0` | Zoom, in %. |
| `offsetX` | -100 to 100 | `0.0` | `offsetX=10.0` | Horizontal offset, in %. |
| `offsetY` | -100 to 100 | `0.0` | `offsetY=-5.0` | Vertical offset, in %. |
| `view` | `iso` or `persp` | `iso` | `view=persp` | Isometric or perspective. |
| `background` | `CHECKERBOARD`, `WHITE`, `GRAY`, `BLACK`, `GREEN` | `CHECKERBOARD` | `background=GREEN` | Background of the menu preview. It does not affect the PNG (always transparent). |
| `maxSize` | integer 1 to 64 | `64` | `maxSize=32` | Maximum region size per axis. It can only be lowered: the limit of 64 cannot be raised. |

Example:

```
outputFolder=
resolution=1024
rotation=45.0
elevation=35.264
zoom=100.0
offsetX=0.0
offsetY=0.0
view=iso
background=CHECKERBOARD
maxSize=64
```

The order of the keys in a file written by the mod may differ from this example.

## What the menu saves

When the menu closes, the mod saves the camera (rotation, elevation, zoom, offsets), the view, the resolution and the background, and restores them the next time, even after restarting the game. `outputFolder` and `maxSize` are only changed by hand and are preserved. The **Cut Y** value is not saved.

## Rules

- Decimals may be written with a point or a comma when reading; the mod always writes a point.
- A missing key, or a blank value, uses the default silently.
- **Invalid value** (text where a number goes, out of range, a `view` that is not `iso` or `persp`, an unknown `background`): only that key goes back to its default, and the rest of the file is kept. The reason is written to the game log, not to the chat, in a line like:
  `Configuration: "zoom=500" is not valid (Zoom out of range: 500.0%. Must be between 25.0% and 400.0%.); using the default value.`
  Note that `resolution=1024.0` is invalid: it must be an integer.
- `view` and `background` are read without regard to case (`PERSP`, `green` work).
- **Corrupt file** (invalid UTF-8, malformed `\u` sequence): all defaults are used and a line is written to the log.
- **Missing file:** it is created with the defaults. If it cannot be created or saved (for example, no permission), the game continues and the reason is logged.
- Unknown keys are ignored and disappear the next time the mod saves the file.
- The format is `java.util.Properties`: on Windows write paths with forward slashes (`C:/Renders`) or doubled backslashes (`C\:\\Renders`).

If a setting seems to be ignored, look in `logs/latest.log` for lines starting with `Configuration:`.

See also: [[Menu Reference\|Menu-Reference]], [[Output Files\|Output-Files]].
