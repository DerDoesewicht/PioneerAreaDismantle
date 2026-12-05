# Pioneer Area Dismantle

**Select an area. Check the preview. Keep what matters.**

Clear space for your next factory with a box you define yourself. Set two corners,
adjust its height, choose what should remain standing and preview the buildings before
dismantling them. Made by **Doesewicht**.

![Area selection and building preview](https://raw.githubusercontent.com/DerDoesewicht/PioneerAreaDismantle/main/docs/images/selection-preview-1.2.0.png)

## Getting started

1. Press **F** for the normal dismantle mode, then **H** for area dismantling.
2. **Short left-click and release** to place the first corner.
3. **Short left-click and release** opposite it to place the second corner.
4. Adjust the height and check the orange building outlines.
5. Press left mouse **again** and hold for **one second** to confirm.

**Do not drag or hold while placing the corners.** Two short clicks first, then a fresh
hold after the preview. Cyan shows the effective selection box; orange shows selected buildings.

## A clear menu with three tabs

Open the menu with **F2 or middle mouse**:

- **Area:** Selection instructions, foundation alignment, extra margin and all controls.
- **Keep filters:** Choose building categories that must remain standing. **Checked = keep.**
- **Details:** See the name, count and reason for excluded buildings, and refresh the selection.

Version **1.2.0** introduces translucent panels, highlighted tabs and keep-filter rows,
a compact step-by-step HUD and wrapped text.

![Area menu and alignment options](https://raw.githubusercontent.com/DerDoesewicht/PioneerAreaDismantle/main/docs/images/area-menu-1.2.0.png)

## Fit the area to your factory

Use the world grid or align the box to a foundation. In foundation mode, the first corner
captures the aimed-at foundation's horizontal rotation. Height always stays vertical.
Press **O** to switch alignment; switching resets the corners.

The optional **1 m extra margin on every side**, including top and bottom, can include
buildings that slightly protrude. The cyan box shows the expanded area. Full enclosure
and keep filters still apply. The setting is off by default and is saved.

## Keep what you need

Protect foundations, ramps and roofs; walls; machines and extractors; conveyors and splitters;
pipes; power equipment; storage; transport structures; decoration; and other mod buildings.
Checked categories stay standing. Your choices are saved between sessions.

![Keep-filter categories](https://raw.githubusercontent.com/DerDoesewicht/PioneerAreaDismantle/main/docs/images/keep-filters-1.2.0.png)

## Understand excluded buildings

A protected or outside wire can also block a connected machine or power pole.
The **Details** tab explains exclusions with names, counts and reasons. Vehicles are shown
separately as unsupported and are not dismantled. Refresh after changing filters.

![Exclusion reasons and connected objects](https://raw.githubusercontent.com/DerDoesewicht/PioneerAreaDismantle/main/docs/images/exclusions-1.2.0.png)

## Controls

| Input | Action |
| --- | --- |
| **F → H** | Enter area dismantle mode |
| **Two short left-clicks**, release after each | Set the corners |
| **Fresh one-second left hold** after the preview | Confirm dismantling |
| **Mouse wheel** | Change height in 1 m steps |
| **Alt + wheel** | Move the bottom edge |
| **Shift + wheel** | 10 m steps; also works with Alt |
| **F2 / middle mouse** | Open or close the menu |
| **O** | Switch alignment and reset corners |
| **T** | Filter the aimed-at building type / clear filter |
| **P** | Refresh preview |
| **R** | Start a new box |
| **Right-click** | Stop further batches and start a new box |
| **Esc / H** | Leave area mode; close the menu first if open |

## Good to know

- Up to **5000 buildings**, a **1000 × 1000 m** footprint and **500 m** height per selection.
- At most **1000 outlines** are shown. For larger selections, the HUD explains that confirmation includes all selected buildings.
- Dismantling and material refunds use the game's normal mechanisms. No separate item preview or undo.
- Stopping cancels further batches; already submitted batches may finish.
- The exclusion report covers fully enclosed buildings and vehicles whose position is inside the box. Boundary-crossing and unloaded objects are not listed individually.
- German game language selects German UI; other languages use English. Designed for mouse and keyboard.
- Multiplayer and dedicated-server support are not confirmed.

Install and update through **Satisfactory Mod Manager**. Mod reference: `PioneerAreaDismantle`.

[Documentation and screenshots](https://github.com/DerDoesewicht/PioneerAreaDismantle) · [Changelog](https://github.com/DerDoesewicht/PioneerAreaDismantle/blob/main/CHANGELOG-DE-EN.md) · [Report an issue](https://github.com/DerDoesewicht/PioneerAreaDismantle/issues)
