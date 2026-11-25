# Images and GIFs in the Logo Node

Fetch Studio can use a picture or an animated GIF as your terminal logo. This page explains what happens to the image from the moment you pick it to the moment it shows up in a terminal, and how to fix it when it doesn't look right.

*Applies to Fetch Studio 1.3.0 and newer (unchanged in 2.0.0).*

---

## Quick start

1. Right-click the graph, then **Add node > Logo**, and connect it to the Output node.
2. In the Logo node's properties, set **Source** to `file` and pick a PNG, JPG, GIF, WebP or BMP.
3. Set **Image width (cols)**. This is how many terminal columns wide the logo is. 40 to 60 is a good range for most terminals.
4. Leave **Image mode** on `auto` unless you have a reason to change it.
5. Press **Build**, then open a new terminal.

The live preview always shows the real image, so you can judge the result before building.

---

## The big idea

A terminal is a grid of text cells, not a canvas. Fetch Studio has two ways to put a picture into that grid:

| Approach | How it looks | Works in |
|---|---|---|
| **Graphics protocols** (kitty, iTerm2, sixel) | Real pixels. Crisp, full color, normal GIF look. | Only terminals that implement the protocol |
| **Block characters** | A picture built out of colored half and quarter blocks. Much better than it sounds, but always a little coarse. | Every terminal with truecolor |

In `auto` mode the generated script checks which protocol the terminal supports **every time a terminal opens** and uses the best one. If none is available it falls back to block characters. This is the same idea as the logo types in fastfetch.

---

## Image mode reference

| Mode | What it does |
|---|---|
| `auto` | Detects the terminal at launch. Order: kitty protocol, then iTerm2 protocol, then sixel, then blocks. |
| `kitty` | Always use the kitty graphics protocol. |
| `iterm` | Always use the iTerm2 inline image protocol. |
| `sixel` | Always use sixel. |
| `blocks` | Sharp block characters (2x2 quadrant blocks). Works everywhere. |
| `blocks-basic` | The original half-block look (1x2 per cell). Smaller output, less detail. |

Forcing a protocol skips detection. If the terminal doesn't understand it, you will see garbage or nothing, so only force a mode your terminal supports.

Classic mode (toolbar) turns graphics off and always uses block characters.

---

## How `auto` detects your terminal

Detection runs inside the generated script, not in the app, so the same build works in several different terminals.

