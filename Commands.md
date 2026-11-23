# Commands

Chat commands on XIVLegacy Server, typed in chat starting with `!`. Each needs a GM level; `!help` in game shows yours and the commands you have. Operators change any command's level in `settings/commands.toml` (see [[GM Guide]]).

| Level | Name |
| --- | --- |
| 0 | Player |
| 1 | Helper |
| 2 | GM |
| 3 | Senior GM |
| 4 | Admin |

Leave off `[name]` to use a command on yourself; below GM level, commands only work on yourself. Part of a name is enough (`!camp bent`), case and apostrophes don't matter (`!zone uldah`), and a typo gets a "did you mean". Start a message with `!!` to show a command without running it.

## Getting around

| Command | Who | Usage | What it does | Example |
| --- | --- | --- | --- | --- |
| `!zone` | Player | `!zone <zone id or name> [name]` | To a zone's spawn point, or beside its aetheryte. Part of a name is enough; apostrophes and case don't matter. Players move only themselves, and only to the cities, open fields, Mor Dhona and the open-world dungeons; GMs move anyone anywhere. | `!zone central shroud` |
| `!camp` | GM | `!camp [camp name] [name]` | To an aetheryte camp or gate by part of its name. On its own, lists the camps. | `!camp bearded rock` |
| `!warp` | GM | `!warp <x> <y> <z>  ·  !warp <zone> <x> <y> <z> [name]` | To exact coordinates. | `!warp 133 -444 39.5 191` |
| `!cutscene` | GM | `!cutscene <name>  ·  !cutscene stop` (also `!cs`) | Plays a client cutscene where you stand, from any zone; the scene brings its own setting. Names are on the Reference site's Cutscenes page. | `!cutscene man50250` |
| `!goto` | GM | `!goto <name>` | To where someone is. | `!goto Questria Redwind` |
| `!bring` | GM | `!bring <name>` | Someone to where you are. | `!bring Raya Senna` |
| `!bringall` | Senior GM | `!bringall` | Everyone online to where you are. | `!bringall` |
| `!send` | GM | `!send <name> to <name>` | One player to another. | `!send Raya Senna to Questria Redwind` |
| `!return` | GM | `!return [name]` | Back to where the last command moved them from. | `!return` |
| `!up / !down` | GM | `!up [yalms] [name]` | Straight up or down, 5 yalms unless you say. | `!up 10` |
| `!home` | Player | `!home [name]` | To their home point, revived if knocked out. Also `!homepoint`. Players use it on themselves; GMs on anyone. | `!home` |
| `!gmcottage` | GM | `!gmcottage [name]` | To the GM Cottage (zone 201), in its sunken living room. Also `!gmhome`. | `!gmcottage` |
| `!posfix` | Player | `!posfix <name>` | To their home city. Works on offline characters, for someone who can't log in. Players can name any character on their own account; GMs anyone. | `!posfix Raya Senna` |
| `!pos` | Player | `!pos [name]` | Where someone is: zone, coordinates, and the !warp that comes back. Also `!where`. Players see only themselves. | `!pos` |
| `!speed` | GM | `!speed <multiplier> [name]` | Run faster or slower; 1 is normal. Also `!fixspeed`. | `!speed 3` |
| `!dismount` | Player | `!dismount [name]` | Off the chocobo; also ends a chocobo rental early. Players use it on themselves. | `!dismount` |

## Looking after players

| Command | Who | Usage | What it does | Example |
| --- | --- | --- | --- | --- |
| `!endevent` | GM | `!endevent [name]` | Frees someone held by a conversation, cutscene or menu. Also `!release`. | `!endevent Raya Senna` |
| `!revive` | GM | `!revive [name]` | Brings someone back from KO. Also `!raise`. | `!revive` |
| `!wake` | Player | `!wake [name]` | Wakes someone who is resting or stuck in a dream. Players use it on themselves. | `!wake` |
| `!jail` | GM | `!jail <First Last> [cell] [reason]` | Holds someone in Mordion Gaol: no commands, only /say, and they're put back if they leave. | `!jail Raya Senna 1 spamming shout` |
| `!pardon` | GM | `!pardon <name>` | Releases someone from the gaol to their home city. | `!pardon Raya Senna` |
| `!logoff` | Senior GM | `!logoff <name>` | Disconnects someone. | `!logoff Raya Senna` |
| `!announce` | Senior GM | `!announce <message>` | A message to everyone online. | `!announce Restarting in 5 minutes` |
| `!getid` | GM | `!getid` | What you have targeted: actor id, class, name and position. | `!getid` |
| `!togglegm` | GM | `!togglegm [name]` | The GM icon over your head on or off. Shows from GM level 2, on by default. | `!togglegm` |
| `!setgm` | Admin | `!setgm <level 0-4> <name>` | Sets the GM level of a character's account. Nobody can grant above their own level. Also `!promote`. | `!setgm 2 Raya Senna` |
| `!die` | Senior GM | `!die [name]` | KOs someone. Also `!kill`. | `!die` |

