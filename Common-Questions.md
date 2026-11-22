**Can EventTrail roll back or restore changes?**
No. EventTrail records and looks up history; it has no rollback, undo or restore command. Use normal server and world backups for that.

**Do players need to install it?**
No. It runs on the server only.

**Why are hopper, pipe or other automatic item moves not shown?**
EventTrail records only container moves it can tie to a player. Automation is not attributed to a player.

**Why does `block:oak_log` also show stripped oak logs?**
`block:`, `item:` and `entity:` match any id or name that contains the value. Use a longer value to narrow it, or `name:` for an exact block or container name. See [[Commands]].

**Why does `/et` not work?**
Another mod registered `/et` first, so EventTrail leaves it alone and logs a warning. Use `/eventtrail` instead.

**Why does a lookup refuse my time window?**
On servers that set `lookup.maxDaysWithoutExtendedPermission` above 0, longer windows need `command.eventtrail.lookup.extended`. See [[Permissions]]. A very long window or a wide search can also be refused as too large or complex; narrow the time, radius or filters.

**Why does EventTrail refuse to start with MySQL or PostgreSQL?**
Check `database.serverId` first: it must be set for MySQL and PostgreSQL, even on a single server. Then check the connection and TLS settings on the [[Storage]] page.

**Why did the database not get smaller after old entries were removed?**
Removing entries does not always shrink the files at once. See "Keeping and removing old entries" on the [[Storage]] page.

**What if the console says `AUDIT LOGGING DISABLED`?**
See [[When Recording Stops]].