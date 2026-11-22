`/eventtrail status` needs `command.eventtrail.status` and works from the console too. Its main lines:

- **Recording**: `Available for new events` is the normal state. `DEGRADED / BUFFERING` means entries are accepted but not yet safely written. `STARTING`, `STOPPING` and `STOPPED` appear around start and stop.
- **AUDIT LOGGING DISABLED**, with a **Code**, a **Reason** and an **Action**: EventTrail is not recording. Follow the action and see [[When Recording Stops]].
- **History**: whether past entries can be looked up right now. This is separate from the database connection.
- **Storage** and **Database**: the backend in use and whether its last health check connected. For MySQL and PostgreSQL the **Server ID** is shown too.
- **Accepted writes**, **Commit-confirmed writes** and **Pending writes**: entries taken in, entries the database has confirmed, and entries still waiting in memory. Pending entries can be lost if the server stops abruptly.
- **Discarded** and **Rejected** counts: entries that were never confirmed, or that were turned away because the queue was full, an entry was too large, or EventTrail was stopping. A discarded entry may still have reached the database, so a count here does not prove it is missing.
- **Optional integration compatibility**: one line per supported mod integration.

`/eventtrail status` also shows a short retention and clean-up summary; `/eventtrail maintenance status` shows the full detail.

The status never shows database passwords or other connection secrets.

