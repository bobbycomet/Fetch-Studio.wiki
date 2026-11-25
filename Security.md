[← Home](Home) · [Controls](Controls) · [Node Reference](Node-Reference)

# Security

A fetch runs every time a terminal opens, so anything that can execute is treated as something you must approve.

## What is data and what is code

| Thing | Can it run code? |
|-------|------------------|
| `.fsnode` custom logo | No. Validated data only (sizes, colors, characters). |
| Project zip: graph, colors, labels, images | No. Validated data only. |
| Project zip: Info node set to **Custom command** | **Yes.** It runs in your shell when a terminal opens. |
| Generated `fetch.sh` | Runs the readout snippets plus any custom commands you trusted. |

## Custom commands

* Never run in the live preview or in a build until you trust them. Importing a project never trusts anything.
* Trust is per exact command text (SHA-256), stored in `~/.local/share/fetchstudio/trusted_commands.json`. Editing a command makes it untrusted again, so half-typed text never runs.
* On import and on opening a project, a dialog lists every custom command: **Keep disabled** (default) or **Trust**.
* **Build** lists commands again: **Trust and build**, **Build without them**, or **Cancel**.
* **Blocked for good:** commands that use `sudo`, `su`, `doas`, `pkexec`, `run0`, `gksu`, `kdesu` or similar. The generated script never adds privilege elevation.
* Each command runs as your user in its own `bash -c`, with a 5 second limit (when `timeout` exists), no stdin, and errors silenced. A syntax error in a command cannot break the rest of your shell startup. Because it runs in a fresh bash, variables from `/etc/os-release` are not visible to it; source the file inside the command if you need them.
* Nodes with a command that will not run show `⚠ cmd` (not trusted) or `⛔ cmd` (blocked) on the graph.
* Exporting a project that has custom commands reminds you that recipients will be asked to trust them.

## Import validation

Everything from an imported project is checked before use; a failure shows a message and **nothing is written**.

| Check | Limit |
|-------|-------|
| Node types | Only the built-in types; exactly one Output node |
| Node parameters | Type, range, choice list and `#rrggbb` colors checked; missing values get defaults; unknown keys are dropped |
| Graph | Unique node IDs; connections must be `node → Output`; no missing nodes; no duplicate connections; groups must exist |
| Counts | 500 nodes, 2000 connections, 100 groups, 4000 characters per text value |
| Logo file paths | Only `assets/<file name>`; no `..`, absolute paths, hidden files or sub-folders |
| ZIP entries | Only `project.json` and `assets/<file>`; at most 300; no duplicates, links, encryption or odd names |
| ZIP sizes | `project.json` 2 MB; image 16 MB; text asset 256 KB; 64 MB total; sizes are enforced while decompressing, not taken from the header; suspicious compression ratios rejected |
| Images | Must decode; at most 16000 px per side and 40 megapixels; at most 1000 animation frames |

Your own saved projects pass through the same validation when you open them.

## The cal helper

The Clock group's Calendar item uses the `cal` command. **Install cal…** (Items tab) either runs the polkit helper or shows the right command for your distribution.

| Distribution | Command |
|---|---|
| Ubuntu, Debian, Linux Mint, Pop!_OS | `sudo apt update && sudo apt install ncal` |
| Fedora, RHEL, CentOS, AlmaLinux, Rocky Linux | `sudo dnf install util-linux` (`yum` on older releases) |
| Arch Linux, Manjaro, EndeavourOS | `sudo pacman -S util-linux` |
| openSUSE Tumbleweed and Leap | `sudo zypper install util-linux` |

**Optional helper, set up from Settings.** Open **Settings** ▸ **Set up helper…**. After one confirmation and one administrator-password prompt, the app installs `/usr/libexec/fetchstudio/fetchstudio-cal-helper` and the polkit actions `io.github.bobbycomet.fetchstudio.install-cal` and `...remove-cal`. Then Settings shows **Install cal**, **Uninstall cal** (when it applies) and **Remove helper**.

* The setup script is sent to `pkexec /bin/sh -s` on standard input, so root never runs or reads a file a normal user could change in between. The prompt is polkit's generic "run as root" one because the helper's own actions do not exist yet.
* Each helper action is bound to its exact path and argument (`install`, `remove-cal`) and always requires administrator authentication (`auth_admin`, nothing remembered).
* The helper accepts only those two arguments, takes no package names or paths from the caller, resets `PATH`, and runs only the distribution's package manager for one fixed package.
* **Uninstall cal** works only on Debian-family systems and only if the helper installed `cal` (marker `/var/lib/fetchstudio/cal-installed-by-helper`). Elsewhere `cal` is part of `util-linux`, which is never removed.
* The app only offers the helper when it and its parent folder are root-owned and not writable by others.
* Command-line alternative: `FetchStudio-x86_64.AppImage --extract-helper`, then `sudo sh install-helper.sh` (`--uninstall` removes it).