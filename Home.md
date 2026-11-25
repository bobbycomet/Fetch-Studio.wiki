# Fetch Studio Wiki

**Design your terminal's system-info screen (neofetch / fastfetch style) by connecting boxes. No code, no config files.**

Fetch Studio is a desktop app where you build the look of your terminal greeting on a node graph and watch a 1:1 live preview
update as you go. Press **Build** and it installs a small standalone script into your shell. After that the app can be closed:
every new terminal shows your design.

## Start here

| Page | What's in it |
|------|--------------|
| **[Node Reference](Node-Reference)** | Every node, every setting, every grouped readout, and exactly what each one shows in the terminal |
| **[Controls](Controls)** | Mouse, keyboard and hotkeys for the graph, the ASCII Designer and the lesson |
| **[Images and GIFs](Images-and-GIFs)** | How images and Gifs are handled in the logo node |

## Quick start

1. Launch the app. On first run an interactive lesson walks you through everything and won't move on until each step is done (**F1** reopens it).
2. Right-click the canvas ▸ **Add node** and add a **Logo**, a **Title** and a few **Info** nodes.
3. Drag from each node's round port to the **Output** node's port to connect them. Only connected nodes are shown.
4. Drag nodes up or down to reorder the lines (see below), and click a node to change its colors and options.
5. **Ctrl+S** to save, **Export** to share (`fetchstudio(name).zip`), **Ctrl+B** to **Build** and install.
6. Open a new terminal.

## The three ideas that matter

**1. Vertical position = order on screen.**
The node highest on the canvas prints first, the next one down second, and so on. Nodes at the same height go left to right.
The Logo always sits in the left column, so its position doesn't matter. Only nodes connected to Output are shown, and
collapsing a group doesn't change the order.

**2. Classic mode vs modern.**
The **Classic mode** toolbar toggle gives you just ASCII art and system readouts: no gradients, no animation, no meter bars, no dividers.
Turn it off for gradients, 7 animations, meters, dividers and color themes.

**3. The result is a plain script.**
Build writes `~/.local/share/fetchstudio/active/fetch.sh` and adds a marked block to `~/.bashrc` (plus `~/.zshrc` and fish's `conf.d`
when you use them). **Remove** undoes it. The script only reads system information and doesn't need the app.

## More

* **Grouped readouts:** the Info node's Environment, Clock, Storage, Network, Hardware and Services entries are groups with tick boxes. Tick only what you want, stacked or inline. Live meters (CPU frequency, GPU, network) are Meter bar options. Slow hardware lookups are cached so your terminal stays fast.
* **Animation lifetime:** `intro` plays once when the terminal opens, then stops. `live` keeps animating in place until you run your first command, because a terminal can't redraw text that has scrolled away.
* **ASCII Designer tab:** draw your own logo, pick symbols from a palette (drag and drop), add gradients and animation, and save it as a node. Share it as a `.fsnode` file; imports are validated and can never run code.
* **Saving:** auto-save every 10 minutes, Ctrl+S, and a prompt when you exit or switch projects with unsaved changes.
* **Philosophy:** making a fetch should be approachable for anyone, with no code.