1. If stdout is not a terminal, nothing graphical is drawn.
2. Inside **tmux** or **screen**, blocks are used (graphics escape codes don't pass through reliably).
3. **kitty protocol** is chosen when the environment says kitty, Ghostty or WezTerm: `KITTY_WINDOW_ID` is set, `TERM` is `xterm-kitty` or `xterm-ghostty`, or `TERM_PROGRAM` is `ghostty` or `WezTerm`.
4. **iTerm2 protocol** is chosen when `TERM_PROGRAM` is `iTerm.app`.
5. **Sixel** is chosen when the terminal answers a standard device-attributes query (`ESC [ c`) with sixel support (parameter `4`). The script waits at most 0.4 seconds for the answer.
6. Otherwise: block characters.

Over **SSH**, the environment variables in steps 3 and 4 are often not forwarded. If your logo falls back to blocks over SSH, force the mode that your local terminal supports.

---

## Block characters (the fallback)

### Standard (`blocks-basic`)
Each character cell holds two vertically stacked pixels using the half-block characters. Cell width and height are roughly 1:2, so those two pixels are square. That is 1 pixel across and 2 down per cell.

### Sharp (`blocks`, the default fallback)
Each cell holds a 2x2 grid of pixels using the quadrant characters (the sixteen block patterns such as `▘ ▝ ▖ ▗ ▚ ▞ ▛ ▜ ▙ ▟`). That doubles the horizontal detail. For every cell Fetch Studio:

1. Samples the 4 pixels.
2. Tries every way of splitting them into two groups, picks the split with the lowest color error, and uses the average of each group as the foreground and background color.
3. Uses a single solid block when the four pixels are nearly the same color. This keeps the generated script small.

Before this step the image is shrunk with repeated smooth halving (area-style averaging, so no jagged aliasing) and then lightly sharpened, which restores edges that shrinking softens.

### Transparency
Fully transparent pixels are left empty, so your terminal's own background shows through. Partly transparent edge pixels are blended against the Output node's **Background** color. In a cell where some pixels are transparent, only the visible part is drawn.

### GIFs in block mode
Frames are sampled evenly across the whole animation (not just the first few). The number of frames is limited so the generated script stays a reasonable size:

- up to 24 frames
- fewer frames for wide logos (a very wide logo may keep only a couple)

The animation speed is the Output node's **Animation FPS**, not the GIF's own frame delays.

---

## Graphics protocols

Graphics logos are not stored inside the script. **Build** writes the image data to files next to it, and the script just sends the right file to the terminal. This keeps the script small and fast to start.

### What gets sent

| Protocol | Data sent | Size on screen | GIFs |
|---|---|---|---|
| **kitty** | PNG, base64, in chunks of at most 4096 bytes | Exactly the logo's columns x rows (cells) | Fetch Studio re-sends frames in place (up to 36 frames) |
| **iTerm2** | PNG, base64 (for GIFs: the original file, up to 8 MB) | Exactly the logo's columns x rows (cells) | The terminal animates the original GIF itself |
| **sixel** | Palette-quantized sixel image | Measured in pixels; see below | First frame only |

### Image resolution sent to the terminal
Images are shrunk to at most **10 pixels per logo column**, capped at 900 pixels wide for still images and 480 pixels wide for animations. An image smaller than that is never enlarged. The terminal then scales it to fit the cells.

### kitty details
- Uses transmit-and-display with PNG data, placed over the logo's columns and rows.
- Replies from the terminal are turned off, so nothing leaks into your shell input.
- The cursor does not move when the image is drawn.
- Every frame reuses the same image and placement id, so each new frame replaces the previous one.

### sixel details
Sixel images have a fixed pixel size, but terminals differ in cell size. To handle this, Build creates **five versions** of the image, sized for cells **8, 10, 12, 16 and 20 pixels wide**. When a terminal opens, the script asks the terminal for its real cell size (`ESC [ 16 t`), picks the closest version, and works out how many columns and rows that version really covers. The text beside the logo is positioned from that measured size, so the text never overlaps the image even when the match isn't perfect. If the terminal doesn't answer, 10x20 pixels per cell is assumed.

Other sixel facts:
- Versions wider than 1600 pixels are skipped.
- Colors are reduced to a palette of at most 256 colors with dithering.
- Transparent pixels are left untouched, so the terminal background shows through.
- This is the slowest part of Build (a few seconds).

### Stretching
Kitty and iTerm2 images are fitted to a whole number of columns and rows, calculated by assuming a cell is twice as tall as it is wide. Real cells are usually between 1.8x and 2.2x, so the image can appear very slightly stretched. Fonts with unusual cell shapes make this more noticeable.

---

## Layout: how the text ends up next to the image

Graphics are placed on top of the terminal, so the script has to leave room for them and then write the readouts beside them:

1. Print as many blank lines as the logo is tall (or as the readouts need, whichever is more), then move back up. This scrolls the terminal if needed, so nothing is drawn off-screen.
2. Save the cursor position, draw the image at the top-left, restore the cursor.
3. Print each readout line shifted right by the logo width plus the **Logo gap**.
4. Move below the logo.

---

## Animation lifetime

Animation in graphics mode is currently used for **kitty-protocol terminals**. Block-character animation behaves as it did before.

The Output node's **Lifetime** setting controls how long the animation runs:

- `intro`: plays for the configured number of loops after launch, then settles on the first frame.
- `live`: keeps playing until you run your first command.

The animation runs in the background so your prompt appears immediately. It stops by itself as soon as the shell starts running a command, because redrawing over text that has scrolled would corrupt the screen.

---

## The live preview

The preview paints the real image over the logo area and shows the text beside it, using the same pixel data that would be sent to a kitty terminal. Animated GIFs play in the preview. The preview always shows the graphics version for `auto`, `kitty`, `iterm` and `sixel`. To see the block fallback, switch the mode to `blocks`.

---

## Where the files go

After **Build**:

| Path | Contents |
|---|---|
| `~/.local/share/fetchstudio/active/fetch.sh` | The script your shell runs |
| `~/.local/share/fetchstudio/active/gfx/` | The image data: `kitty_0`, `kitty_1`, ..., `iterm`, `six_8`, `six_10`, ... |
| `~/.local/share/fetchstudio/built/<project>.sh` | Archive copy of the script |
| `~/.local/share/fetchstudio/built/<project>.gfx/` | Image data for the archive copy |

Which files exist depends on the mode: `auto` builds all of them, a forced mode builds only its own. **Remove** deletes the script, the hooks and the `gfx` folder.

Project images you pick are copied into the project's `assets` folder and included in **Export** zips.

---

## Choosing a good image

- **Start from a large, clean source.** The app shrinks it for you, but it can't invent detail.
- **Transparent PNGs work well**, especially for logos and icons.
- **Simple shapes and strong contrast** survive block mode best. Fine text and photos look best with a graphics protocol.
- **Width in block mode:** more columns means more detail but also a wider logo. If the logo plus the readouts is wider than the terminal, lines wrap and the layout breaks. A typical terminal is 80 to 120 columns wide, so keep the logo comfortably below that minus the text width.
- **GIFs:** short, small animations work best. Very long GIFs are sampled down.

---

## Troubleshooting

**The logo looks blocky.**
Your terminal doesn't support a graphics protocol (or detection didn't recognize it). Check which terminal you use, then try forcing `kitty`, `iterm` or `sixel`. If you are in tmux or screen, graphics are not used.

