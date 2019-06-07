# Destruction Gadget [WIP]

The Destruction Gadget allows you to void large areas in a single action. To maintain balance the Gadget will void  the blocks instead of dropping them. There is a single Undo if you accidentally use the tool. 

## Features
- Void large areas of blocks
- Visual Preview
- Custom X, Y, Z axis

## Default Stats
- Energy of `1,000,000`
- A single undo
- A range of `16x16x16` 

## Gui
Unlike the other Gadget's, the Destruction Gadget offers 2 Gui's:
1. The standard Configuration Gui, which allows for example toggling anchors or the connected area mode
2. The Selection Gui, which configures the Destruction Gadget's working area.

### Configuration Gui
![The Destruction Gadget's Configuration Gui (in code an instance of ModeRadialMenu)](https://github.com/Direwolf20-MC/BuildingGadgets/blob/master/.github/wiki/gui/destruct-gui.png?raw=true)
* ![Active Overlay Icon](https://github.com/Direwolf20-MC/BuildingGadgets/blob/master/.github/wiki/icons/destruction-gui-overlay.png?raw=true)Toggle `Overlay`. This controls whether a red box is painted around all destroyed blocks. Deactivating this will improve rendering performance, but of course you'll no longer see, what you're going to destroy!
* ![Active Connected-Area Mode Icon](https://github.com/Direwolf20-MC/BuildingGadgets/blob/master/.github/wiki/icons/destruction-gui-connected.png) Toggle `Connected Area Mode`. This let's the Gadget only destroy blocks, which have at least an indirect connection to the Block you are targeting - it will no longer target across a one block wide gap! Especially useful, for destroying blocks below lonely Endermen ;)...
* ![Active Ray-Trace-Fluid Mode Icon](https://github.com/Direwolf20-MC/BuildingGadgets/blob/master/.github/wiki/icons/destruction-gui-fluids.png) Toggle `Raytrace-Fluid Mode`. Raytrace-Fluid Mode decides, whether Fluid Blocks are treated as actual Blocks by the Destruction Gadget. If this is enabled, fluids can be targeted and voided.
* ![Active Render-Anchor](https://github.com/Direwolf20-MC/BuildingGadgets/blob/master/.github/wiki/icons/destruction-gui-anchor.png) Toggle the `Render Anchor`. This will anchor the currently selected destruction Area to it's position, allowing you to inspect it independently.
* ![The Undo Button](https://github.com/Direwolf20-MC/BuildingGadgets/blob/master/.github/wiki/icons/destruction-gui-undo.png) The `Undo Button`. Pretty self-explanatory.
* ![Active fuzzy mode](https://github.com/Direwolf20-MC/BuildingGadgets/blob/master/.github/wiki/icons/destruction-gui-fuzzy.png) Toggle `Fuzzy-Mode`. This allows the Destruction Gadget to void all blocks, not only ones that are identical to the block clicked. Notice that this Mode is disabled by default and must be enabled in the config, by the Server owner.
### Selection Gui
![The Destruction Gadget's selection Gui](https://github.com/Direwolf20-MC/BuildingGadgets/blob/master/.github/wiki/gui/destruct-select.png)
* Use the individual sliders to change the working Area of the Destruction Gadget in the described direction
* Bear in mind that all directions are relative to the Block side clicked!
* Bear in mind that you may only destruct a 16X16X16 cube in total!