EventTrail is in alpha. It doesn't log everything yet, and in a few known cases an entry can be wrong. This page has the most important ones. Did you find something else? [Report it on GitHub](https://github.com/BetaPetey/EventTrail/issues/new?template=bug_report.yml).

## When an entry can be wrong

Look twice before you blame someone:

- **A script did it.** If a server script or another mod breaks, moves or shoots something in a player's name, the log names that player. The same can happen when Pixelmon runs a command as a test, for example at an NPC.
- **"(store not verified)".** EventTrail saw what left or reached the player's inventory, but it couldn't check the block. That's normal at many blocks. The item or the number can be wrong if a script moved items in the same click, or if an item broke or was used up in that click.
- **The number is too high.** If someone orders two forms of one material together with Create, such as Iron Ingots and Iron Nuggets out of a compacting drawer, the log can show too many of both.
- **One item, two entries.** This can happen at Create Ore Excavation's drilling machine, Ecologics' Pot and Cobblemon's Fossil Analyzer.
- **The block next to it.** At connected Mechanical Crafters, at a double chest behind Quark's Glass Item Frame, and in rare cases behind a storage controller, the log can name a neighboring block.
- **"Placed" by someone who didn't build it.** When a click turns one block into another, the log says that the player placed the new one, for example when you strip a log or use Create's wrench. It can also happen when someone switches on Draconic Evolution's Energy Core, breaks one block of an Immersive Engineering machine, stops a machine from a Create add-on, or clicks a Dragon Egg.
- **A machine reacts to a click.** If your click sets off a machine in the same moment, such as an AE2 Formation Plane or a Modular Router, the blocks it places or breaks can be logged as yours.
- **Backpack upgrades.** With a Tool Swapper Upgrade, punching a drawer can log your tools as put in and taken out. With a Void Upgrade, the log can say that something went into the backpack although it was destroyed.
- **Weapons.** With mods that let you strike with your off hand, a kill can name the wrong weapon. A mod's own explosive can show up as TNT.
- **Supplementaries before 3.9.8.** The log can name the wrong player for a cannon's shot. Update the mod.
- **A wrong clock.** The log uses the server's clock. If the clock is wrong, so are the times.
- **A moved or restored database.** If a server keeps running meanwhile, entries can name the wrong player. Follow the steps on [[Storage]].

## What isn't logged

**In Minecraft itself:**

- what you do at a Crafting Table, an Anvil and the other workstations, and trading with villagers
- what hoppers, pipes, machines and commands do by themselves
- opening a door, pressing a lever, and other changes where the block stays the same block
- fire that spreads, water and lava that flow, and sand that falls
- a mob that you hit and that then dies from a fall, lava or fire, and what your pet kills
- placing a boat, a minecart, an armour stand, an item frame or a painting

**With mods:**

- Items in some mods' screens. The log then shows only that you opened it, with "(items not tracked)", or nothing at all.
- Many actions on flying ships, and getting your things back out of a grave.
- What you do in a mod version that EventTrail doesn't know. `/eventtrail status` can then say "off" at that mod.
- Items you move in new modded machines, once players have opened more than about 100 different ones. A restart helps.
- The item in your hand when you right-click with Restock from AE2 Wireless Terminals switched on.
- With Sophisticated Backpacks, Quark or Applied Energistics 2, a player can keep a take out of the log on purpose. `/eventtrail status` counts such clicks under "Container actions not recorded since server start".

What's missing in each big mod is on [[Supported Mods]].

## Database and lookups

- After a crash or a power cut, the newest entries can be missing.
- If the disk is full, another program locks the database, or the connection breaks in the middle of a save, the entries of that save can be missing: at most 100, or one large action, each time.
- If "Pending writes" or "Disk spool" in `/eventtrail status` keeps growing, the database is blocked or can't be reached. Fix that first. If saving doesn't go on after that, restart the Minecraft server.
- If the database can't be reached when the server starts, nothing is recorded until you restart the server. See [[When Recording Stops]].
- With a connection pooler or a similar program between EventTrail and PostgreSQL, entries can be stored twice. Connect directly.
- If several servers share one database, don't start one of them while a shrink runs. It can hang, or run without recording.
- Entries older than 90 days are deleted, unless you change `retention.days`. If the server was off for a long time, or its clock is wrong, that can happen at the next start. [[Storage]] says how to keep them.
- At a double chest, inspect both halves.
- A search with `block:` or `mod:` finds that a container was opened, but often not what was taken out of it. Search for the item, too.
- MySQL has had smaller tests than SQLite and PostgreSQL so far.

Before you use MySQL or PostgreSQL, read the rules on [[Storage]].