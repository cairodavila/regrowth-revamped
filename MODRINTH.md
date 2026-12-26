<p align="center">
  <img src="https://raw.githubusercontent.com/cairodavila/regrowth-revamped/main/docs/assets/banner.png" alt="Regrowth: Revamped" width="100%">
</p>

<p align="center">
  <strong>Regrowth for modern Fabric, with village behavior that adapts to modded layouts.</strong>
</p>

> ### a major REVAMP is coming
>
> so far, villagers have mostly worked on the edges of a village: walls, gates, roads and lamp posts.
>
> next, the village starts reacting to what happens to it.
>
> it all stays server-side, with vanilla blocks only. check our [roadmap](https://github.com/cairodavila/regrowth-revamped/blob/main/ROADMAP.md).

---

> **Regrowth: Revamped is an unofficial continuation.** it's based on [Regrowth](https://github.com/mactso/Regrowth) by MacTso and Lupicus and is not an official upstream release.

Regrowth gives creatures small environmental effects and lets villagers maintain their settlements over time. animals can eat or spread vegetation, monsters keep their original environmental actions, and villagers repair farms, roads, lighting, vegetation and village walls.

Revamped ports the mod to Minecraft 26.2 and 26.3 and replaces the original assumption of a small square village with a safer, data-driven planning system meant for custom village structures and large modpacks.

[changelog](https://github.com/cairodavila/regrowth-revamped/blob/main/CHANGELOG.md) · [adaptive villages guide](https://github.com/cairodavila/regrowth-revamped/blob/main/docs/adaptive-villages.md) · [source code](https://github.com/cairodavila/regrowth-revamped) · [issue tracker](https://github.com/cairodavila/regrowth-revamped/issues)

![villagers building a village wall over several in-game days, sped up](https://raw.githubusercontent.com/cairodavila/regrowth-revamped/main/docs/assets/wall-timelapse.gif)

![a villager putting up a lamp post, then the posts lit at dusk](https://raw.githubusercontent.com/cairodavila/regrowth-revamped/main/docs/assets/lamp-posts.gif)

## features

- Minecraft 26.2 and 26.3 support on Fabric
- server-side only; clients don't need the mod
- works on dedicated servers and in singleplayer
- adaptive boundaries built from meeting, home and job-site POIs
- one wall ring per village, however many bells it has
- a straight row of gates where a road crosses the planned wall
- walls that grow as connected runs and step with the terrain
- lamp posts beside dark village paths, in the style of vanilla's village lamps
- the original fixed-square wall algorithm, available as `legacy` mode
- conservative block replacement with protected-block and foundation tags
- data-pack profiles for biome, structure, material and road behavior
- data-pack profession roles for vanilla and modded villagers
- cached plans instead of recalculating village geometry every villager tick
- per-village analyze, preview, enable/disable, mode and rebuild controls

## adaptive village walls

the default `poi_hull` mode expands a boundary around nearby village POIs and scans that boundary for roads. villagers then build it gradually, one block at a time. a village with several bells within 64 blocks of each other gets one boundary, centred on the bell nearest the middle of its homes and job sites.

the wall grows as connected runs: a villager near the boundary extends a stretch that's already started before beginning a new one. it steps up with the terrain, replaces grass, flowers and bushes in its way, and where a road crosses it the wall runs straight, with open fence gates across the whole road and wall on both sides. where the wall meets the road at an angle, it turns a corner beside the road so the gates still stand in one row. water is left open. a ring takes several in-game days, and a stretch no villager walks past stays open.

wall construction keeps Regrowth's original control-block behavior. unless `key.playerWallControlBlockString` is set to `minecraft:air`, the configured control block must be directly above the village's bell, the one `/regrowth village analyze` reports; a block above any other bell of the same village doesn't count. new village chunks receive this block automatically. a village that had already been explored before the mod was added gets no automatic block, so its walls don't start until someone places the configured control block on the bell that `/regrowth village analyze` reports.

use `legacy` mode if you prefer the original fixed-square perimeter.

![a villager building an adaptive village wall](https://raw.githubusercontent.com/cairodavila/regrowth-revamped/main/docs/assets/villager-building-wall.gif)

## lamp posts

villagers with the lighting role put up lamp posts beside village paths where it's dark, a whole post at a time. a post stands on natural ground next to a road, never on it, and keeps clear of doors, beds, job sites and the wall line. the light itself spaces them out, usually 11 to 13 blocks apart.

| village | post |
| --- | --- |
| plains | two oak fences, stripped oak wood and four torches |
| desert | cut sandstone, terracotta and a torch |
| snowy | a spruce fence post with an arm and a hanging lantern |
| others | two fences of the village's wood and a torch |

posts go up in every village with villagers, including ones that were there before the update. to turn them off, set `lighting.lamp_post` to `none` in a village profile, or remove `t` from the villager entry in `key.actionMobList`, which also stops the other torches. `/regrowth village disable` pauses them for one village, together with road and wall work.

## villager actions

the default villager action string is still `chrwvt`.

| letter | action |
| --- | --- |
| `c` | clear obstructing grass (flowers are left alone) |
| `h` | let clerics heal people and toolsmiths repair iron golems |
| `r` | repair breaks of up to three blocks in village paths, and clear snow off roads |
| `w` | build planned village walls and road-crossing gates |
| `v` | trim natural leaves and cactus |
| `t` | put up lamp posts beside dark village paths, and place torches in dark covered spots, near farms and along walls |

farm maintenance and profession-specific flower planting are assigned through profession roles and don't use these letters.

## commands

commands need game-master permission and select the nearest meeting POI within 96 blocks.

| command | what it does |
| --- | --- |
| `/regrowth village analyze` | show the selected profile, mode, control state and plan size |
| `/regrowth village preview` | display the planned boundary with particles |
| `/regrowth village preview walls` | alias for the boundary preview |
| `/regrowth village enable` | resume road, wall and lamp post work |
| `/regrowth village disable` | pause road, wall and lamp post work |
| `/regrowth village mode default` | use the profile's configured mode |
| `/regrowth village mode adaptive` | use the POI-derived boundary |
| `/regrowth village mode legacy` | use the fixed-square boundary |
| `/regrowth village rebuild` | discard and recalculate the cached plan |

## requirements

| Minecraft | Fabric API | Fabric Loader | Java |
| --- | --- | --- | --- |
| 26.3 | 0.165.2+26.3 or newer | 0.19.3 or newer | 25 |
| 26.2 | 0.161.0+26.2 or newer | 0.19.3 or newer | 25 |

pick the file that matches your Minecraft version; its version number ends in it, like `1.3.0+26.3`. [Fabric API](https://modrinth.com/mod/fabric-api) is a required dependency.

## installation

1. install Fabric Loader and Fabric API.
2. place the Regrowth: Revamped JAR in the server's `mods` directory.
3. start the server once to generate `config/regrowthconfig.properties`.

for singleplayer, place the JAR in the instance's `mods` directory. the mod runs through the integrated server.

> villagers can change roads, build walls and put up lamp posts. back up an existing world, or try the mod on a copy, before adding it to a long-running save.

## data-pack integration

village profiles:

```text
data/<namespace>/regrowth/village_profiles/*.json
```

profession roles:

```text
data/<namespace>/regrowth/profession_roles/*.json
```

safety and material tags:

- `regrowth:wall_foundations`
- `regrowth:wall_replaceable`
- `regrowth:road_replaceable`
- `regrowth:village_roads`
- `regrowth:protected_from_villagers`

block entities are always protected. other mods can append blocks to these tags without adding a Java dependency.

a profile also picks the lamp post design, or turns posts off, with `lighting.lamp_post`. the full profile format is in the [adaptive villages guide](https://github.com/cairodavila/regrowth-revamped/blob/main/docs/adaptive-villages.md).

## source and issues

- [source code](https://github.com/cairodavila/regrowth-revamped)
- [issue tracker](https://github.com/cairodavila/regrowth-revamped/issues)
- [changelog](https://github.com/cairodavila/regrowth-revamped/blob/main/CHANGELOG.md)

please report Revamped-specific issues there rather than on the original project's tracker.

## credits

- MacTso and Lupicus — original Regrowth design and implementation
- Cairo D'Avila — current Fabric ports and adaptive village work

original project:

- [GitHub](https://github.com/mactso/Regrowth)
- [CurseForge](https://www.curseforge.com/minecraft/mc-mods/regrowth)

## license

Regrowth: Revamped is distributed under the [MIT license](https://github.com/cairodavila/regrowth-revamped/blob/main/LICENSE). the original copyright and permission notice are preserved in the source repository and packaged JAR.

## AI disclosure

AI-assisted coding and editing tools were used during the port, the adaptive-village implementation, testing, and the preparation of this page. the gameplay GIFs above are in-game screen recordings.
