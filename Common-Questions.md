**Can EventTrail roll back or restore changes?**
No. EventTrail records and looks up history; it has no rollback, undo or restore command. Use normal server and world backups for that. With SQLite, the log is in the world folder. Before you put back an older world, look up what you need: afterwards, the game shows only the entries from the backup and new ones. Then stop the server and move the whole current world folder to another place. Never unpack the backup over it. The steps are under "Putting back an older world" on [[Storage]].

**Do players need to install it?**
No. It runs on the server only.

**Who can use the commands?**
Operators of level 3 or higher, by default. With LuckPerms, nobody until you give them the permission, not even operators. See [[Permissions]].

**Why are hopper, pipe or other automatic item moves not shown?**
EventTrail records only container moves it can tie to a player. What hoppers, pipes and machines move by themselves isn't logged.

**Why does `block:oak_log` not show stripped oak logs?**
A value without quotes is one exact ID. Use `*` to find more: `block:*oak_log` also finds stripped and dark oak logs. For a name, use quotes: `block:"Oak Log"`.

**Why does `/et` not work?**
Another mod registered `/et` first, so EventTrail leaves it alone and logs a warning. Use `/eventtrail` instead.

**Why does a lookup refuse my time window?**
On servers that set `lookup.maxDaysWithoutExtendedPermission` above 0, longer windows need `command.eventtrail.lookup.extended`. See [[Permissions]]. A window of more than 365 days is always refused. A long window or a wide search can also be refused as too large or complex. Use a shorter time, a smaller area or fewer filters. With `global` and `block:`, `item:`, `entity:` or `mod:`, 90 days is the most; with several of these filters, it can be less.

**Why does EventTrail refuse to start with MySQL or PostgreSQL?**
Check `database.serverId` first: it must be set for MySQL and PostgreSQL, even on a single server. If it's missing, the whole Minecraft server doesn't start. If the server runs but its log says `AUDIT LOGGING DISABLED`, see [[When Recording Stops]], and check the connection and TLS settings on the [[Storage]] page.

**Why did the database not get smaller after old entries were removed?**
Removing entries does not always shrink the files at once. `/eventtrail purge shrink`, from the server console, gives the freed space back, as far as the database can. See "Keeping and removing old entries" on the [[Storage]] page.

**What if the console says `AUDIT LOGGING DISABLED`?**
See [[When Recording Stops]].
