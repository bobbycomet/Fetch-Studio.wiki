[← Home](Home) · [Controls](Controls)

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
[Grouped readouts](#grouped-readouts) · [Speed and caching](#speed-and-caching) · [Meter bar](#meter-bar) · [Divider](#divider) · [Color bar](#color-bar) · [Custom String](#custom-string)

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

Entries marked **▸** (Environment, Clock, Storage, Network, Hardware, Services) are **grouped readouts**: one node with tick boxes, so you can show one
item or several without adding more nodes. See [Grouped readouts](#grouped-readouts).

Format by preset: classic `Label: value` · advanced `◆ Label: value` · custom `Label<your separator>value`.

| Setting | What it does |
|---------|--------------|
| **Readout** | What to show (table below). |
| **Label** | Text before the value. Blank uses the default label. |
| **Show (tick boxes)** | Grouped readouts only. Tick the items you want; only ticked items appear. |
| **Layout** | Grouped readouts only. `stacked`: one line per item. `inline`: all ticked items on one line, separated by `·`. |
| **Show item names** | Grouped readouts only. Prints each item's name (`Temperature +12°C`). Turn off to print just the values. |
| **Show this text instead of the real value** | Display-only override, for single readouts (not grouped ones). Type any text (for example your own OS name) and the terminal shows that instead. Your system is never changed. |
| **Weather location / units** | Shown only for Weather and Environment. Blank location = guessed from your IP. Units: auto, metric, imperial. |
| **Command to run** | Shown only for Custom command. |
| **Label color / Value color** | Colors of the two halves of the line. |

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
| GPU | GPU | Graphics controller (first one found; cached until reboot) | `NVIDIA GA104 [GeForce RTX 3070]` |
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
| Weather | Weather | Conditions and temperature from wttr.in (internet; cached 30 min, safe offline) | `Partly cloudy +12°C` |
| ▸ Environment | Env | Grouped: weather conditions, temperature, location, sunrise, sunset | see [below](#environment) |
| ▸ Clock | Clock | Grouped: time, date, time zone, week number, calendar | see [below](#clock) |
| ▸ Storage | Storage | Grouped: filesystem, mount, drive type and model, temperature, I/O, free space | see [below](#storage) |
| ▸ Network | Network | Grouped: interface, connection type, SSID, link speed, public IP, VPN, throughput | see [below](#network) |
| ▸ Hardware | Hardware | Grouped: architecture, microcode, RAM, motherboard, GPU driver, VRAM, PCI count | see [below](#hardware) |
| ▸ Services | Services | Grouped: init version, running/failed services, targets, uptime, boot time | see [below](#services) |
| Custom command | Custom | Output of any shell command you type; runs every time a terminal opens, so keep it fast | `custom-ok` |

**When a value shows `n/a`:** the system doesn't provide it. Temperatures, fan speed, Super I/O chip, BIOS and motherboard come from
kernel sensors and DMI data. Virtual machines, missing drivers (for example `nct6775` or `it87` for fans and the Super I/O chip) or
unreadable files give `n/a`. Weather and other internet items show `n/a` when you're offline and nothing is cached yet.

---

## Grouped readouts

**Shows:** only what you tick. Pick **Environment**, **Clock**, **Storage**, **Network**, **Hardware** or **Services** as an Info node's readout, then
tick the items you want. One node can show one item or all of them, and you can add several nodes of the same group to split items into sections
(give each its own **Label** in inline layout, or put a Divider between them). Position on the canvas still sets the order.

```
Layout: stacked                      Layout: inline
◆ Time: 14:05                        ◆ Clock: Time 14:05 · Date Tue 24 Nov 2026 · Week 48
◆ Date: Tue 24 Nov 2026
◆ Week: 48
```

* **Only ticked items run.** Nothing you leave unticked is ever queried, so a big group costs nothing until you tick it.
* Items are shown in the order listed below, not the order you ticked them.
* **Calendar** always prints on its own lines (8 of them, after the other items) because it is a month grid.
* A value that can't be read on your machine shows `n/a`. Nothing here needs root.
* Every item is also a `{placeholder}` for the [Custom String](#custom-string) node, named in the tables below.

### Environment

Weather items share **one** cached request to wttr.in, so ticking all five costs the same as ticking one. Location and units are set on the node
(blank location = guessed from your IP; if wttr.in doesn't name the place it found, Location shows `n/a`).

| Item | Placeholder | Example |
|------|-------------|---------|
| Weather conditions | `{Wx_Cond}` | `Partly cloudy` |
| Temperature | `{Wx_Temp}` | `+12°C` |
| Location | `{Wx_Loc}` | `Lisbon` |
| Sunrise | `{Wx_Rise}` | `07:12` (local time at that location) |
| Sunset | `{Wx_Set}` | `17:05` |

Weather is optional and offline-safe: with no internet the items show `n/a`, and Fetch Studio stops retrying for 10 minutes so a missing
connection never slows your terminal down. See [Speed and caching](#speed-and-caching).

### Clock

| Item | Placeholder | Example |
|------|-------------|---------|
| Local time | `{Clock_Time}` | `14:05` |
| Date | `{Clock_Date}` | `Tue 24 Nov 2026` |
| Time zone | `{Clock_TZ}` | `EST (UTC-05:00)` |
| Week number | `{Clock_Week}` | `48` |
| Calendar | *(none)* | The current month as an 8-line grid, weeks starting on Sunday. Built in, so it does not need the `cal` package. |

Cal Installation Commands by Distribution

Ubuntu, Debian, Linux Mint, & Pop!_OS

`sudo apt update && sudo apt install ncal`

Fedora, RHEL, CentOS, AlmaLinux, & Rocky Linux.

`sudo dnf install util-linux`

(Note: On older versions of CentOS/RHEL, replace dnf with yum.)

Arch Linux, Manjaro, & EndeavourOS

`sudo pacman -S util-linux`

openSUSE (Tumbleweed & Leap)

`sudo zypper install util-linux`

### Storage

Everything here describes the drive that holds `/`, except **Total available storage**, which covers all local filesystems.

| Item | Placeholder | Example |
|------|-------------|---------|
| Filesystem type | `{Stor_FS}` | `ext4` |
| Mount point (root drive) | `{Stor_Mount}` | `/ (/dev/nvme0n1p2)` |
| SSD / HDD / NVMe | `{Stor_Type}` | `NVMe SSD`, `SSD`, `HDD`, `eMMC / SD`, `Virtual` |
| Drive model (NVMe included) | `{Stor_Model}` | `Samsung SSD 980 PRO 1TB` |
| Drive temperature | `{Stor_Temp}` | `38°C` (NVMe drives, or SATA drives with the `drivetemp` kernel module; otherwise `n/a`) |
| Read / write totals since boot | `{Stor_IO}` | `R 1.2 TiB / W 860.4 GiB (since boot)` |
| Total available storage | `{Stor_Total}` | `412.3 GiB free of 931.5 GiB` (each device counted once; RAM disks, snaps and network mounts left out) |

Read/write is a running total since boot, not a live rate. That keeps it instant and keeps Fetch Studio a fetch tool rather than a monitor.

### Network

"Active interface" is the one carrying your default route. If a VPN takes over the default route, that is the interface shown.

| Item | Placeholder | Example |
|------|-------------|---------|
| Active interface | `{Net_If}` | `enp4s0` |
| Connection type | `{Net_Type}` | `Ethernet`, `Wi-Fi`, `VPN`, `Bridge` |
| Wi-Fi SSID | `{Net_SSID}` | `HomeNet` (Wi-Fi only; uses `iwgetid`, `nmcli` or `iw`, whichever you have) |
| Link speed | `{Net_Speed}` | `1000 Mb/s` (Ethernet) or `866 MBit/s` (Wi-Fi, needs `iw`) |
| Public IP (internet) | `{Net_Public}` | `203.0.113.7` (one request to api.ipify.org, cached 30 min, offline-safe) |
| VPN status | `{Net_VPN}` | `Off` or `Active (wg0)` (looks for WireGuard, OpenVPN, Tailscale, PPP and similar interfaces) |
| Download / upload throughput | `{Net_Rate}` | `↓ 1.2 MiB/s  ↑ 56 KiB/s` |

Throughput is a real measurement: it samples the interface for about 0.2 seconds when the terminal opens. All throughput items and the
network [Meter bars](#meter-bar) share that one sample, so it is a single 0.2 s pause no matter how many you add. Leave it unticked and there is no pause.

### Hardware

| Item | Placeholder | Example |
|------|-------------|---------|
| CPU architecture | `{HW_Arch}` | `x86_64`, `aarch64` |
| CPU microcode version | `{HW_Microcode}` | `0xa201205` (x86 only) |
| RAM type and speed | `{HW_RAM}` | `DDR4 3200 MT/s` |
| Motherboard | `{Board}` | `ASUSTeK PRIME B550-PLUS` (same as the Motherboard readout) |
| GPU driver (and version) | `{HW_Driver}` | `nvidia 550.54.14`, `amdgpu`, `i915` |
| GPU VRAM | `{HW_VRAM}` | `8192 MiB` (NVIDIA and AMD; Intel integrated graphics show `n/a`) |
| PCI device count | `{HW_PCI}` | `34` |

**RAM type and speed** comes from the DMI memory table, which Linux normally lets only root read. On most systems it will show `n/a`. To show it
anyway, add a [Custom String](#custom-string) node and type it yourself. Open-source GPU drivers (`amdgpu`, `i915`, `nouveau`) have no separate
version number; they ship with your kernel, so only the driver name is shown.

### Services

The counts, targets and init version need **systemd**. On OpenRC the init version still works; counts and targets show `n/a` on other init systems.

| Item | Placeholder | Example |
|------|-------------|---------|
| Init system version | `{Svc_Init}` | `systemd 255` |
| Running service count | `{Svc_Running}` | `212` |
| Failed service count | `{Svc_Failed}` | `0` |
| Active system targets | `{Svc_Targets}` | `graphical, multi-user, network-online (21 active)` |
| Uptime | `{Uptime}` | `2d 3h 14m` (same as the Uptime readout) |
| Booted at (last boot) | `{Svc_Boot}` | `2026-11-22 08:12:03` |

Targets lists the main ones (graphical, multi-user, network-online, rescue, emergency, sleep, suspend, hibernate) when they are active, followed by the total
number of active targets. systemd has dozens of internal targets and listing them all would fill the screen.

---

## Speed and caching

A new terminal runs your script every time, so Fetch Studio treats each item according to how often it can change:

| Kind | Items | How it is read |
|------|-------|----------------|
| **Live** | Clock, memory, swap, disk usage, CPU load, CPU frequency, GPU use, temperatures, fans, battery, link speed, interface, VPN, read/write totals, throughput | Read fresh every time a terminal opens. These are cheap, except throughput (0.2 s sample) and GPU use on NVIDIA (`nvidia-smi` takes a moment). |
| **Cached until reboot** | GPU model, CPU microcode, RAM type and speed, GPU driver, VRAM, PCI device count, init version, drive type, drive model | Hardware identity: read once after each boot, then served from disk. |
| **Cached 1 minute** | Running services, failed services, active targets, Wi-Fi SSID | Cheap to change, slightly costly to ask. |
| **Internet, cached 30 minutes** | Weather and Environment items, Public IP | Shown instantly from disk. When stale, a background refresh runs and the next terminal shows it. After a failed lookup nothing is retried for 10 minutes, so being offline never adds a wait. Only the very first lookup can wait (up to 3 seconds, once). |

Cache files live in `~/.cache/fetchstudio/`. They are safe to delete, and **Remove** deletes them. The cache is checked against the running boot, so
a new kernel or driver after a reboot is picked up automatically, and an app update never reads text from an older version.

Items you don't use are never queried. The generated script only contains what your graph shows.

---

## Meter bar

**Shows:** a colored usage bar with a percentage. Tick several meters in one node and each gets its own bar line. *(modern only)*

```
Memory: ████████░░░░░░░░ 45%
```

| Setting | What it does |
|---------|--------------|
| **Meters (tick boxes)** | Any of the meters in the table below. |
| **Label** | Text before the bar (default is the meter name). Used only when a single meter is ticked. |
| **Bar width** | Length in characters (6-40). |
| **Style** | `blocks` `█░`, `dots` `●○`, `lines` `━─`, `ascii` `#-`. |
| **Low / Mid / High color** | The filled part blends smoothly across these three colors from left to right. |
| **Empty color** | Color of the unfilled part. |
| **Label color** | Color of the label. |

| Meter | Bar shows |
|-------|-----------|
| Memory | RAM in use |
| Disk | Space used on `/` |
| CPU load | 1-minute load average divided by core count, capped at 100%, not an instant reading |
| Swap | Swap in use |
| Battery | Charge |
| CPU frequency | Average current clock of all cores as a percentage of their maximum. Needs `cpufreq` in `/sys`, so VMs often show `n/a`. |
| GPU | GPU utilization (NVIDIA via `nvidia-smi`; AMD via the kernel). Intel integrated graphics show `n/a`. |
| Net download / Net upload | Current throughput as a percentage of the link speed (Ethernet, or Wi-Fi with `iw`). Shows `n/a` when the link speed is unknown. See [Network](#network) for the 0.2 s sample. |

Meters are always read live (see [Speed and caching](#speed-and-caching)). For the actual throughput numbers, tick **Download / upload throughput** in the Network group.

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
`{Load}` `{Procs}` `{Battery}` `{LocalIP}` `{Resolution}` `{Locale}` `{Weather}`, plus every item from the [grouped readouts](#grouped-readouts)
(for example `{Clock_Time}` `{Wx_Temp}` `{Net_Public}` `{Stor_Total}` `{HW_Driver}` `{Svc_Failed}`; each table lists its names).
The calendar is the one item that has no placeholder. Anything else in braces is printed as typed. `{Weather}` and the `{Wx_...}` items use automatic location and units.
