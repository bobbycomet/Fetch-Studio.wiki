[← Home](Home) · [Node Reference](Node-Reference) · [Security](Security)

# Controls & Hotkeys

## Global hotkeys

| Key | Action |
|-----|--------|
| **Ctrl+N** | New project (asks for a name and preset; prompts to save unsaved changes first) |
| **Ctrl+O** | Open a saved project |
| **Ctrl+S** | Save the project |
| **Ctrl+I** | Import a `fetchstudio(name).zip` |
| **Ctrl+E** | Export `fetchstudio(name).zip` (graph + images/GIFs) |
| **Ctrl+B** | Build and install to your shell |
| **F1** | Open / resume the interactive lesson |
| **F5** | Refresh the preview (re-reads every live value: memory, uptime, temperatures, `cal`…) |

*Remove* (uninstall), *Settings* and *Classic mode* are toolbar buttons with no hotkey.
Auto-save runs every 10 minutes. On exit, New, Open or Import with unsaved changes you are asked to Save, Discard or Cancel.

## Node Graph tab

### Mouse

| Input | Action |
|-------|--------|
| **Left-drag** on empty canvas | Pan (also clears the selection) |
| **Shift + left-drag** | Box-select nodes |
| **Scroll wheel** | Scroll up / down the canvas |
| **Ctrl + scroll** | Zoom in / out |
| **Right-click** | Options menu (see below) |
| **Left-drag a node** | Move it (its vertical position sets its order in the terminal) |
| **Click a node** | Select it and edit its properties in the tabbed panel on the right |
| **Drag from a round port** to another port | Connect a node to Output (output ports are on the right of a node, Output's input port is on its left; you can start from either end) |
| **Double-click a group** | Collapse / expand it |
| **Double-click a Custom Logo node** | Open it in the ASCII Designer |

### Keyboard

| Key | Action |
|-----|--------|
| **Delete** | Delete the selected node(s) (the Output node can't be deleted) |

### Right-click menu

* **Add node** ▸ Logo, Custom Logo, Title, Info, Meter bar, Divider, Color bar, Text (Meter bar and Divider are hidden in Classic mode), plus **Library (.fsnode)** and **Import .fsnode…**
* **Group selected nodes** (select two or more first)
* On a group, or a node inside one: **Collapse / Expand group**, **Rename group…**, **Ungroup**
* On a Custom Logo node: **Edit in ASCII Designer**
* On a connection line: **Remove connection**
* Nodes whose custom command is not trusted show a `⚠ cmd` badge (`⛔ cmd` if blocked)
* **Delete selected nodes**

## Properties panel

Settings are grouped in tabs. Fetch Studio remembers the last tab you used for each node type.

| Node | Tabs |
|------|------|
| Output | Layout · Colors · Animation |
| Logo | Source · Colors · Animation |
| Custom Logo | Logo |
| Title | Title · Colors |
| Info | Readout · Items (grouped readouts) · Colors |
| Meter bar | Meters · Colors |
| Divider | Line · Colors |
| Color bar | Color bar |
| Custom String | Text · Colors |

A tab only appears when it has something to show (Items only for grouped readouts, Animation hidden in Classic mode). Choosing a grouped readout jumps to its **Items** tab; choosing a plain readout goes back to **Readout**.

## ASCII Designer tab

Click the canvas once so it has keyboard focus.

| Input | Action |
|-------|--------|
| **Click a symbol** in the palette | Make it the brush |
| **Drag a symbol** onto the canvas | Drop it into that cell |
| **Draw tool** + click/drag | Place the brush symbol |
| **Type any printable key** | Put that character at the cursor and move right |
| **Arrow keys** | Move the cursor |
| **Enter** | Jump to the start of the next row |
| **Backspace** | Erase the cell to the left |
| **Erase tool** + click/drag | Clear cells |
| **Paint tool** + click/drag | Set cell color (use color mode "cells") |
| **Pick tool** + click | Pick up a cell's symbol and color |
| **Select/Move tool**: drag a box | Select a region |
| **Select/Move tool**: drag inside the box | Move the region (rearrange your art) |
| **Delete** | Clear the selected region |
| **Ctrl+Z / Ctrl+Y** | Undo / redo (or use the ↶ ↷ buttons) |
| **Resize** | Set canvas width and height (content is kept) |
| **Ctrl+S, Ctrl+B, etc.** | Still work as global hotkeys |

Buttons on the right: **Load starter**, **Save as node** (adds it to the graph), **Export / Import .fsnode**, **Image → ASCII…**, **Import text art…**, and the library **Load** box.

## Lesson

**Next ▸** unlocks when the step is completed, **◂ Back** goes back one step, and **Save & exit lesson** keeps your place. Press **F1** (or the Lesson button) to resume.