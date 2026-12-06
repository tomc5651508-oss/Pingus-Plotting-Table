# Changelog

## Release1.3.0 (2026-12-06)

- **Add real airfields by their coordinates:** on the Airfields step, **Add by coordinates** takes one airfield per line, a name then its position, in any common format (decimal, degrees-minutes-seconds, or the run-together form of old navigation tables), with an optional heading, length and side. Long lists load from a `.yaml` or `.json` file (examples in `docs\examples\airfields`). Typed airfields stay on their coordinates when you move the map box or press Align strips, and overlapping airfields show both and ask which to keep.
- **Move strips and towns exactly:** arrow keys move the selected strip or town 100 m (Shift 1 km, Ctrl 10 m), Shift-drag keeps to one line, and a metre grid that matches the game's own grid can be snapped to.
- **The whole app in 8 languages:** every screen in German, French, Italian, Polish, Russian, Turkish, Chinese and Japanese.
- **Fixes:** long airfields just over 3 km apart on a slope no longer stop the build; airfields that can't be placed are all named at once, each with why; airfields on low coasts are laid where you put them, and one on a lake or wide river is moved ashore; a new bake no longer picks up leftovers from an earlier bake, another map or an older game version (9 fixes); Hong Kong and Macau OpenStreetMap downloads work again; rebuilding the in-game map picks up map outline changes; updating from 1.2.3 downloads only the files that changed.

## Release1.2.3 (2026-11-26)

- **GB Mod Loader for the 25 Nov IL-2 update:** the game update stopped GB Mod Loader 1.5.0, so no modified map loaded. The Plotting Table now ships GB Mod Loader 1.6.0 and loosemaps 1.0.3 (Dusty's fix, the same files Jungle Hawks v2.5 ships), with the Jungle Hawks multiplayer and dedicated-server settings in gbml.ini.
- **Packs you already built get the new loader:** at start, every Plotting Table pack and its server kit gets the new loader files. A pack that is enabled in JSGME: if the update card names it, disable it and enable it again.

## Release1.2.2 (2026-11-17)

- **Western Desert tile set:** a new entry in the Tile set list. Stony hardpan, dark stone pavement, sand sheets with dune ridges and dry wadis with scrub, with its own slopes, beach sand and a sand sea floor.
- **North African houses:** flat-roofed box houses with parapets, some with a second storey, a tower or an outside stair, in sand plaster with doors and dark windows. Picked with the Western Desert set; also in the Buildings list.
- **Palm trees:** sparse palms for the Western Desert set (the Jungle Hawks palms), at 25 % tree density.
- **Sand town ground** under the buildings of the Western Desert set, with no green yards.
- **Fixed:** the tree density setting was not kept, so every map baked its trees at 100 %.

## Release1.2.1 (2026-11-14)

- **Update coverage fixed:** in 1.2 the button did nothing and the Campaign tab stayed locked. It now starts the map data download, and the Campaign tab opens when it finishes.
- **A map name used before on another starting map** no longer stops the preparation at Pre-bake preview layers.
- **Map data:** a tick list of the OpenStreetMap extracts the map needs, with each one's share of the map, its size, and whether it is already downloaded. Small corner extracts start unticked. Extracts are chosen by the map's land only, so sea inside a country's outline no longer pulls in a whole country, and a big bundle such as US South gives way to the state extracts.
- **Big extracts** are read for the map's area only.
- **Progress:** each stage shows its latest step, and downloads show MB done, MB/s and the time left.
- **Fronts:** Unlock brings the front tools back at once.

## Release1.2 (2026-11-14)

- **Look step:** pick the ground tiles, farmland, woods, grass, sand, sea, rivers, trees, and the buildings and ground of each kind of town, from the stock maps you own or your own mix.
- **Vanilla and Custom templates:** one click sets every row to a stock map and season. Save your own mix as a template.
- **Test squares:** bake a 1 x 1 km square of the map (up to 5 km) in a few minutes; every Look change after that is redrawn on it in seconds, with no bake. Add more squares as tabs.
- **Mockup town:** a ready-made seaside town with every Look row in it, sea cliff included. It needs no bake.
- **1940s towns:** today's sprawl is cut back by road distance from each town label. Old centres stay whole and the cut suburbs become farmland. No orphan roads, no houses in the sea.
- **In-game map:** outline towns and woods and draw rivers and lakes, smoothed the way the stock maps draw them.
- **Campaign toolbar:** the tools sit under tabs (Frontlines and Periods, Battles, Defence and Assault zones, Arrows, Units). The Allied / Axis switch sits beside them and the whole lower bar takes the side's colour. Arrow tools have icons drawn the way the map draws them.
- **Periods:** a new campaign's first period runs one month; an added period starts the day after the last one ends.
- **Map data:** the app asks before it downloads OpenStreetMap for an area, says how big it is, and shows the progress. Update coverage is the Buildings step's main button.
- **Updates:** at start the app checks for a newer release and can update only the files that changed.
- **Save Logs to Zip:** one button on the bottom bar bundles the map and bake logs for a bug report.
- **Jungle Hawks datapack** in every release.
- **Fixes:** far-view pop-in of small buildings, runway beds on every starting map, land below sea level, ground tiles that join as on the stock maps, an airfield near the map's edge, outlines cut short, and a sketched front let go off the map.

## Release1.1 (2026-11-11)

The first full release of Pingu's Plotting Table: A Mapper's Toolkit, made for IL-2 Sturmovik: Great Battles.

- Real-world terrain from open data: heights, coast and sea floor, rivers and lakes, forests and land cover, roads, railways, bridges, towns and airfields.
- A dynamic campaign on the new map: career, Advanced Quick Missions, quick missions and a PWCG overlay, all on the same strips.
- Factions, squadrons with schedules, front lines and plans, career map art, seasons and weather.
- Settlement labels in tiers, with per-tier switches and a minimum distance between labels.
- Clear the shared download cache or one map's build files from Settings; open the plugins folder.
- Edits to a finished map wait in a notice with **Prepare now**.
- Multiplayer: every pack carries a dedicated-server kit with GB Mod Loader 1.4.2 and loosemaps.
- New boot intro: the map peels away to a dark blue and beige title.
- The installer shows a progress bar and names each step and each file as it downloads; the shortcut is now called **Pingu's Plotting Table**.
- Licence: an end user licence agreement from Off Shell Instruments Pty Ltd. The Plotting Table is made with the full endorsement and support of 1C Game Studios. It isn't affiliated with PWCG.
