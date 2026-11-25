[← Home](Home) · [Controls](Controls) · [Security](Security)

# Node Reference

Every node is a box you add with **right-click ▸ Add node** and connect to the **Output** node. This page explains what each one
shows in the terminal.

**Rules that apply to every node**

* **Connection:** only nodes connected to Output appear. An unconnected node is ignored (handy as a parking spot).
* **Order:** vertical position on the canvas sets the line order, top to bottom (same height: left to right). The Logo is the exception: it always sits in the left column.
* **Classic mode:** hides gradients, animation, Meter bars and Dividers, and ignores them at build time.
* **Terminal colors:** colors you pick are drawn as exact colors. Only the Color bar uses your terminal's own palette.

A typical result (advanced preset):

```
    .--.        root@vm
   |o_o |       ───────
   |:_/ |       ◆ OS: Ubuntu 24.04 LTS x86_64
  //   \ \      ◆ Kernel: 6.8.0
 (|     | )     ◆ Memory: 245MiB / 3991MiB
/'\_   _/`\
\___)=(___/     ████████████████   <- color bar
```

## Contents

[Output](#output) · [Logo](#logo) · [Custom Logo](#custom-logo) · [Title](#title) · [Info](#info) ·
[Meter bar](#meter-bar) · [Divider](#divider) · [Color bar](#color-bar) · [Custom String](#custom-string)

---

## Output

**Shows:** nothing by itself. It is the hub that collects everything and decides the overall look. Every design needs exactly one.

| Setting | What it does |
|---------|--------------|
| **Preset** | `classic` (neofetch-like): `Label: value`, `-` underline. `advanced` (fastfetch-like): a `◆ ` marker before each label and a `─` underline. `custom`: you choose the separator. |
| **Color theme** | Dracula, Nord, Gruvbox, Catppuccin or Tokyo Night. Picking one recolors every node in the graph at once. |
| **Logo gap** | Number of spaces between the logo and the text column (1-12). |
| **Separator** | Text between label and value (custom preset only). |
| **Background** | Preview background, and the color that soft image edges blend into. It does **not** change your real terminal's background. |
| **Default text** | Color of separators, underlines and bar percentages. |
| **Default logo animation** | Animation used by Logo nodes set to `inherit`. *(modern only)* |
| **Animation FPS** | Animation speed, 1-30 (default 12). *(modern only)* |
| **Lifetime** | `intro`: plays when the terminal opens, then stops. `live`: keeps animating until your first command. *(modern only)* |
| **Intro loops** | How many times the intro plays (default 1). Each loop delays your prompt. *(modern only)* |

---

## Logo

**Shows:** the picture on the left side of the terminal.

| Setting | What it does |
|---------|--------------|
| **Source** | `auto`: the Arch logo on Arch, CachyOS, Manjaro and EndeavourOS, otherwise Tux. `tux` / `arch`: built-in ASCII art. `file`: your own image, GIF or text file. |
| **Image / GIF / text file** | PNG, JPG, GIF, WebP or BMP become color half-block art (soft transparent edges blend into the Output background). A `.txt` file is shown as-is. The file is copied into the project so it travels in the export zip. Version 1.3.0 adds kitty, iterm, and sixel. Check [Images and GIFs](Images-and-GIFs) |
| **Image width** | Columns used by an image (8-200, default 72). Higher is sharper but wider. |
| **Color** | Color of text logos. |
| **Gradient** | `none`, `horizontal`, `vertical`, `diagonal` or `radial`, blending Color → Gradient color 2 → Gradient color 3. *(modern only)* |
| **Animation** | `inherit` (use Output's), `none`, `rainbow`, `scroll` (gradient slides), `pulse` (brightness breathes), `wave` (brightness ripple), `typewriter` (draws in), `sparkle` (twinkling stars), `scanline` (a bright line sweeps down). *(modern only)* |

Notes: gradient and animation apply to text logos. Images keep their own colors (GIFs play their frames). Only the first logo
connected to Output is used. In Classic mode a text logo is one solid color.

---

## Custom Logo

**Shows:** a logo you drew in the **ASCII Designer** tab (or imported from a `.fsnode` file), in the left column like any logo.

| Setting | What it does |
|---------|--------------|
| **Animation** | `design` uses the animation saved with the logo; any other choice overrides it. *(modern only)* |
| **Edit in ASCII Designer…** | Opens the logo for editing (double-clicking the node does the same). |
| **Export node (.fsnode)…** | Saves the logo as a shareable file. |

The logo's own colors come from the designer: **solid**, **gradient**, or **cells** (hand-painted per character).
Classic mode keeps hand-painted colors but turns off animation and gradients.

---

## Title

**Shows:** your `username@hostname`, in bold, with an optional line under it.

```
root@vm
-------        <- classic / custom
───────        <- advanced
```

| Setting | What it does |
|---------|--------------|
| **Color** | Color of the `user@host` text. |
| **Underline** | Draws a line exactly as long as the title. |

---

## Info

**Shows:** one line, `Label: value`. Add one Info node per line you want. Pick the readout from the scrolling, searchable list.

Format by preset: classic `Label: value` · advanced `◆ Label: value` · custom `Label<your separator>value`.

| Setting | What it does |
|---------|--------------|
| **Readout** | What to show (table below). |
| **Label** | Text before the value. Blank uses the default label. |
| **Show this text instead of the real value** | Display-only override. Type any text (for example your own OS name) and the terminal shows that instead. Your system is never changed. |
| **Weather location / units** | Shown only for Weather. Blank location = guessed from your IP. Units: auto, metric, imperial. |
| **Command to run** | Shown only for Custom command. Runs as you, in its own `bash -c`, 5 second limit. Does nothing until you trust it; `sudo`/`su`/`pkexec`-style commands are blocked. See [Security](Security). |
| **Label color / Value color** | Colors of the two halves of the line. |

### Grouped readouts

Environment, Clock, Storage, Network, Hardware and Services are single Info nodes with tick boxes on the **Items** tab. Only ticked items appear, stacked (a line each) or inline (one line). The Clock group's **Calendar** item needs the `cal` command; if it is missing, the Items tab shows **Install cal…** (see [Security](Security#the-cal-helper)).

### Readouts

| Readout | Default label | Shows | Example |
|---------|---------------|-------|---------|
| OS | OS | Distribution name and CPU architecture | `Ubuntu 24.04 LTS x86_64` |
| Host | Host | Machine model (DMI product name) | `ThinkPad T14` |
| Motherboard | Motherboard | Board vendor and name | `ASUSTeK PRIME B550-PLUS` |
| BIOS | BIOS | Vendor, version, and date | `American Megatrends 2803 (03/09/2022)` |
| Chassis | Chassis | Desktop, Laptop, Server, Tablet, Mini PC… | `Desktop` |
| Kernel | Kernel | Running kernel version | `6.8.0-45-generic` |
| Init system | Init | What runs as PID 1 | `systemd` |
| Uptime | Uptime | Time since boot | `2d 3h 14m` |
| Packages | Packages | Installed package count and manager (dpkg, pacman, rpm or apk; Flatpak/Snap not counted) | `1843 (dpkg)` |
| Shell | Shell | Your login shell | `bash` |
| DE | DE | Desktop environment | `KDE` |
| Session | Session | Display server type | `wayland` |
| Terminal | Terminal | The terminal emulator running it | `Konsole` |
| CPU | CPU | Processor model | `AMD Ryzen 5 5600X` |
| CPU Temp | CPU Temp | CPU temperature | `54°C` |
| GPU | GPU | Graphics controller (first one found) | `NVIDIA GA104 [GeForce RTX 3070]` |
| GPU Temp | GPU Temp | GPU temperature | `47°C` |
| Fan Speed | Fans | Up to four spinning fans | `1180 RPM, 940 RPM` |
| Super I/O chip | Super I/O | Sensor chip name | `nct6798` |
| Memory | Memory | RAM used / total | `4821MiB / 31994MiB` |
| Swap | Swap | Swap used / total | `0MiB / 8191MiB` |
| Disk | Disk | Root (`/`) used / total and percent | `212G / 466G (48%)` |
| Load | Load | 1, 5 and 15 minute load averages | `0.42 0.38 0.30` |
| Processes | Processes | Number of running processes | `312` |
| Battery | Battery | Charge and state | `87% Discharging` |
| Local IP | Local IP | IPv4 address of your default route (no traffic is sent) | `192.168.1.23` |
| Resolution | Resolution | Active screen mode (X11 / XWayland only) | `2560x1440` |
| Locale | Locale | Language setting | `en_US.UTF-8` |
| Weather | Weather | Conditions and temperature from wttr.in (internet; cached 30 min) | `Partly cloudy +12°C` |
| Custom command | Custom | Output of any shell command you type; runs every time a terminal opens, so keep it fast | `custom-ok` |

**When a value shows `n/a`:** the system doesn't provide it. Temperatures, fan speed, Super I/O chip, BIOS and motherboard come from
kernel sensors and DMI data. Virtual machines, missing drivers (for example `nct6775` or `it87` for fans and the Super I/O chip) or
unreadable files give `n/a`. Weather shows `n/a` when you're offline.

---

## Meter bar

**Shows:** a colored usage bar with a percentage. *(modern only)*

```
Memory: ████████░░░░░░░░ 45%
```

| Setting | What it does |
|---------|--------------|
| **Metric** | Memory, Disk (`/`), CPU load, Swap or Battery. CPU load is the 1-minute load average divided by core count, capped at 100%, not an instant reading. |
| **Label** | Text before the bar (default is the metric name). |
| **Bar width** | Length in characters (6-40). |
| **Style** | `blocks` `█░`, `dots` `●○`, `lines` `━─`, `ascii` `#-`. |
| **Low / Mid / High color** | The filled part blends smoothly across these three colors from left to right. |
| **Empty color** | Color of the unfilled part. |
| **Label color** | Color of the label. |

---

## Divider

**Shows:** a horizontal line, optionally with a centered label, to separate sections. *(modern only)*

```
────────── Hardware ──────────
```

| Setting | What it does |
|---------|--------------|
| **Character** | The character repeated to draw the line (default `─`). |
| **Width** | Length (4-80). |
| **Label** | Optional centered text. |
| **Color / End color / Gradient** | With Gradient on, the line blends from Color to End color. |

---

## Color bar

**Shows:** the classic row(s) of color swatches, with a blank line above. Row 1 is your terminal's 8 normal colors; row 2 is the 8 bright colors.

```
███ ███ ███ ███ ███ ███ ███ ███
```

| Setting | What it does |
|---------|--------------|
| **Rows** | `1` or `2`. |

This is the one node that uses **your terminal's own color palette** instead of fixed colors, so it shows your real terminal theme.

---

## Custom String

**Shows:** any line of text you type, optionally mixed with live system values.

```
Up {Uptime} | {CPUTemp} | {Procs} procs   ->   Up 2d 3h | 54°C | 312 procs
```

| Setting | What it does |
|---------|--------------|
| **Text** | Your text. Put a readout name in curly braces to insert its live value. |
| **Color** | Text color. |
| **Bold** | Bold text. |

**Placeholders** (not case-sensitive): `{Title}` `{OS}` `{Host}` `{Board}` `{BIOS}` `{Chassis}` `{Kernel}` `{Init}` `{Uptime}` `{Packages}`
`{Shell}` `{DE}` `{Session}` `{Terminal}` `{CPU}` `{CPUTemp}` `{GPU}` `{GPUTemp}` `{Fans}` `{SuperIO}` `{Memory}` `{Swap}` `{Disk}`
`{Load}` `{Procs}` `{Battery}` `{LocalIP}` `{Resolution}` `{Locale}` `{Weather}`.
Anything else in braces is printed as typed. `{Weather}` uses automatic location and units.