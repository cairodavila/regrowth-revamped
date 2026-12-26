# roadmap

ideas for Regrowth: Revamped that aren't built yet. nothing here is promised or scheduled; the [changelog](CHANGELOG.md) lists what shipped.

everything here follows two rules:

- **100% server-side and vanilla blocks only.** no custom blocks, items or client mod — just vanilla blocks, sounds, particles and datapacks.
- **day 1 vs. day 20.** every feature should make a place feel noticeably different when you come back to it later.

## 1. villages that react to night and danger

right now walls and lamp posts mostly decorate the perimeter. the next step is making a village respond when dusk hits or something goes wrong.

- **gates that shut at dusk and during raids.** perimeter road gates stay open today because vanilla villagers can't operate them. having the village close its gates at sunset (and during raids), briefly open them for villagers passing through, and swing them open at dawn makes the wall genuinely protective.
- **broken-door repair.** on Hard, zombies smash wooden doors and leave houses open forever. villagers replace missing doors in valid doorways using the village profile's wood type.
- **post-attack scar recovery.** after a raid or creeper blast inside the boundary, villagers gradually patch shallow ground and path craters, replace broken doors, and rebuild broken lamps and walls over the next few days.

## 2. more professions with visible jobs

today `all_villagers` handles shared upkeep, and only three vanilla professions (`farmer`, `cleric`, `toolsmith`) have their own world behavior. expanding `profession_roles` gives a village clear specialization:

- **masons — stone upkeep and moss cleaning.** scrape moss off weathered village walls and stone in healthy villages, and patch cracked bricks or wall breaches. ties wall weathering directly into village life.
- **farmers and shepherds — yards and biome color.** put the existing `plant_flowers` role (currently only used by modded beekeepers/florists) to work in vanilla villages, planting biome-matched flowers or berry bushes around houses and the meeting square.
- **armorers and weaponsmiths — defense support.** assist alongside toolsmiths with golem upkeep or repairing damaged gates and fences after a fight.

## 3. life inside the walls

once a village finishes its outer ring and lamps, the interior stops changing.

- **desire paths.** villagers walking repeatedly between beds, job sites and the bell slowly wear grass into the profile's road block, naturally connecting isolated houses that spawned off the main street.
- **a lived-in town square.** around the representative bell, a healthy village slowly accumulates small biome-defined vanilla touches from its `village_profile` — worn cobble or gravel underfoot, lanterns near the bell, flower patches, or a simple bench or campfire — without modifying houses.

## 4. villages that decay or are cared for

a village either looks after itself or lets itself go, depending on how its villagers are doing: villager population vs. beds, player trading and Hero of the Village, and recent raids or villager deaths.

- **cared-for villages** keep up repairs, scrub moss off walls, close gates at night, keep paths lit and clear, and support players through clerics and smiths.
- **neglected villages** slow down and stop maintaining themselves. weathering spreads beyond walls to cobble and stone-brick paths, stairs and slabs (still waxable with honeycomb), tall grass and leaf litter creep over roads, broken doors stay broken, and dark patches grow.
- **reversible.** moving in, repopulating, trading, and defending a declining village brings maintenance back and restores it over time.

## 5. datapacks and in-game discovery

- **data-driven weathering rules** (`data/<namespace>/regrowth/weathering/*.json`) so servers and modpacks control which blocks weather, how fast, and whether villagers clean them.
- **biome palettes in `village_profiles`** for wood doors, fences, lamps and bell-square accents, so custom biome and village overhaul packs work with JSON alone.
- **updated vanilla advancements** (replacing the legacy 1.20 files) to quietly introduce waxing walls, living villages and care/decay without needing a guidebook.
