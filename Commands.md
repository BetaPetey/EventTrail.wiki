- `/eventtrail inspect`
- `/eventtrail lookup ...`
- `/eventtrail page <num>`
- `/eventtrail status`
- `/eventtrail maintenance status`

`/et` is a convenience alias for the same commands when no other mod has registered it. There is no rollback, undo, player-search or teleport command.

- `/eventtrail inspect` turns inspect mode on or off. While it is on, right-click a block with your main hand to see its history; that click does not also use or open the block. Crouch and right-click a block face to inspect the air position next to it; if that position is not air, the clicked block is inspected instead.
- `/eventtrail page <num>` shows another page of your latest lookup or inspect results. Pages start at 1.
- `/eventtrail status` is read-only. It reports whether EventTrail is recording, the storage state and the audit write backlog, without showing connection secrets.
- `/eventtrail maintenance status` is read-only and reports retention and database clean-up progress.

Inspect, lookups and pages are for players in the game. The server console can use the two status commands.

## Lookup

A lookup starts with a scope and then a time window; both are required, in that order:

- `radius:<blocks>` searches a cube around where you stand when you run the command: that many blocks in every direction, up and down included, in your current dimension. It can be 1 up to `lookup.maxRadiusBlocks`;
- `world:<dimension>` searches one loaded dimension, such as `minecraft:the_nether` (needs the world lookup permission);
- `global` searches all dimensions (needs the global lookup permission);
- `time:<duration>` is a whole number above 0 followed by `s`, `m`, `h`, `d` or `w`, such as `30m` or `7d`.

Optional filters, in any order: `player:`, `action:`, `block:`, `item:`, `entity:`, `name:` and `per-page:` (1 to 50; the default is 5, whatever `inspect.pageSize` is set to). Each option may be given once. Values within one `action:` list are ORed; all other filters are ANDed.

- `player:` matches one player name exactly, ignoring case.
- `action:` takes one action, or several separated by commas with no spaces.
- `block:` matches break, place and explosion entries whose block id or block name contains the value, ignoring case. `block:oak_log` therefore also matches stripped oak logs.
- `item:` matches entries whose item id or item name contains the value, ignoring case.
- `entity:` matches kill and death entries whose entity id or name contains the value, ignoring case.
- `name:` matches block and container entries by the exact, case-sensitive name the lookup shows for them; put the name in `"..."` if it contains a colon, or in `'...'` if the name itself contains a double quote. It cannot be combined with `entity:`, and an `action:` list used with it must include a block or container action.

The values of `block:`, `item:` and `entity:` may contain spaces: the words after them, up to the next option, are part of the value.

The actions are `break`, `place`, `container_open`, `container_closed`, `container_deposit`, `container_withdrawal`, `kill`, `death`, `drop`, `pickup` and `explosion`. Leaving out `action:` matches every action. Deposits and withdrawals are shown as Added Item and Removed Item. Action names ignore case, and a few longer forms such as `block_break` and `item_pickup` are also accepted.

An unknown option, an option given twice, or a lookup that is too long or too complex is refused with a message saying why.

### Examples

~~~
/eventtrail lookup radius:50 time:2h
/eventtrail lookup world:minecraft:overworld time:1d player:Steve
/eventtrail lookup global time:30m action:break per-page:50
/eventtrail lookup radius:25 time:4h block:minecraft:oak_log
/eventtrail lookup radius:50 time:1d name:"Oak Iron Chest"
/eventtrail lookup global time:1h action:container_deposit,container_withdrawal
~~~

Coordinates in lookup results can be clicked to teleport, for players with `command.eventtrail.teleport`. Each link is bound to the player who received it, works once, and lasts five minutes. A new lookup, another page of results, or turning inspect mode on or off ends the earlier links, and logging out clears them.