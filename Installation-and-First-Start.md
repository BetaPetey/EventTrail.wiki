SUGGESTED, not chosen. (Delete this line before pasting. If chosen, add `[[Installation and First Start]]` to Home and _Sidebar.)

EventTrail runs on a dedicated Minecraft 1.21.1 server with NeoForge 21.1.221 or newer within 21.1.x, on Java 21. Players do not install it. EventTrail has not been released yet, so the jar comes from [[Building from Source]].

1. Stop the server and put the EventTrail jar in its `mods` folder.
2. Start the server. EventTrail creates `config/eventtrail-server.properties` and, with the default SQLite backend, `eventtrail/eventtrail.db` in the world folder.
3. Check the server log. It names the permission source and the storage; on a server with no permission mod and the default storage, it shows lines like:

~~~
EventTrail permissions: operator check, chosen by auto
EventTrail runtime is READY using ...
EventTrail storage is world-local SQLite
~~~

4. Run `/eventtrail status` from the console. It should say `Recording: Available for new events`.
5. Give staff the permission nodes they need (see [[Permissions]]). With LuckPerms, nothing is allowed until you grant it.
6. To use MySQL or PostgreSQL instead, see [[Storage]] and [[Configuration]], then restart the server.

If the log shows `AUDIT LOGGING DISABLED`, see [[When Recording Stops]].