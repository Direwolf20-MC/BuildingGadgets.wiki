## [3.7.2 - 1.16.3] - 2020-10-30
### Changed
- Made the undo validation less strict to support mutated states (for now. needs system rewrites to fix this properly)

### Fixed
- Fixed template name not being saved to a template item or it's export [#516](https://github.com/Direwolf20-MC/BuildingGadgets/issues/516)
- Fixed TileEntity Renders inside the tooltip having layering issues [#533](https://github.com/Direwolf20-MC/BuildingGadgets/issues/533)
- Fixed linked inventories not showing blocks in the live render [#407](https://github.com/Direwolf20-MC/BuildingGadgets/issues/407)
- Fixed loading older templates into the game causing confusing errors to be displayed [#517](https://github.com/Direwolf20-MC/BuildingGadgets/issues/517)
- Partial fix for crash when attempting to render a block that requires special data [#536](https://github.com/Direwolf20-MC/BuildingGadgets/issues/536)
- Fix for [#526](https://github.com/Direwolf20-MC/BuildingGadgets/issues/526) and [#522](https://github.com/Direwolf20-MC/BuildingGadgets/issues/522) by using default state on block selection
- Fixed `Connected Surface` mode for the Building Gadget and the Exchanging Gadget [#467](https://github.com/Direwolf20-MC/BuildingGadgets/issues/467)

## [3.7.1 - 1.16.3] - 2020-10-16
### Changed
- Enabled JEI support again now they've released
- Updated some code for mappings and forge changes

### Fixed
- An event causing block duplication due to mass code rewrite in the inventory system
- Blocks being able to be placed in invalid locations
- Being able to select invalid blocks and build them.
- Fixed some naughty events never reporting that they finished :eyes:

## [3.7.0 - 1.16.3] - 2020-09-12
### Changed
- Ported to 1.16.3

## [3.6.0 - 1.16.2] - 2020-09-12
### Changed
- Ported to 1.16.2

### Fixed
- Fixed Undo data storing the wrong dimension data
- Fixed issue with inventory linking after dimension changes

### Dev notes
- Jei not on this update yet
- Tooltip events are waiting on a Forge PR
- Bad code has been moved to a tainted package to flag for rewrites / refactors / cleaning.
- Moved away from mixed mappings to MCP mappings

## [3.5.1 - 1.16.1] - 2020-08-21
### Changed
- Removed undo from Exchanger as it should have never had it in the first instance

### Fixed
- Fixed silk touch enchange with the Exchanger. 
- Fixed null pointer issues on Tiles by removing our onLoad call as the game handles this for us. 
- Fixed Gadgets not using energy
- Fixed [#511](https://github.com/Direwolf20-MC/BuildingGadgets/issues/511) exchanger would not exchange mutated states of the same block.
- Fixed [#511](https://github.com/Direwolf20-MC/BuildingGadgets/issues/511) exchanger would incorrectly validate visible sides

## [3.5.0 - 1.16.1] - 2020-08-14
> Note Most of what has been noted here is also in the `3.4.0` release of Building Gadgets for 1.15 as I've mirrored the releases

### Added
- Improved the Destruction Gadgets Gui to be more clear when an area is out of bounds.
---
- Added 'out of' marker in the Contruction paste container item. You can now see the max size of the containers :D
- Added zh_cn translations thanks to [@EnterFor](https://github.com/EnterFor) [#475](https://github.com/Direwolf20-MC/BuildingGadgets/pull/457)
- Added a required items section to the template manager Gui which shows how many of which item you need for the template to be built.

### Fixed
- Fixed Sliders being held even after clicking off of them [#450](https://github.com/Direwolf20-MC/BuildingGadgets/issues/450)
- Fixed Undo crashing the game [#450](https://github.com/Direwolf20-MC/BuildingGadgets/issues/450)
- Fixed Exchanger exchanging over effect block [#450](https://github.com/Direwolf20-MC/BuildingGadgets/issues/450)
---
- Fixed Alpha rendering on the Builders and Exchangers overlays 
- Fixed Effect Block not registering it's render properly... [#472](https://github.com/Direwolf20-MC/BuildingGadgets/issues/472)
- Fixed Copy Paste Gadgets rotation failing to rotate blocks correctly. [#492](https://github.com/Direwolf20-MC/BuildingGadgets/pull/492/)
- Fixed a translation issue with Binding and unbinding your Gadget to an inventory.
- Fixed translation gaps in the translation files. [#458](https://github.com/Direwolf20-MC/BuildingGadgets/issues/458/)
- Fixed modes being all caps (part of #458)
- Fixed crashing when an inventory cap is delayed or missing due to other mods. [#461](https://github.com/Direwolf20-MC/BuildingGadgets/issues/458/) [#465](https://github.com/Direwolf20-MC/BuildingGadgets/issues/465/) (actually fixed a bit ago but forgot to mention it in the changelog)

### Changed
- Added back the Bound Inventory highlight / overlay... 
- Added back tile entity render to the Exchanger and Builder overlays...
- Migrated all registries over to DeferredRegister
- Remove translation keys from the config (not required and half implemented)

### Dev
- Removed abstract implemenation of the Construction Paste Container. It's now all one class...
