# GM Guide

## GM levels

Every account has a GM level, shared by all its characters:

| Level | Name | Gets, by default |
| --- | --- | --- |
| 0 | Player | `!help`, `!who`, `!version` |
| 1 | Helper | the same; give helpers commands by lowering them to 1 |
| 2 | GM | moving and looking after players: `!zone`, `!camp`, `!goto`, `!bring`, `!jail`, `!endevent` |
| 3 | Senior GM | changing characters and reaching everyone: items, gil, quests, `!announce`, `!logoff` |
| 4 | Administrator | `!setgm`, `!reload`, quest debugging, and any command not listed |

**The first administrator:** the map server's console isn't limited. With `host.sh` or `run-all.sh`:

```sh
echo "setgm 4 Your Name" > logs/map-server.gm.fifo
```

After that, `!setgm <level> <name>` in game. Nobody can grant a level above their own.

**Changing who gets a command:** put the change in `settings/commands.toml` (only what differs from `settings/default/commands.toml`) and restart. For example, to let every player teleport to camps:

```toml
[levels]
camp = 0
```

`target_others` (2 by default) is the level needed to aim a command at someone else.

## The GM tag

GMs (level 2 and up) show the GM icon over their head. `!togglegm` turns it off and on.

## Mordion Gaol

`!jail <First Last> [cell] [reason]` holds a character in a gaol cell until `!pardon <name>`:

- they log in in their cell, and any teleport, script or GM command that would take them out sends them back;
- they can't use commands, and only `/say` reaches anyone.

`!pardon` sends them to their home city. The cells are in `settings/jail.toml`; the shipped file has one (2, 2, 2). To add cells, stand in each one, use `!pos`, and list them in order:

```toml
[[cells]]
x = 2.0
y = 2.0
z = 2.0
```

Where you arrive in the gaol has depended on the zone you came from (from Gridania the stone cells, from Limsa Lominsa a dark cave), so check each cell from more than one place.

## Helping stuck players

| Problem | Command |
| --- | --- |
| Frozen in a conversation, cutscene or menu | `!endevent <name>` |
| Can't log in where they are | `!posfix <name>` (works offline) |
| Stuck in a wall or under the floor | `!up <yalms> <name>`, or `!return <name>` after a command moved them |
| Lost | `!pos <name>`, then `!goto <name>` |

## Chat

- Leading spaces are ignored, so ` !help` still runs.
- `!!zone gridania` shows "!zone gridania" to everyone without running it.
- The two places in the client's auto-translate menu (Tab → Places), Limsa Lominsa and Central Shroud, work in `!zone`.
