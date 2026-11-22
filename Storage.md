EventTrail can store its records in:

- **SQLite**, the default, with no database server to set up;
- **MySQL Server 8.4 or newer**; and
- **PostgreSQL**.

MariaDB is not supported. The JDBC drivers and connection pool are inside the EventTrail jar.

## MySQL and PostgreSQL

When several Minecraft servers share one MySQL or PostgreSQL database, give each a different `database.serverId`. If a chosen MySQL or PostgreSQL backend cannot start, EventTrail does not switch to SQLite on its own. TLS to MySQL and PostgreSQL is supported; when it is on, EventTrail verifies the database server's certificate and host name.

## SQLite

SQLite keeps its data under the world folder (`eventtrail/eventtrail.db`). Keep that database on a local disk, used by EventTrail only. Do not delete its `-wal`, `-shm` or `-journal` files or the `eventtrail.db.eventtrail.lock` file.

## Queue and spool

Accepted entries wait briefly in a bounded in-memory queue before they are written. When the database cannot take them yet, EventTrail keeps them in a disk spool under the world folder (`eventtrail/spool/`) and writes them later, after a restart too. The spool is on by default (`database.spool.enabled`; its size cap is `database.spool.maxMegabytes`). Entries that had reached neither the spool nor the database when the server stops abruptly can be lost.

See also [[When Recording Stops]].