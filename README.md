# Half Grip: Figure Eight

<img src="FigureEight/icon.png" width="96" align="right" alt="Figure Eight icon">

A race map for **Half Grip Demo**, made with **[Half Grip MapKit](https://github.com/dufsao189/HalfGripMapKit)**, the
browser map editor. It's here to race, and as a starting point if you want to make your own.

A 2.2 km figure-eight. The high side climbs on pillars, crosses over the low side on a bridge with 17 m of clearance, and comes back
down to the start for the next lap. Barriers line the raised half; the low half has open kerbs and grass. There's a dirt mound beside
the crossing, tyre stacks and a sign by the track, and trees all round.

![Figure Eight](docs/overview.png)

![The crossing](docs/bridge.png)

The map joins the run map's pool alongside the game's own tracks, with AI rivals, laps and time objectives. Five bots start with you
on a staggered grid, and the AI follows a hand-drawn line, with slow zones where it needs to brake.

## Install

You need [BepInEx 5](https://github.com/BepInEx/BepInEx) and [HalfGripTools](https://github.com/4l3x4nd3r0/HalfGripTools) 1.0.6 or
newer. The [HalfGripMods installer](https://github.com/4l3x4nd3r0/HalfGripMods) sets both up for you. This map also needs
**[MapKit](https://github.com/dufsao189/HalfGripMapKit/releases/latest) 1.0.1 or newer**, which builds MapKit maps in the game.

1. Download `MapKit.zip` from the [MapKit releases](https://github.com/dufsao189/HalfGripMapKit/releases/latest) and unzip it into
   `BepInEx/HalfGripMods/` in the game folder (once, for every MapKit map).
2. Download `FigureEight-<version>.zip` from the **[Releases page](https://github.com/dufsao189/HalfGripFigureEight/releases/latest)**
   and unzip it next to it, so you end up with `BepInEx/HalfGripMods/FigureEight/mod.json`.

HalfGripTools compiles MapKit the next time the game starts. The map itself is just data (`map.json`), with no code.

To remove the map, delete the `FigureEight` folder, or switch it off in the game's mod manager.

### Playing it straight away

Figure Eight turns up on the run map like any other track. To race it now, set `TestMode = figureeight` in
`BepInEx/config/halfgrip.mapkit.cfg`: every race is then on this map. Empty it again for normal runs. (The game also writes a
`halfgrip.figureeight.cfg`; it stays empty, because maps have no settings of their own.)

## Make your own

Open the editor at **https://dufsao189.github.io/HalfGripMapKit/editor/**: it starts on this figure-eight. Change it or start from
scratch, then press Export to get a mod folder like this one. You can also open this repo's `FigureEight/map.json` there.

Feedback on the editor is very welcome: what was easy, what was confusing, what you'd like it to do. Open an issue on
[Half Grip MapKit](https://github.com/dufsao189/HalfGripMapKit/issues) or say so on the Discord.

## Licence

MIT, see [LICENSE](LICENSE). Half Grip is not mine: this is a fan-made map, not made or endorsed by the game's developers.
