EventTrail is a server-side audit-logging mod for Minecraft 1.21.1 on NeoForge. It records what happens on the server (blocks broken and placed, containers opened and closed, items added and removed, kills, deaths, drops, pickups, arrows and fireworks used in bows and crossbows, and explosions) so staff can look up who did what, where and when.

It runs on the server only; players don't install it.

EventTrail is in alpha, and it doesn't log everything in every mod yet. See [[Supported Mods]] and [[Known Limits]].

## Pages

- [[Installation and First Start]]: putting it on a server and checking it works
- [[Commands]]: inspect mode, lookups, status, and purging old entries
- [[Permissions]]: permission nodes and which permission mod EventTrail uses
- [[Supported Mods]]: what's logged in which mod
- [[Known Limits]]: what isn't logged, and when an entry can be wrong
- [[Storage]]: SQLite, MySQL and PostgreSQL, the spool, and keeping and removing old entries
- [[Configuration]]: every setting in the server's settings file
- [[When Recording Stops]]: what to do if EventTrail stops recording
- [[Reading the Status Output]]: what `/eventtrail status` tells you
- [[Common Questions]]
- [[Building from Source]]