## Items and gil

| Command | Who | Usage | What it does | Example |
| --- | --- | --- | --- | --- |
| `!additem` | Senior GM | `!additem <item id> [quantity] [name]` | Gives items by catalog id. Also `!giveitem`. | `!additem 3020001 5` |
| `!delitem` | Senior GM | `!delitem <item id> [quantity] [name]` | Takes items away. | `!delitem 3020001 1` |
| `!hasitem` | GM | `!hasitem <item id> [name]` | How many of an item someone has. | `!hasitem 3020001` |
| `!addkeyitem / !delkeyitem` | Senior GM | `!addkeyitem <key item id> [name]` | Gives or takes a key item. Also `!givekeyitem`. | `!addkeyitem <key item id>` |
| `!haskeyitem` | GM | `!haskeyitem <key item id> [name]` | Whether someone has a key item. | `!haskeyitem <key item id>` |
| `!givegil` | Senior GM | `!givegil <amount> [name]` | Adds gil. | `!givegil 1000` |
| `!setgil / !takegil` | Senior GM | `!setgil <amount> [name]` | Sets gil to an amount, or takes some away. | `!setgil 5000` |
| `!giveexp` | Senior GM | `!giveexp <amount> <class id> [name]` | Experience for a class. | `!giveexp 5000 2` |

## Quests and progress

| Command | Who | Usage | What it does | Example |
| --- | --- | --- | --- | --- |
| `!addquest / !completequest / !delquest` | Senior GM | `!addquest <quest id> [name]` | Starts, completes or abandons a quest. | `!addquest 110001` |
| `!setseq` | Admin | `!setseq <quest id> <sequence> [name]` | Moves a quest to a sequence step, for testing. | `!setseq 110001 10` |
| `!addtitle` | Senior GM | `!addtitle <title id> [name]` | Sets a title. | `!addtitle 1` |
| `!addeffect` | Senior GM | `!addeffect <status id> [seconds] [name]` | Applies a status effect, 60 seconds unless you say. | `!addeffect <status id> 120` |
| `!addallaetherytes` | Senior GM | `!addallaetherytes [name]` | Attunes to every aetheryte (1.0's take on FFXI's !addallmaps). | `!addallaetherytes` |
| `!sethome` | Senior GM | `!sethome <aetheryte id> [name]` | Sets someone's home point. | `!sethome 1280002` |
| `!joingc / !setgcrank / !addgcseals` | Senior GM | `!joingc <company> [name]` | Grand Company membership, rank and seals. | `!addgcseals 1 1000` |
| `!accruerest` | Senior GM | `!accruerest <minutes> [name]` | Adds rested experience time. | `!accruerest 60` |
| `!issuechocobo / !rentchocobo` | Senior GM | `!issuechocobo <appearance> <chocobo name> [name]` | A chocobo of their own, or a rental. | `!rentchocobo 30` |
| `!hireretainer / !dismissretainer / !listretainers` | Senior GM | `!hireretainer <retainer id> [name]` | Retainers. | `!listretainers` |
| `!setsleeping / !dream` | Senior GM | `!setsleeping [name]` | Inn rest and dreams. | `!dream 1` |

## The world around you

| Command | Who | Usage | What it does | Example |
| --- | --- | --- | --- | --- |
| `!setmusic` | Player | `!setmusic <music id or name> [name]` | Plays a music track for yourself until you log out. GMs: no name plays it for everyone in your zone, `world` for everyone online, a name for that player. `!setmusic list` shows named tracks, `!setmusic off` goes back to the area's music. Also `!music`. | `!setmusic 20` |
| `!myweather` | Player | `!myweather <weather id or clear, snow, dalamud, off>` | Weather only you see, until you change zones. | `!myweather snow` |
| `!mydalamud` | Player | `!mydalamud <0-7, hide or off>` | Dalamud at a chosen size, only for you, until you change zones. `off` goes back to your story's size. | `!mydalamud 7` |
| `!setweather` | GM | `!setweather <weather id>` | The weather for everyone in your zone. | `!setweather <weather id>` |

## Server

| Command | Who | Usage | What it does | Example |
| --- | --- | --- | --- | --- |
| `!help` | Player | `!help` | The commands you can use, and your GM level. | `!help` |
| `!who` | Player | `!who` | How many zones are loaded. | `!who` |
| `!version` | Player | `!version` | The server version. Also `!ver`. | `!version` |
| `!reload` | Admin | `!reload` | Reloads the Lua scripts without a restart. Also `!reloadglobal`. | `!reload` |
| `!talkto / !pushtrigger` | Admin | `!talkto <actor class id> [name]` | Starts an NPC's event or trigger from the server, for testing. | `!talkto 1000042` |

*This page is generated from the server's command list; the shipped levels are in `settings/default/commands.toml`.*
