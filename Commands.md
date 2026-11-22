- `/eventtrail inspect`
- `/eventtrail lookup ...`
- `/eventtrail page <num>`
- `/eventtrail status`
- `/eventtrail maintenance status`

`/et` is a convenience alias for the same commands when no other mod has registered it. There is no rollback, undo, player-search or teleport command.

- `/eventtrail inspect` turns inspect mode on or off. While it is on, right-click a block to see its history. Crouch and right-click a block face to inspect the air position next to it. `/eventtrail page <num>` shows more pages.
- `/eventtrail status` is read-only. It reports whether EventTrail is recording, the storage state and the audit write backlog, without showing connection secrets.
- `/eventtrail maintenance status` is read-only and reports retention and database clean-up progress.

## Lookup

A lookup starts with a scope and then a time window; both are required, in that order:

- `radius:<blocks>` searches around where you stand when you run the command, up to `lookup.maxRadiusBlocks`;
- `world:<dimension>` searches one dimension (needs the world lookup permission);
- `global` searches all dimensions (needs the global lookup permission);
- `time:<duration>` is a whole number followed by `s`, `m`, `h`, `d` or `w`.

Optional filters, in any order: `player:`, `action:`, `block:`, `item:`, `entity:`, `name:` and `per-page:` (1 to 50; the default is 5). Each option may be given once. Values within one `action:` list are ORed; all other filters are ANDed.

The actions are `break`, `place`, `container_open`, `container_closed`, `container_deposit`, `container_withdrawal`, `kill`, `death`, `drop`, `pickup` and `explosion`. Leaving out `action:` matches every action. Deposits and withdrawals are shown as Added Item and Removed Item.

`block:` matches a block type. `name:` matches block and container rows by the exact, case-sensitive name the lookup shows for them; put the name in `"..."` or `'...'` if it contains a colon or a quote.

### Examples

~~~
/eventtrail lookup radius:50 time:2h
/eventtrail lookup world:minecraft:overworld time:1d player:Steve
/eventtrail lookup global time:30m action:break per-page:50
/eventtrail lookup radius:25 time:4h block:minecraft:oak_log
/eventtrail lookup radius:50 time:1d name:"Oak Iron Chest"
/eventtrail lookup global time:1h action:container_deposit,container_withdrawal
~~~

Coordinates in lookup results can be clicked to teleport, for players with `command.eventtrail.teleport`. The link is short-lived and bound to the player who received it.