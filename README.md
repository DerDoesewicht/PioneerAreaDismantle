# Pioneer Area Dismantle

**Select an area. Check the preview. Keep what matters.**

A Satisfactory mod by **Doesewicht** for dismantling buildings inside a box defined by
two corners and an adjustable height. Align it to the world grid or to a foundation,
protect the categories you want to keep, then confirm with a fresh mouse hold.

[Deutsch](README-DE.md) · [Controls](#controls) · [Screenshots](docs/SCREENSHOTS.md) · [Changelog](CHANGELOG-DE-EN.md)

![Cyan area box and orange building preview in Satisfactory, version 1.2.0](docs/images/selection-preview-1.2.0.png)

*Actual in-game screenshot of version 1.2.0, supplied by Doesewicht.*

## The 1.2.0 UI update

Version 1.2.0 focuses on a clearer, less intrusive interface:

- **Area / Keep filters / Details** tabs replace one long menu.
- Translucent dark panels keep the factory visible behind readable text.
- A compact HUD guides you through the current selection step.
- Protected categories and the active tab are highlighted.
- Exclusion names, counts and reasons are grouped under **Details**.
- Long HUD text wraps; navigation and the return button stay visible.


## Start dismantling

1. Press **F**, then **H** to enter area mode.
2. **Short left-click and release** to place the first corner.
3. **Short left-click and release** opposite it to place the second corner.
4. Adjust the height and review the **orange building outlines**.
5. Press left mouse **again** and hold for **one second** to confirm.

**Do not drag or hold while placing the corners.** The two corner clicks and the final
hold are separate actions. Cyan marks the effective box; orange marks selected buildings.

## Choose what stays

Open the menu with **F2 or middle mouse**. In **Keep filters**, checked means **keep**.
Protect foundations, walls, machines, belts, pipes, power equipment, storage,
transport structures, decoration or other mod buildings. Choices are saved.

Use world-grid alignment or capture the horizontal angle of a foundation with the
first corner. An optional **1 m margin on every side**, including top and bottom,
helps include buildings that slightly protrude; the cyan box shows the actual expanded area.

If a building is excluded, open **Details** to see its name, count and reason.
A protected or outside wire can also block a connected machine. Vehicles are listed
separately as unsupported and are not dismantled. Refresh the report after changing filters.

## Controls

| Input | Action |
| --- | --- |
| **F → H** | Enter area mode from normal dismantling |
| Two short **left-clicks**, release after each | Set the two corners |
| A fresh **one-second left hold** after preview | Confirm dismantling |
| **Mouse wheel** | Adjust height in 1 m steps |
| **Alt + wheel** | Move the bottom edge |
| **Shift + wheel** | 10 m steps; also works with Alt |
| **F2 / middle mouse** | Open or close the area menu |
| **O** | Switch alignment; reset corners |
| **T** | Filter the aimed-at building type / clear filter |
| **P** | Refresh preview |
| **R** | New box |
| **Right-click** | Stop further batches and start a new box |
| **Esc / H** | Leave area mode; close the menu first if it is open |

## Behaviour and limits

- Only fully enclosed, eligible buildings are selected. Keep filters still apply with a margin.
- Up to **5000 buildings** per selection; up to **1000 × 1000 m** horizontally and **500 m** high.
- At most **1000 outlines** are drawn. A HUD notice identifies larger selections; confirmation includes the full selection.
- Uses the game's normal dismantling and material-refund mechanisms. There is no separate item preview or undo.
- Cancelling stops further batches; already submitted batches may finish.
- Exclusion details cover fully enclosed buildings and vehicles whose position is inside the area. Unloaded and boundary-crossing objects are not listed individually.
- German game language selects German UI; other languages use English.
- Multiplayer and dedicated-server support are **not confirmed**.

## Installation

Install and update **Pioneer Area Dismantle** through **Satisfactory Mod Manager**.
Search for the mod by name. Mod reference: `PioneerAreaDismantle`.

This GitHub repository hosts documentation and screenshots. Mod packages remain in
the Mod Manager; there are no downloadable mod releases here.

## The menu at a glance

### Area — selection, alignment and margin

![Area tab in version 1.2.0](docs/images/area-menu-1.2.0.png)

### Keep filters — checked categories remain standing

![Keep filters in version 1.2.0](docs/images/keep-filters-1.2.0.png)

### Details — understand excluded buildings

![Named exclusions and blocking connections in version 1.2.0](docs/images/exclusions-1.2.0.png)

[View all seven screenshots](docs/SCREENSHOTS.md).

## Feedback

Include the mod version, game build, language, resolution/UI scale and the steps that
reproduce the problem. For build failures, include the **first actual compiler error**.
Screenshots of the selection and Details tab help explain excluded buildings.
