`/eventtrail status` needs `command.eventtrail.status` and works from the console too. Its main lines:

- **Recording**: `Available for new events` is the normal state. `DEGRADED / BUFFERING` means entries are accepted but not yet safely written. `STARTING`, `STOPPING` and `STOPPED` appear around start and stop.
- **AUDIT LOGGING DISABLED**, with a **Code**, a **Reason** and an **Action**: EventTrail is not recording. [[When Recording Stops]] says what to do for the most common codes.
- **History**: whether past entries can be looked up right now. This is separate from the database connection.
- **Storage** and **Database**: the backend in use and whether its last health check connected. For MySQL and PostgreSQL the **Server ID** and **TLS** are shown too.
- **Accepted writes**, **Commit-confirmed writes** and **Pending writes**: entries taken in, entries the database has confirmed, and entries still waiting in memory. Pending entries can be lost if the server stops abruptly.
- **Disk spool**: whether the spool is ready, and how many actions wait on disk for the database. `FULL` means it has reached its size cap. See [[Storage]].
- **Discarded without commit confirmation**: entries that were never confirmed. A discarded entry may still have reached the database, so a count here does not prove it is missing.
- **In doubt** and **Waiting for a stored-or-absent check**: entries of a save whose end EventTrail couldn't see. They may already be stored, so EventTrail never writes them again without checking. On PostgreSQL, they can still be stored twice in rare cases; see [[Known Limits]]. The lines appear only when there are any.
- **Dropped before admission (not stored)**: entries that were turned away because there was no room, an entry was too large, or EventTrail was stopping.
- **Container actions not recorded since server start**: actions EventTrail noticed but did not log, because it could not be sure of them. The line appears only when there were any. See [[Known Limits]].
- **Optional integration compatibility**: one line per supported mod integration. If one says `off` and then the mod's version, what you do there can be missing from the log; the words in brackets say why. Look here after you update a mod: when the server starts, its log can mention this in an ordinary line only, without a warning.

`/eventtrail status` also shows a short retention and clean-up summary; `/eventtrail maintenance status` shows the full detail.

The status never shows database passwords or other connection secrets, with one exception: if a backslash in the settings file has joined the line with the password to the server ID, it can stand behind **Server ID** (see [[Configuration]]).
