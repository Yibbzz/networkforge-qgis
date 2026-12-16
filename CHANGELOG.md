# Changelog

## 0.10.1 - 2026-12-16

- Uses engine v1.4.3 (OSMnx 2.2 and newer geopandas, shapely, pandas,
  numpy, networkx, scikit-learn and osmium; no change to the tools).

## 0.10.0 - 2026-11-19

- **Everything the plugin installs is pinned and checked.** The engine
  now comes from PyPI at one exact version, with every package it needs
  at the version the engine was tested with, and uv (the installer) at
  one exact version. Each file is checked against a checksum that ships
  with the plugin; anything else is refused. Before, the newest version
  of each was taken on the day of the install, unchecked.
- **Asks before downloading.** The first time a tool needs the engine
  (or "Add traffic" needs Valhalla), a box lists what will be
  downloaded, from where and into which folder, with every package and
  version under Show Details. Nothing is fetched unless you choose
  Install. From the command line (`qgis_process`) the list goes to the
  log instead.
- "Engine information" lists every installed package with its version
  and says if any differs from the pinned ones.
- Cancelling a tool also stops the programs the engine started ("Add
  traffic" could leave Valhalla's programs running).
- Tools start a few seconds sooner: the engine's version is read from
  its files instead of by starting it.
- Uses engine v1.4.2.

## 0.9.0 - 2026-10-30

- Uses engine v1.4.0.
- New **turn restrictions layers** (After, Before, and Network for a
  standalone network with turns): every banned or required turn,
  OpenStreetMap's and yours, as a short arrow through its junction,
  yours in pink. Before turn restrictions starts unticked.
- The nodes layers ring the nodes **your points** tagged: pink for a
  new node, orange for an existing one changed.
- Nodes layers also have `toll`, `maxheight`, `maxwidth`, `maxweight`,
  `entrance`, and lorry and bus access on barriers.
- A layer whose coordinates can't be longitude / latitude in its CRS
  (metres in a layer that says degrees) is refused, naming the features,
  in every tool. "Add traffic" used to match none of such streets.

## 0.8.0 - 2026-10-28

- No longer experimental: shown in QGIS's plugin manager without "Show
  also Experimental Plugins".
- Plugin description brought up to date (the PBF files and routers
  first, the nodes layers, Add traffic).
- Tested on macOS as well as Windows and Linux.

## 0.7.0 - 2026-10-28

- New **nodes layers** beside the networks (After nodes, Before nodes,
  and Network nodes when a standalone network has points): only the
  nodes routers act on, namely barriers, kerbs, traffic signals, stop and
  give way signs, crossings and level crossings, each with a symbol of
  its own. Your own points show here. Before nodes starts unticked.

- **Add traffic** says plainly that any OSM PBF works as the network, such
  as an extract from Geofabrik as it is, not only one the plugin made.

## 0.6.0 - 2026-10-21

- **Add traffic** takes measured speeds as well as factors: in the bands
  table write a speed with its unit (`25 km/h`, `15 mph`) instead of a
  factor; single streets can have `speed_kph` instead of `factor`.
- **Speed table by OSM way id** (optional): any table, a CSV in the
  project included, with `osm_id` or `osmid`, `days`, `time`,
  `speed_kph` or `factor` and `direction`. Rows whose way isn't in the
  network are listed.
- `direction = backward` for single streets and the speed table.

- New tool **Add traffic (time of day)**: slower streets at busy times
  for Valhalla. A table of time bands by road class ("motorway, trunk,
  primary, secondary at 60% on weekdays from 07:00 to 09:30"; two
  example rows are filled in) and, optionally, a layer of single streets
  with their own days, times and factors, which override their road
  class. It writes Valhalla's graph with the speeds as a `.tar` file:
  in the Network Analyst plugin, Graphs > From Tar, then route with a
  departure time. Routes without a time, and that plugin's Processing
  tools, see the normal network. Single streets that match no street
  are selected. The first run installs Valhalla for the engine (about
  100 MB).
- The plugin now uses NetworkForge engine v1.3.0 (was v1.1.0), which
  adds traffic; the first tool you run replaces the installed engine.

## 0.5.1 - 2026-10-17

- Passes plugins.qgis.org's checks, which blocked 0.5.0: a `.bandit`
  file explains why the plugin starts programs (its engine runs as a
  separate program), QGIS enum names are written in full for Qt6, and
  the downloaded uv program can only be run by the user who installed it.
- The same checks now run on every change and before every release, so a
  version plugins.qgis.org would block isn't published.

## 0.5.0 - 2026-10-16

- The plugin now uses NetworkForge engine v1.1.0 (was v1.0.1); the
  first tool you run replaces the installed engine. What it brings:
  - A warning when a downloaded OSM file doesn't cover the whole area
    you build. A region's extract stops at its boundary, so a box
    reaching across it used to lose streets without a word.
  - `ramp`, `ramp:wheelchair`, `ramp:stroller` and `ramp:bicycle` are
    written to the PBF files (they were dropped) and their values are
    checked.
  - A warning names fields that look like OpenStreetMap tags but that
    NetworkForge doesn't write, so routers won't see them.
  - Fixes to how lines join: bridges, tunnels and lines on another
    `layer` no longer join a road they cross at a vertex, lines beside
    a dead end join the right street, one-way changes to looped streets
    and via-way turn restrictions are kept right, and outputs that would
    overwrite the input are refused. Some of these changed routes in
    Valhalla.
- New [tutorial](docs/tutorial.md): a new Thames bridge in Reading,
  step by step with screenshots and the data to follow along.
- Links to the engine's tagging guide now go to its new name,
  [network rules](https://github.com/Yibbzz/networkforge/blob/v1.1.0/docs/network-rules.md),
  for the engine version the plugin uses.
- The README is much shorter and points to the tutorial and examples.
- The Network Analyst tests now also route on a cycle track.
- The plugin's tags in the plugin list now include cycling, planning and
  network analysis.

## 0.4.1 - 2026-10-11

- New guide: [Moving an ArcGIS street network to QGIS](docs/migrating-from-arcgis.md).
- New page of [worked examples](docs/examples.md) with pictures: routes
  drawn by Valhalla on networks built with the plugin.
- The README shows the current forms of both build tools.
- The tests now also run on Windows on every change, in QGIS installed
  from qgis.org's installer. New tests have QGIS itself load the plugin
  from a new profile folder and install the engine on the first tool
  run, and build networks in folders with spaces and accents in their
  names.
- The plugin now uses NetworkForge engine v1.0.1 (was v1.0.0); the
  first tool you run replaces the installed engine. It fixes what those
  tests found: on Windows an OpenStreetMap file could not be read from,
  and the PBF files not written to, a folder with accented letters in
  its name (`C:\Users\Zoë\Documents`).

## 0.4.0 - 2026-10-07

- The plugin now uses NetworkForge engine v1.0.0 (was v0.12.0), the
  engine's first stable release; the first tool you run replaces the
  installed engine.
- New optional **points layer** in all three tools: bollards, gates,
  traffic signals and crossings, as points with OpenStreetMap's fields
  (`barrier` = `bollard`, `highway` = `traffic_signals`, ...). A point on
  a junction tags it; elsewhere the street is cut there. In "Build
  scenario network" a points layer is enough by itself. Problems with a
  point select it in the points layer.
- From the engine: new ferries (`route` = `ferry`); deleting tags from an
  existing street (`remove_tags`); turn restrictions through a stretch
  of street between two junctions; warnings for misspelt values such as
  `surface` = `asphault`; fixes for multi-part lines.

- The PBF files are now tested with routing.earth's QGIS Network Analyst
  plugin on every change: new lines, removed and closed streets, one-way
  streets, speed limits, banned turns and standalone networks are built,
  turned into Valhalla graphs and routed on with that plugin's own tools,
  on QGIS 3 and QGIS 4. A weekly check uses the newest version of their
  plugin and of Valhalla. See "Tested with the Network Analyst plugin"
  in the README.
- The use-case guide now says which way a street made one-way runs: the
  way your line is drawn.

## 0.3.0 - 2026-10-06

- The plugin now uses NetworkForge engine v0.12.0 (was v0.11.0); the
  first tool you run replaces the installed engine.
- Turn restrictions: in "Build scenario network" and "Build standalone
  network", a short line drawn through a junction with a `restriction`
  field (`no_left_turn`, `only_straight_on`, ...) bans or forces that
  turn. It is written to the PBF file for routers; the log says how many
  were added. "Check custom network layer" counts them, and the features
  that change existing streets.
- From the engine: attributes that aren't OpenStreetMap tags keep their
  type in the network layers (a number stays a number, so it can be
  used as a cost in QGIS); building a standalone network is about four
  times faster; clearer messages when every line is outside the area or
  a coordinate isn't a number.

## 0.2.1 - 2026-10-05

- The plugin now uses NetworkForge engine v0.11.0 (was v0.10.0); the
  first tool you run replaces the installed engine. From the engine: the
  `oneway` field of the network layers is always text (`yes`, `no` or
  `-1`), where it used to mix true/false and text; a line drawn along an
  existing street joins it at every junction it passes; a download from
  OpenStreetMap that fails is tried again twice before giving up; and
  "Build standalone network" no longer mentions OpenStreetMap in its
  progress messages.
- "Build scenario network" says how many street segments were removed.

## 0.2.0 - 2026-10-05

- The plugin now uses NetworkForge engine v0.10.0 (was v0.5.0). The
  first tool you run replaces the installed engine, which needs an
  internet connection and takes a few minutes, once.
- New tool, "Build standalone network": turns a line layer of your own
  into a routable network without OpenStreetMap. No area, no download
  and no before network; you choose whether lines join wherever they
  cross or only where they share a vertex. Gives a Network layer and
  `network.osm.pbf`.
- "Build scenario network" can change or remove existing streets: a
  feature with an OpenStreetMap way id (`osm_id` or `osmid`) changes
  that street, and `remove` = `yes` takes it out. Changed streets are
  drawn in orange in the After network, and the log says how many
  streets are new, changed and removed.
- From the engine: the PBF files now hold OpenStreetMap as it is (way
  ids, every tag, turn restrictions, ferries), so routes on the before
  file match routes on the OpenStreetMap data; every piece of the
  network is kept, not only the largest; lengths are right for layers
  in Web Mercator; the `pedestrian_street` preset allows cycling
  explicitly. See the engine's
  [changelog](https://github.com/Yibbzz/networkforge/blob/v0.10.0/CHANGELOG.md).

## 0.1.4 - 2026-10-01

- Fixed the engine install failing with "No module named pip" on the
  Flatpak QGIS for Linux: where QGIS's Python has no pip, the installer
  (uv) is now downloaded directly.
- Fixed the engine failing to start after installing on the Flatpak
  QGIS ("reports version None"): the engine now always runs on its own
  downloaded Python, never one found on the computer.
- When the engine can't report its version, the reason is now written
  to `engine.log`.

## 0.1.2 - 2026-10-01

- The plugin's description now says exactly what is downloaded on first
  use, where it is kept and how to remove it.

## 0.1.1 - 2026-10-01

- The plugin now says it supports QGIS 4, so QGIS 4 lists it when
  installing from the plugin repository.

## 0.1.0 - 2026-10-01

First release (experimental).

- "Build scenario network": builds the before and after networks for an
  area from a layer of custom lines, with progress and cancel, and loads
  both as layers coloured by kind of street, with the custom lines
  highlighted. PBF files for routers are written alongside.
- "Check custom network layer": validates the lines and their attributes
  without downloading anything.
- "Engine information": shows the engine's version and what it supports,
  and can reinstall it.
- Warnings and errors that name features select those features in the
  custom layer, and errors link to the engine's tagging guide.
- The NetworkForge engine (v0.5.0) is installed into its own environment
  inside the QGIS profile the first time a tool needs it.
- Tested on QGIS 3.44 and QGIS 4, with GitHub CI on QGIS LTR and latest.
