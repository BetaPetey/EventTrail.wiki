- `/eventtrail inspect`
- `/eventtrail lookup ...`
- `/eventtrail page <num>`
- `/eventtrail status`
- `/eventtrail maintenance status`
- `/eventtrail purge ...` (server console or RCON only)

`/et` is a convenience alias for the same commands when no other mod has registered it. There is no rollback, undo, player-search or teleport command.

- `/eventtrail inspect` turns inspect mode on or off. While it is on, right-click a block with your main hand to see its history; that click does not also use or open the block. Crouch and right-click a block face to inspect the air position next to it; if that position is not air, the clicked block is inspected instead. Inspect shows the newest 100 entries of a block; use a lookup for older ones.
- `/eventtrail page <num>` shows another page of your latest lookup or inspect results. Pages start at 1.
- `/eventtrail status` is read-only. It reports whether EventTrail is recording, the storage state and how many entries still wait to be saved, without showing connection secrets.
- `/eventtrail maintenance status` is read-only and reports retention and database clean-up progress.
- `/eventtrail purge` deletes old entries; see [Purge and shrink](#purge-and-shrink).

Inspect, lookups and pages are for players in the game. The server console can use the two status commands and purge.

## Lookup

A lookup starts with a scope and then a time window; both are required, in that order:

- `radius:<blocks>` searches a cube around where you stand when you run the command: that many blocks in every direction, up and down included, in your current dimension. It can be 1 up to `lookup.maxRadiusBlocks`;
- `world:<dimension>` searches one dimension, such as `minecraft:the_nether` (needs the world lookup permission);
- `global` searches all dimensions (needs the global lookup permission);
- `time:<duration>` is a whole number above 0 followed by `s`, `m`, `h`, `d` or `w`, such as `30m` or `7d`. More than 365 days is refused.

Optional filters, in any order: `player:`, `action:`, `block:`, `item:`, `entity:`, `mod:` and `per-page:` (1 to 50; the default is 5, whatever `inspect.pageSize` is set to). Each option may be given once. `action:`, `block:`, `item:`, `entity:` and `mod:` take one value or several separated by commas. An entry has to match one value of each filter you give, and every filter.

- `player:` matches one player name exactly, ignoring case. An entry keeps the name the player had at that time. So after a player changes their name, search for the old name to find older entries. If somebody else has taken that name since, the search shows the entries of both.
- `action:` takes one action, or several separated by commas with no spaces.
- `block:` finds only blocks: broken, placed, blown up, and containers that were opened or closed, for example `block:mekanism:crusher`. A name in quotes, such as `block:"Crusher"`, also finds what was taken from or added to a container with that name; an ID doesn't.
- `item:` finds everything with that ID: what was taken, added, dropped, picked up or used, and the weapon of a kill or death. It also finds the item as a block: broken, placed or blown up, and opened or closed. For example, `item:minecraft:chest` shows who took a chest and who opened one. It works when the block has another ID, too: `item:minecraft:redstone` also finds placed redstone.
- `entity:` matches the victim, the killer or what the killer used to do it (such as an arrow) in kill and death entries.
- `mod:` finds everything from one mod, also its containers when somebody opened or closed them. It takes the mod's ID, such as `mekanism` or `ae2`, or `minecraft` for the game itself. An item that was taken or added is found by the item's own mod, not by the container's: if Alex takes iron from a Mekanism Crusher, `mod:mekanism` finds that Alex opened and closed it, but not the iron. Tab lists the installed mod IDs.

You can write the values of `block:`, `item:` and `entity:` in two ways:

- **An ID, without quotes, is exact.** `minecraft:oak_log` is that ID only, and `oak_log` is that ID in any mod. Neither finds stripped oak logs. Only `item:` goes a little further: it also finds the item's own block if that has another ID, such as placed redstone or a torch on a wall. In an ID with its mod, and in `mod:`, capitals don't matter: `item:Mekanism:Crusher` works, too. An ID without its mod is lowercase.
- **A name goes in quotes**, `"..."` or `'...'`, and may contain spaces. It is the whole name, ignoring case: the thing's normal name or the name it was logged with. For deposits, withdrawals and weapons, only the item's normal name counts, not a name given at an anvil. The same goes for the blocks that `item:` finds: to find a chest by the name a player gave it, use `block:`. For what's put into or taken out of a container, only the container's name that the entry shows counts, and one block can have two. A chest that a player named Loot is usually "Loot" when it's opened or closed, and "Chest" when something is put in or taken out. `block:"Loot","Chest"` finds both.

`*` stands for any text, in IDs and in names: `block:*_log`, `item:"diamond*"`. It does not work in `mod:`. A name with `*` that fits more than 128 blocks, items or mobs is refused; type more of it.

**Suggestions while you type.** Behind `item:`, `block:` and `entity:`, the chat suggests IDs from the game and from every installed mod. You don't have to know the mod's name: if Alex types `item:crusher`, `mekanism:crusher` is suggested, too. The best match comes first. At most 30 are shown, so type one more letter if yours isn't there. It also works after a comma: `item:minecraft:chest,crusher`. All values of one filter together can be up to 160 characters long. Beyond that, nothing more is suggested, and the lookup is refused as too large or complex. `*` saves room: `item:minecraft:*_sword` finds every sword of the game. If you've begun a name in quotes, picking a suggestion puts in the ID instead. IDs of a mod you've removed aren't suggested, but you can still type them.

The old `name:` filter was removed. Use `block:`, `item:` or `entity:` with the name in quotes.

The actions are `break`, `place`, `container_open`, `container_closed`, `container_deposit`, `container_withdrawal`, `kill`, `death`, `drop`, `pickup`, `use` and `explosion`. Leaving out `action:` matches every action. Opening or closing a screen that holds no items, such as Ender IO's Capacitor Bank or Draconic Evolution's Celestial Manipulator and Energy Core, gives no entry. Deposits and withdrawals are shown as "added" and "took". At a trash can it says "put", with (trash). "Destroyed" means that the items were lost; with (inventory full), because there was no room for them. A `use` entry is an arrow or firework used in a bow or crossbow; (none taken) means that it cost nothing, as in Creative or with Infinity. Action names ignore case, and a few longer forms such as `block_break` and `item_pickup` are also accepted.

An unknown option, an option given twice, or a lookup that is too long or too complex is refused with a message saying why.

A search of the whole server (`global`) with one of `block:`, `item:`, `entity:` and `mod:` can reach back 90 days at most; with several of them, it can be less. For a longer time, use `radius:`, or `world:` with only one of them. If a lookup is refused as too large or complex, use a shorter time, a smaller area or fewer filters.

If a search runs out of time, what you see depends on the search:

- Most searches then show no entries and say that they didn't finish: "EventTrail search did not finish (30 s time limit), so no results are shown. This does NOT mean nothing happened."
- Some searches show what they found so far and say how far back they got: "searched back to ... only; older rows NOT searched". An entry from exactly that second can be missing, too. These are searches with `mod:`, with a name in quotes that begins with `*`, or for a player name with letters outside a to z, such as accented ones. If the time was up before such a search could check a single entry, it shows no entries, like the others.

Try again with a shorter time, such as `time:1d`, or a smaller area. With `item:` and `block:`, adding an action helps, too, for example `action:break`. On MySQL, a shorter time helps most in a very large log; a smaller area helps less there. The time limit is 30 seconds by default (`database.queryTimeoutSeconds`). It counts for each step of a search, not for the whole search, so a search can take a minute or more.

An empty result isn't proof that nothing happened: the newest entries may not be saved yet, and some actions aren't logged (see [[Known Limits]]).

### Examples

~~~
/eventtrail lookup radius:50 time:2h
/eventtrail lookup world:minecraft:overworld time:1d player:Alex
/eventtrail lookup global time:30m action:break per-page:50
/eventtrail lookup radius:25 time:4h block:minecraft:oak_log,birch_log
/eventtrail lookup radius:50 time:1d block:"Oak Iron Chest"
/eventtrail lookup global time:1h item:"Diamond Sword" mod:minecraft
/eventtrail lookup global time:1h action:container_deposit,container_withdrawal
~~~

Coordinates in lookup and inspect results can be clicked to teleport, for players with both `command.eventtrail.lookup` and `command.eventtrail.teleport`. Each link is bound to the player who received it, works once, and lasts five minutes. A new lookup, another page of a lookup, or turning inspect mode on ends the earlier links, and logging out clears them.

The teleport tries the exact spot first, then the top of the block that's there, even if it's the highest block of the world. If neither is safe, it takes the nearest safe spot within 8 blocks and says so: "No safe spot at 12,-60,-8. Teleported you to the nearest one: 14,-60,-7." In the Nether, spots on the same side of the bedrock roof come first. It doesn't put you in or on lava, fire, magma, a cactus or powder snow, or where you'd fall. If there's no dry spot within 8 blocks, you can arrive in water, even deep under it. If there's no safe spot within 8 blocks, you stay where you are.

Point at an item's name in a result to see its ID. If the item's extra details, such as enchantments, weren't saved or can't be read, it normally says so there. That concerns only these details, not the rest of the line.

## Purge and shrink

These commands run only from the server console or RCON. No player can use them, whatever their operator level or permissions. Back up your database first: deleted entries cannot be restored. Check the server's clock, too: if it's ahead, a purge deletes entries too early.

- `/eventtrail purge` deletes every entry on this server older than `retention.days`. `/eventtrail purge <days>` uses that number of days instead (1 to 36500). When `retention.days` is 0, give a number of days. This only asks the question; nothing is deleted yet. A purge deletes entries only. The names of the players, worlds, blocks, items and mobs in them stay in the database.
- `/eventtrail purge confirm <days>` starts the purge. Give the same number of days as the question shows. The purge runs in small steps in the background and tells you when it ends.
- `/eventtrail purge shrink` gives the freed space back to the disk, as far as the database can. Its last message has the size before and after. Deleting entries doesn't make a MySQL or PostgreSQL database smaller by itself; with SQLite, EventTrail gives back only part of the space on its own, and on Linux with an ARM processor none. The command first shows the size now and how much free space it needs. On SQLite it doesn't start without enough free disk space and enough free memory: about as much memory as the database will have after the shrink, plus 256 MiB.
- `/eventtrail purge shrink confirm` starts the shrink on SQLite. On MySQL and PostgreSQL it asks you to check the database server's free disk space, and `/eventtrail purge shrink confirm-space` starts it.

Type each confirm within 60 seconds, in the same place you asked: the console or RCON. For example:

~~~
/eventtrail purge 90
/eventtrail purge confirm 90
~~~

A purge confirm with another number of days, or without one, deletes nothing. It also uses up the question, so type `/eventtrail purge <days>` again. Only the last question counts: one for the console, and one for all RCON connections together. For example, Alex asks for 90 days over RCON, and Bea then asks for 30. When Alex types `/eventtrail purge confirm 90`, nothing is deleted. The confirms of a shrink take no days.

Over RCON, only the immediate reply to each command comes back. The size a shrink measures, and the message at the end of a purge or shrink, usually don't. The end of each is in the server log, so run a shrink from the server console.

While a shrink runs, new entries wait in the disk spool and are written afterwards, so it doesn't start while the spool is off. On SQLite and PostgreSQL, a lookup may have to wait. After about 30 seconds (with the default settings), the lookup gives up and says that the search did not finish. Search again when the shrink is done. When several servers share one MySQL or PostgreSQL database, a shrink affects them all. On PostgreSQL, don't start or restart one of these servers while a shrink runs: its start hangs, and Minecraft may end it after about a minute with a crash report. Start it again when the shrink is done. Run a shrink when the server is quiet.
