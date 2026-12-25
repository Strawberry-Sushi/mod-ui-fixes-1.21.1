# Changelog

## [1.3.3] - 2026-12-26

### Changed
* The license is now LGPL-3.0-only. Versions up to 1.3.2 were released under MIT.

## [1.3.2] - 2026-12-10

### Changed
* The jar file is now named `moduifixes-<version>-neoforge-<minecraft version>.jar` (for example `moduifixes-1.3.2-neoforge-1.21.1.jar`), so builds for different Minecraft versions and loaders share one naming scheme.
* The display name in the mod list is now "Mod UI Fixes" (without the modpack name).

## [1.3.1] - 2026-12-05

### Added
* The "<Press F1 for help>" line in McJtyLib item tooltips (RFTools, XNet) is now translatable through `moduifixes.mcjty.<Press ` and `moduifixes.mcjty. for help>` keys, with a Korean translation included.

### Fixed
* Six McJtyLib translation keys that contain a `§a` color code had the code saved as `?a`, so they never matched.
* McJtyLib item icon tooltips no longer risk a division by zero when a tooltip has no items per line.

### Changed
* The mod is marked as client-only, so servers without it no longer show it as missing in the server list.
* Requires Minecraft 1.21.1 and NeoForge 21.1 or newer.
* Code cleanup with no change in behavior.
* Added a mod logo.
* The source is now a standard NeoForge ModDevGradle project.

## [1.3.0] - 2026-12-02

### Added
* Custom Machinery requirement ranges, such as the temperature shown in JEI ("Greater than 450.0", "Between 1 and 5", "Any"), are built from `moduifixes.custommachinery.range.*` translation keys, with a Korean translation included. Languages without these keys keep the original English text.

## [1.2.0] - 2026-11-19

### Fixed
* Mekanism JEI recipes: left and right clicks on a fluid or chemical gauge open that ingredient's recipes and uses again. Before, the gauge took the click and only the R/U keys worked.

## [1.1.0] - 2026-11-19

### Added
* Refined Types resource type names (Soul, Source) now use Refined Types' own `misc.refinedtypes.resource_type.<name>` translation keys, so they can be translated. Types without a key, such as FE, keep their original name.
* `README.md` and `CHANGELOG.md` are included in the jar.

### Changed
* Renamed the mod to "Mod UI Fixes for SB4". The mod ID stays `moduifixes`, so existing translations keep working.
* The jar file is now named `moduifixes-sb4-<version>.jar`.

## [1.0.0] - 2026-11-18

### Added
* McJtyLib GUI labels, toggle buttons, window tooltips and tooltip lines are looked up as `moduifixes.mcjty.<original text>` translation keys, with a Korean translation included.
* McJtyLib filter tooltips no longer draw item icons over the tooltip text.
* Custom Machinery structure requirement lists show the mod that adds each block.
