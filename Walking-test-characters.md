# Walking test characters

Use this when a test needs a character at a spot by walking there: reaching an NPC, crossing a gate or zone line, or checking a route. `tools/nav/go.py` plans a route and the test client walks it by itself. Don't hand-steer with `key` lines, and don't use `!warp`. Added in [#385](https://github.com/tagban/xivlegacy-server/pull/385) (server) and [launcher #58](https://github.com/tagban/xivlegacy-launcher/pull/58) (client).

```bash
export XIV_CLIENT="/path/to/FINAL FANTASY XIV 1.23b"   # the install collision is read from
export XIVNAV_RIG=/path/to/rig                          # c<who>/xiv.fifo, c<who>/client.log, logs/map.log
python3 tools/nav/go.py 209 -86 322 --near 2            # Ul'dah: Gold Court -> Amajina & Sons
python3 tools/nav/go.py 170 34.8 -480.5 --near 3 --via -52.5 -12   # out the Gate of Nald to Camp Black Brush
```

The last line it prints is `arrived at X Y Z (D from the goal) in N s, P plan(s)`, or why it stopped.

## What you need

- A test client built from launcher `main` (with #58 or later), started with `XIVLEGACY_CONTROL=<rig>/c<who>/xiv.fifo` and `XIVLEGACY_NOAUDIO=1`, with its output going to `<rig>/c<who>/client.log`.
- The map server's log at `<rig>/logs/map.log`. go.py reads the server's last position from it to find the player in the client's memory.
- Your own 1.23b install. Nothing from the game is stored in the repository: the planner reads collision at run time through `tools/terrain/xivterrain.py`.

## Options

| Option | Meaning |
| --- | --- |
| `ZONE X Z` | The map to plan on, and the goal. A city's map includes its field and the other way round, so to walk out of Ul'dah, plan on 170 (Central Thanalan). |
| `--near N` | Arrived when within N yalms of the goal (default 1.5). |
| `--via X Z` | Walk through this spot first. Can be repeated. Use it to go through a particular gate. |
| `--y Y` | Which floor, when the goal has more than one. |
| `--tries N` | Plans before giving up (default 8). |
| `--forget` | Clear the spots this zone has learned to avoid. |
| `--who A` | Which client of the rig (`c<who>/`), default A. |
| `--rig DIR` | The rig folder, in place of `$XIVNAV_RIG`. |

To see a route without walking it, run `nav.py plan ZONE SX SY SZ TX TZ`. To list the walkable heights at a spot, run `nav.py floor ZONE X Z`.

## Traps

- **Placing a character by database:** set `destinationZoneId` as well as `currentZoneId` and `positionX/Y/Z`, then log in. With a stale destination the client loads the wrong map, and the character walks a black void.
- **After a GM `!warp`:** don't walk straight away. The camera can come loose from the player, and W then runs one fixed way. Log in at the spot instead.
- **First plan in a zone:** it builds the zone's grid, which takes 20–30 s. After that it's cached in `$XIVNAV_CACHE` (default `~/.cache/xivlegacy/nav`), which is safe to delete.
- **Ul'dah's market:** counters and stalls aren't in the collision data, so walks there plan again several times. go.py remembers where walks got stuck (per zone, in the cache). Spots that keep sticking belong in `closed` in `tools/nav/zones.json`.
- **Limsa's Procession of Terns:** the collision data has no floor there. `tools/nav/walked.txt` fills it in from positions our own test characters walked.

## Tested routes (2026-11-24, no manual help)

| Route | Time | Plans |
| --- | --- | --- |
| Ul'dah: Gold Court → Amajina & Sons | 153–234 s | 3–6 |
| Ul'dah → Gate of Nald → Camp Black Brush | 208 s | 4 |
| Limsa: Bulwark Hall → Procession of Terns → Zephyr Gate | 93 s | 1 |
| Gridania: Carline Canopy → Blue Badger Gate | 34 s | 1 |

Planner details (offsets and how they were checked, what the collision data is missing) are in [tools/nav/README.md](https://github.com/tagban/xivlegacy-server/blob/develop/tools/nav/README.md). The client commands (`walkto`, `walkpath`, `walkstop`, `walkwhere`) are described in the launcher's [tests/walk.c](https://github.com/tagban/xivlegacy-launcher/blob/main/tests/walk.c).
