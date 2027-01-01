# Open Shaders reference shots

Pictures of fixed views that the maintainer looked at and approved. Compare a new build with them to see whether a change altered the picture. This page and `index.json` are generated; do not edit them by hand.

## For agents

1. Read `https://raw.githubusercontent.com/alandtse/pr-media/main/open-shaders/reference-shots/index.json`. `current.se` and `current.vr` name the folder of the set to use.
2. Read `set.json` in that folder. Each view has its file name, what it checks, the console command that goes there, weather, hour and camera.
3. Take the same views with your build: freecam at the listed position (angles in radians), `set timescale to 0`, the listed weather and hour, the same resolution. In SE the game can replace the forced weather after travel, so read the weather back before each shot.
4. Compare by eye, or in blocks rather than single pixels: these are JPEG copies.
5. In a pull request, link images by commit instead of `main`, so the link keeps showing the same picture.

- A difference means "look at it", not "broken". Clouds, grass, water, animals and idle poses move between runs.
- Compare SE with SE and VR with VR. They use different saves, mods and cameras.
- The pictures come from one modded setup, listed in `MODS.md` in the folder of each current set. Another load order will differ everywhere, so there take your own before and after pictures of these views.
- Published images are never changed or deleted. A new approval adds a new folder and becomes the current set.

## Skyrim SE: current set `2026-12-31-1ef03b70c3`

Build: dev 1ef03b70c3. Taken 2026-12-31, approved 2026-12-31, 2560x1440.

- `rain-wall` switches between a blue and a brown ground tint from run to run, on one build. Don't judge a change by it alone.
- Taken on Skyrim SE 1.7.104, not 1.5.97.

Setup: [mods, pages and load order](se/2026-12-31-1ef03b70c3/MODS.md), [Open Shaders settings](se/2026-12-31-1ef03b70c3/settings.json), [mod list as JSON](se/2026-12-31-1ef03b70c3/mods.json).

![All Skyrim SE views](se/2026-12-31-1ef03b70c3/overview.jpg)

