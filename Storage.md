EventTrail can store its records in:

- **SQLite**, the default, with no database server to set up;
- **MySQL Server 8.4 or newer**; and
- **PostgreSQL**.

MariaDB is not supported. The JDBC drivers and connection pool are inside the EventTrail jar.

## MySQL and PostgreSQL

Set `database.backend` to `mysql` or `postgresql`, fill in that backend's host, port, database, username and password, and set `database.serverId`. The server ID is required for MySQL and PostgreSQL even when only one Minecraft server uses the database; it can be up to 64 characters. When several Minecraft servers share one database, give each a different `database.serverId`, or their histories can mix. A blank host, database name or username is refused.

If a chosen MySQL or PostgreSQL backend cannot start, EventTrail does not switch to SQLite on its own.

TLS to MySQL and PostgreSQL is supported and off by default. When it is on, EventTrail verifies the database server's certificate and host name, and does not fall back to an unencrypted connection:

- MySQL (`database.mysql.ssl=true`) also needs `database.mysql.sslCaFile`, a PEM file holding the CA certificate that signed the database server's certificate.
- PostgreSQL (`database.postgresql.ssl=true`) needs a server certificate whose subject alternative names include the host name or IP address EventTrail connects to; a certificate with only a common name is refused. `database.postgresql.sslCaFile` is optional; when it is blank, the PostgreSQL driver's default root certificate settings apply.
- A CA file can be set only while that backend's `ssl` setting is `true`, and a relative path is read from the `config` folder. The `ssl` settings must be exactly `true` or `false`.

## SQLite

SQLite keeps its data under the world folder (`eventtrail/eventtrail.db`). Keep that database on a local disk, used by EventTrail only. Do not delete its `-wal`, `-shm` or `-journal` files or the `eventtrail.db.eventtrail.lock` file.

`database.sqlite.synchronous` is `FULL` by default. `NORMAL` allows recently committed entries to be lost after an operating-system crash or power failure. Any other value, `OFF` included, fails start-up.

## Queue and spool

Accepted entries wait briefly in a bounded in-memory queue before they are written. When the database cannot take them yet, EventTrail keeps them in a disk spool under the world folder (`eventtrail/spool/`) and writes them later, after a restart too. Entries that had reached neither the spool nor the database when the server stops abruptly can be lost.

- The spool is on by default (`database.spool.enabled`).
- Its size cap is `database.spool.maxMegabytes`: 512 by default, from 64 to 65536 (MiB).
- It also stops taking entries while the disk has less than 512 MiB free.
- Entries older than `retention.days` expire while they wait.
- If you change `database.backend` or `database.serverId` while entries are waiting, those entries are kept aside and are not written to the new database.
- If you turn the spool off while entries are waiting, they stay on disk and are not written while it is off.

`/eventtrail status` shows the spool's state.

## Keeping and removing old entries

`retention.days` (90 by default) sets how long entries are kept; `0` keeps them with no time limit. Old entries are removed in small batches: a limited pass at server start, then a catch-up that begins once no real players have been online for 5 minutes and pauses whenever a player joins. When it has caught up, it checks again after 30 minutes. `/eventtrail maintenance status` shows the progress.

Removing entries does not always shrink the database files at once. With `retention.reclaim.enabled=true` (the default), EventTrail may also give free space back on suitable SQLite files while the server is idle. It never runs a full `VACUUM`, and it runs no clean-up commands on MySQL or PostgreSQL. `retention.days=0` also turns this off.

See also [[When Recording Stops]] and [[Configuration]].