**Nothing shows, or I see garbled characters.**
You forced a protocol your terminal doesn't support. Set the mode back to `auto` or `blocks` and Build again.

**It works locally but not over SSH.**
Detection relies on environment variables that SSH usually doesn't pass on. Force the mode your local terminal supports.

**The text overlaps the image.**
Most likely sixel in a terminal with an unusual cell size. Rebuild; if it persists, use `blocks` or lower the width. Also check that the terminal window is wide enough for logo plus text.

**The image looks slightly stretched.**
Expected with kitty and iTerm2 if your font's cells aren't close to twice as tall as wide. Try a different font or `sixel`.

**My GIF is a still image.**
Sixel shows the first frame only. iTerm2 hands the GIF to the terminal. Kitty-protocol terminals are animated by Fetch Studio. Block mode animates in every terminal.

**The GIF plays at the wrong speed.**
Speed comes from the Output node's **Animation FPS**, not from the GIF. Adjust it there.

**The animation stopped after I typed something.**
That's intended. See "Animation lifetime".

**A key press appeared in my prompt when the terminal opened.**
Detection asks the terminal two quick questions. A very slow terminal can answer after the script has stopped waiting. Force the mode (`kitty`, `iterm`, `sixel` or `blocks`) to skip the questions.

---

## Related feature: Image to ASCII in the ASCII Designer

The ASCII Designer tab has a separate **Image to ASCII** button. That converts a picture into editable text art that you can touch up by hand and save as a logo node. It is different from the Logo node's image modes, which keep the picture as a picture.

---

## Parameter reference (Logo node, source = file)

| Setting | Values | Default | Notes |
|---|---|---|---|
| Source | auto, tux, arch, file | auto | `file` enables the image settings |
| Image / GIF / text file | file path | none | Copied into the project's assets |
| Image width (cols) | 8 to 200 | 72 | Logo width in terminal columns |
| Image mode | auto, kitty, iterm, sixel, blocks, blocks-basic | auto | See the mode reference |

Related Output node settings: **Logo gap**, **Animation FPS**, **Lifetime**, **Intro loops**, **Background**.