| View | What it checks | Go there | Weather, hour | Camera x, y, z, pitch, yaw |
|---|---|---|---|---|
| [whiterun-wall](se/2026-12-31-1ef03b70c3/whiterun-wall.jpg) | city wall, stream, grass, rock meshes; sun shadows | `coc WhiterunExterior01` | `fw 81a`, 12:00 | 18887.2, -11243.1, -3550.2, 0.3, 0.7854 |
| [whiterun-far](se/2026-12-31-1ef03b70c3/whiterun-far.jpg) | distant land and buildings, terrain shadows, haze | `coc WhiterunExterior01` | `fw 81a`, 12:00 | 18887.2, -11243.1, 549.8, 0.35, 1.5708 |
| [city-inside](se/2026-12-31-1ef03b70c3/city-inside.jpg) | city worldspace on borrowed land, roofs, dense objects | `cow WhiterunWorld 5 -1` | `fw 81a`, 12:00 | 22751.1, -2893.5, -1485.6, 0.35, 1.5708 |
| [stones-ground](se/2026-12-31-1ef03b70c3/stones-ground.jpg) | close ground: terrain blending, parallax, plants, contact shadows | `coc GuardianStones` | `fw 81a`, 12:00 | 3266.9, -59044.2, 1626.3, 0.55, 3.1416 |
| [shore-lake](se/2026-12-31-1ef03b70c3/shore-lake.jpg) | water, shore wetness, pine forest | `coc GuardianStones` | `fw 81a`, 12:00 | 3333.5, -59015.6, 4055.7, 0.45, 4.7124 |
| [first-person-sword](se/2026-12-31-1ef03b70c3/first-person-sword.jpg) | first-person arms and weapon; not in VR, which has no hands without a headset | `coc GuardianStones` | `fw 81a`, 12:00 | first person, sword drawn |
| [snow-college](se/2026-12-31-1ef03b70c3/snow-college.jpg) | snow, ice, sea, large architecture | `coc WinterholdExterior01` | `fw 81a`, 12:00 | 109886.6, 105940.2, -7491.1, 0.3, 0.7854 |
| [snow-town](se/2026-12-31-1ef03b70c3/snow-town.jpg) | snow on roofs and land, snowy trees | `coc WinterholdExterior01` | `fw 81a`, 12:00 | 109886.6, 105940.2, -7491.1, 0.3, 2.3562 |
| [reach-ruins](se/2026-12-31-1ef03b70c3/reach-ruins.jpg) | Dwemer stone and metal, steps, stream | `coc MarkarthExterior01` | `fw 81a`, 12:00 | -171077.2, 7146.8, -2908.0, 0.3, 3.927 |
| [reach-valley](se/2026-12-31-1ef03b70c3/reach-valley.jpg) | grass, rocks, distant cliffs | `coc MarkarthExterior01` | `fw 81a`, 12:00 | -171077.2, 7146.8, -2908.0, 0.3, 2.3562 |
| [rain-wall](se/2026-12-31-1ef03b70c3/rain-wall.jpg) | rain, wet surfaces, fog, overcast sky; a storm varies too much to compare | `coc WhiterunExterior01` | `fw c821f`, 12:00 | 18887.2, -11243.1, -3550.2, 0.1, 0.7854 |
| [night-wall](se/2026-12-31-1ef03b70c3/night-wall.jpg) | night: moon and stars, torch light on the wall | `coc WhiterunExterior01` | `fw 81a`, 23:00 | 18936.1, -11225.6, -4176.3, -0.1, 0.0 |
| [dragonsreach-hall](se/2026-12-31-1ef03b70c3/dragonsreach-hall.jpg) | interior: many lights, window light, wood and stone | `coc WhiterunDragonsreach` | interior, 12:00 | -448.0, -128.0, -168.0, 0.0, 0.0 |
| [player-front](se/2026-12-31-1ef03b70c3/player-front.jpg) | skin, hair, cloth and light on a person; not in VR, where the body has no pose without a headset | `coc WhiterunDragonsreach` | interior, 12:00 | -448, 0, -215, 0.03, 3.1416 |

## Skyrim VR: current set `2027-01-01-8a1a06c4bb`

Build: PR batch 8a1a06c4bb (17 PRs on dev 1d1939fa77). Taken 2027-01-01, approved 2027-01-01, 3704x2056.

