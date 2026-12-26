EventTrail runs on a dedicated Minecraft 1.21.1 server with NeoForge 21.1.221 or newer within 21.1.x, on Java 21. Players do not install it. In single-player and LAN worlds it stays off. EventTrail has not been released yet, so the jar comes from [[Building from Source]].

1. Stop the server and back up the world. If EventTrail will use MySQL or PostgreSQL, back up that database too.
2. Put the EventTrail jar in the server's `mods` folder.
3. Start the server. EventTrail creates `config/eventtrail-server.properties` and, with the default SQLite backend, `eventtrail/eventtrail.db` in the world folder.
4. Check the server log. It names the permission source and the storage; on a server with no permission mod and the default storage, it shows lines like:

~~~
EventTrail permissions: operator check, chosen by auto
EventTrail runtime is READY using ...
EventTrail storage is world-local SQLite
~~~

5. Run `/eventtrail status` from the console. It should say `Recording: Available for new events`.
6. Give staff the permission nodes they need (see [[Permissions]]). Without a permission mod, operators of level 3 or higher can use EventTrail. With LuckPerms, nothing is allowed until you grant it, not even for operators.
7. To use MySQL or PostgreSQL instead, stop the server, change the settings as described on [[Storage]] and [[Configuration]], and start it again.

If the log shows `AUDIT LOGGING DISABLED`, see [[When Recording Stops]].

## Updating

Stop the server, back up as in step 1, replace the old jar with the new one, and start the server. Never keep both jars in the `mods` folder.

## If you move the world or change the pack

How many days EventTrail keeps entries (`retention.days`) stands in `config/eventtrail-server.properties`, not in the world. If you move the world to another server folder, or a new version of your pack brings its own `config` folder, copy this file over before the first start. Otherwise EventTrail makes a new file with its defaults, without a warning: entries older than 90 days are deleted, and if you used MySQL or PostgreSQL, it now records into a new SQLite database instead. If the line `retention.days` is missing, misspelled, or swallowed by a line above it that ends in a backslash (see [[Configuration]]), 90 counts, too. So keep a copy of this file, and check `retention.days` before the first start after a move. See [[Storage]].
