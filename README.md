<img src="images/icon.png" width="96" alt="1HopHighlight icon">

# 1HopHighlight

1HopHighlight is a Grasshopper plug-in that shows at a glance what feeds a component and what it feeds. Select any component or parameter on the canvas and its direct neighbours (one hop only) are highlighted:

- **Inputs** (upstream objects) and their wires take the input colour, blue by default.
- **Outputs** (downstream objects) and their wires take the output colour, pink by default.
- The selected object keeps Grasshopper's normal green.

By Md Toki Tazwar. Free, for Rhino 8 and Rhino 9 on Windows.

[![Download for Rhino 8 and 9](https://img.shields.io/badge/Download%20for%20Rhino%208%20and%209-2463EB?style=for-the-badge)](https://github.com/tokiarch/1HopHighlight/releases/download/v1.2.0/1HopHighlight-1.2.0.gha)

**Easiest:** type `PackageManager` in Rhino, search for 1HopHighlight, click Install and restart Rhino. If you download the file instead, follow the steps under [Installation](#installation).

![Inputs in blue and outputs in pink, with glow and dashed boxes](images/2-Glow-and-boxes.png)

## How to use

1. Double-click the canvas, type *1Hop* and place the 1HopHighlight component (Params > Util).
2. Select any component or parameter.

![The component and its inputs](images/1-Component.png)

## Component inputs

- **Start/Stop:** True to highlight, False to stop.
- **Input Color:** colour for upstream objects and wires. Connect a Colour Swatch to change it.
- **Output Color:** colour for downstream objects and wires.
- **Outer Glow:** True draws a soft glow around highlighted objects.
- **Dashed Box:** True draws a dashed box around highlighted objects.
- **Bypass Relays:** True follows wires through relays, highlighting each relay and the object after the last relay. False (the default) stops at the first relay.

Wires and dashed boxes use the chosen colour at full strength; components are tinted with a lighter shade of it. The component has no outputs.

![Wires followed through relays](images/3-Relays-bypassed.png)

## Good to know

- Highlighting only happens in definitions that contain the 1HopHighlight component.
- If a definition has several copies, the first enabled one that is switched on controls the display.
- Warning and error colours on highlighted neighbours are replaced by the highlight colour while they are highlighted.

## Installation

**With the Package Manager (easiest, Rhino 8.35 or newer):** type `PackageManager` in Rhino, search for 1HopHighlight, click Install and restart Rhino.

**By hand:**

1. Download the .gha file from the Releases section of this page.
2. Right-click the file, choose Properties, tick Unblock and click OK.
3. In Grasshopper, choose File > Special Folders > Components Folder and copy the file there.
4. Restart Rhino.

Also on [food4Rhino](https://www.food4rhino.com/en/app/1hophighlight).

## Licence

Proprietary and free to use. The source code is not included here. Copyright (c) 2026 Md Toki Tazwar.

Built with the help of Claude, an AI model by Anthropic.