Contains dev plus [PR 1898](https://github.com/alandtse/open-shaders/pull/1898), [PR 1900](https://github.com/alandtse/open-shaders/pull/1900), [PR 1901](https://github.com/alandtse/open-shaders/pull/1901), [PR 1902](https://github.com/alandtse/open-shaders/pull/1902), [PR 1903](https://github.com/alandtse/open-shaders/pull/1903), [PR 1904](https://github.com/alandtse/open-shaders/pull/1904), [PR 1907](https://github.com/alandtse/open-shaders/pull/1907), [PR 1908](https://github.com/alandtse/open-shaders/pull/1908), [PR 1909](https://github.com/alandtse/open-shaders/pull/1909), [PR 1910](https://github.com/alandtse/open-shaders/pull/1910), [PR 1911](https://github.com/alandtse/open-shaders/pull/1911), [PR 1912](https://github.com/alandtse/open-shaders/pull/1912), [PR 1913](https://github.com/alandtse/open-shaders/pull/1913), [PR 1914](https://github.com/alandtse/open-shaders/pull/1914), [PR 1915](https://github.com/alandtse/open-shaders/pull/1915), [PR 1917](https://github.com/alandtse/open-shaders/pull/1917), [PR 1918](https://github.com/alandtse/open-shaders/pull/1918).

- A test build: dev `1d1939fa77` with the pull requests above merged locally, so the build's own commit is not on GitHub. To be retaken on dev after they merge.
- Neural Rendering is off. Older VR sets have it on and differ in every view, so don't compare with them.
- Snow depth in `snow-town` and `snow-college` varies per game start.
- Both eyes are in each picture, left eye on the left.

Setup: [mods, pages and load order](vr/2027-01-01-8a1a06c4bb/MODS.md), [Open Shaders settings](vr/2027-01-01-8a1a06c4bb/settings.json), [mod list as JSON](vr/2027-01-01-8a1a06c4bb/mods.json).

![All Skyrim VR views](vr/2027-01-01-8a1a06c4bb/overview.jpg)

| View | What it checks | Go there | Weather, hour | Camera x, y, z, pitch, yaw |
|---|---|---|---|---|
| [whiterun-wall](vr/2027-01-01-8a1a06c4bb/whiterun-wall.jpg) | city wall, stream, grass, rock meshes; sun shadows | `coc WhiterunExterior01` | `fw 81a`, 12:00 | 19112.1, -11408.5, -3643.0, 0.3, 0.7854 |
| [whiterun-far](vr/2027-01-01-8a1a06c4bb/whiterun-far.jpg) | distant land and buildings, terrain shadows, haze | `coc WhiterunExterior01` | `fw 81a`, 12:00 | 19112.1, -11408.5, 457.0, 0.35, 1.5708 |
| [city-inside](vr/2027-01-01-8a1a06c4bb/city-inside.jpg) | city worldspace on borrowed land, roofs, dense objects | `cow WhiterunWorld 5 -1` | `fw 81a`, 12:00 | 23400.5, -3860.4, -1773.5, 0.35, 1.5708 |
| [stones-ground](vr/2027-01-01-8a1a06c4bb/stones-ground.jpg) | close ground: terrain blending, parallax, plants, contact shadows | `coc GuardianStones` | `fw 81a`, 12:00 | 3266.9, -59044.2, 1536.3, 0.55, 3.1416 |
| [shore-lake](vr/2027-01-01-8a1a06c4bb/shore-lake.jpg) | water, shore wetness, pine forest | `coc GuardianStones` | `fw 81a`, 12:00 | 3266.9, -59044.2, 3976.3, 0.45, 4.7124 |
| [snow-college](vr/2027-01-01-8a1a06c4bb/snow-college.jpg) | snow, ice, sea, large architecture | `coc WinterholdExterior01` | `fw 81a`, 12:00 | 108921.8, 102815.4, -8079.4, 0.3, 0.7854 |
| [snow-town](vr/2027-01-01-8a1a06c4bb/snow-town.jpg) | snow on roofs and land, snowy trees | `coc WinterholdExterior01` | `fw 81a`, 12:00 | 108921.8, 102815.4, -8079.4, 0.3, 2.3562 |
| [reach-ruins](vr/2027-01-01-8a1a06c4bb/reach-ruins.jpg) | Dwemer stone and metal, steps, stream | `coc MarkarthExterior01` | `fw 81a`, 12:00 | -171189.1, 7286.7, -3004.2, 0.3, 3.927 |
| [reach-valley](vr/2027-01-01-8a1a06c4bb/reach-valley.jpg) | grass, rocks, distant cliffs | `coc MarkarthExterior01` | `fw 81a`, 12:00 | -171189.1, 7286.7, -3004.2, 0.3, 2.3562 |
| [rain-wall](vr/2027-01-01-8a1a06c4bb/rain-wall.jpg) | rain, wet surfaces, fog, overcast sky; a storm varies too much to compare | `coc WhiterunExterior01` | `fw c821f`, 12:00 | 19112.1, -11408.5, -3643.0, 0.1, 0.7854 |
| [night-wall](vr/2027-01-01-8a1a06c4bb/night-wall.jpg) | night: moon and stars, torch light on the wall | `coc WhiterunExterior01` | `fw 81a`, 23:00 | 19112.1, -11408.5, -4243.0, -0.1, 0.0 |
| [dragonsreach-hall](vr/2027-01-01-8a1a06c4bb/dragonsreach-hall.jpg) | interior: many lights, window light, wood and stone | `coc WhiterunDragonsreach` | interior, 12:00 | -448.0, -128.0, -168.0, 0.0, 0.0 |

Older sets: [2026-12-26-564ab81e66](vr/2026-12-26-564ab81e66/overview.jpg)
