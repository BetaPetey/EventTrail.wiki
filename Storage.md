EventTrail can store its records in:

- **SQLite**, the default, with no database server to set up;
- **MySQL Server 8.4 or newer**; and
- **PostgreSQL 13 or newer** (tested with version 17).

MariaDB is not supported. The JDBC drivers and connection pool are inside the EventTrail jar.

## MySQL and PostgreSQL

EventTrail needs an empty database and a user for it. It makes its own tables.

### Set up MySQL

1. On the computer with the database, open MySQL's console. On Linux, type `sudo mysql`, or `mysql -u root -p` if that's refused. On Windows, open "MySQL Command Line Client" from the Start menu.
2. Choose a password with only letters and digits. Write it in place of `choose-a-password`, and paste these three lines:

~~~sql
CREATE DATABASE eventtrail;
CREATE USER 'eventtrail'@'%' IDENTIFIED BY 'choose-a-password';
GRANT ALL PRIVILEGES ON eventtrail.* TO 'eventtrail'@'%';
~~~

It has to say `Query OK` three times.

3. Stop the Minecraft server and open `config/eventtrail-server.properties`. Change these lines. They're already in the file, so don't add them a second time:

~~~properties
database.backend=mysql
database.serverId=survival
database.mysql.host=127.0.0.1
database.mysql.port=3306
database.mysql.database=eventtrail
database.mysql.username=eventtrail
database.mysql.password=choose-a-password
~~~

- `database.serverId` is a name for this Minecraft server. Choose one and never change it.
- `database.mysql.host` stays `127.0.0.1` if the database runs on the same computer. Otherwise, write that computer's address.

4. Start the Minecraft server and type `/eventtrail status`. It should say `Recording: Available for new events`.

### Set up PostgreSQL

1. On the computer with the database, open PostgreSQL's console. On Linux, type `sudo -u postgres psql`. On Windows, open "SQL Shell (psql)" from the Start menu, press Enter at each question, and type the password you chose when you installed PostgreSQL.
2. Choose a password with only letters and digits. Write it in place of `choose-a-password`, and paste these two lines:

~~~sql
CREATE ROLE eventtrail LOGIN PASSWORD 'choose-a-password';
CREATE DATABASE eventtrail OWNER eventtrail ENCODING 'UTF8' TEMPLATE template0;
~~~

It has to say `CREATE ROLE` and `CREATE DATABASE`.

3. Stop the Minecraft server and open `config/eventtrail-server.properties`. Change these lines. They're already in the file, so don't add them a second time:

~~~properties
database.backend=postgresql
database.serverId=survival
database.postgresql.host=127.0.0.1
database.postgresql.port=5432
database.postgresql.database=eventtrail
database.postgresql.username=eventtrail
database.postgresql.password=choose-a-password
~~~

- `database.serverId` is a name for this Minecraft server. Choose one and never change it.
- `database.postgresql.host` stays `127.0.0.1` if the database runs on the same computer. Otherwise, write that computer's address.

4. Start the Minecraft server and type `/eventtrail status`. It should say `Recording: Available for new events`.

### If the database runs on another computer

- **MySQL:** the setting `bind-address` often allows connections only from the same computer (`127.0.0.1`). Set it to the address of the computer with the database, and restart MySQL. To let in only your Minecraft server, write its address in place of `%` in both lines of the example.
- **PostgreSQL:** set `listen_addresses` in `postgresql.conf` to the address of the computer with the database. Then add a line to `pg_hba.conf` with your Minecraft server's address, such as `host eventtrail eventtrail 192.168.1.20/32 scram-sha-256`, and restart PostgreSQL.
- Open the port in the firewall only for your Minecraft server: 3306 for MySQL, 5432 for PostgreSQL.
- Switch on TLS, as shown further down. Otherwise, the entries travel through the network unencrypted.

### Good to know about MySQL and PostgreSQL

Set `database.backend` to `mysql` or `postgresql`, fill in that backend's host, port, database, username and password, and set `database.serverId`. The server ID is required for MySQL and PostgreSQL even when only one Minecraft server uses the database; it can be up to 64 characters. When several Minecraft servers share one database, give each a different `database.serverId`, or their histories can mix. Do not change it later: entries saved under the old ID are no longer shown. A new world is the one exception: stop the server first, and give it a new `database.serverId` or a new, empty database. Otherwise entries from the old world still show up at the same coordinates. If the host, database name or username is blank, or if the host has a port or a slash in it, the Minecraft server starts, but nothing is recorded: the server log says `STORAGE_INIT_FAILED`. The port has its own setting.

Connect EventTrail to PostgreSQL directly, not through a connection pooler such as PgBouncer. Otherwise the same entries can be saved twice.

On MySQL, don't use a database account with a limit on queries per hour, such as `MAX_QUERIES_PER_HOUR`, and keep MySQL's default isolation level. Otherwise entries can be lost. Keep `innodb_flush_log_at_trx_commit` at its default, `1`, too: with `0` or `2`, MySQL can lose about the last second of what it had already confirmed, when it crashes or its machine loses power.

**Stop every server before you move a shared database.** If several servers share one MySQL or PostgreSQL database, stop all of them before you move or replace it. If one keeps running while the old database can still be reached, it can save new entries in the new database under the wrong player, block, world or server. For example, Alex breaks a stone, and the log says "Bea broke Stone". In that time, a lookup on that server can also show another server's entries.

It ends when you restart that server and it can only reach the new database.

If it has already happened:
1. Switch off the old database, or make sure that no server can reach it.
2. Restart every server that uses the shared database.
3. Write down when the move began and when each server was back.

Entries saved in the new database during that time stay wrong; EventTrail can't repair them. Nothing in an entry shows whether it's one of them, so don't rely on any entry from that time. Entries from before the move and after the restart aren't affected.

If your database switches over to a standby copy, the same can happen, also with a single server. Make sure that the old one can't be reached any more, and then restart every Minecraft server that uses this database. What was saved only in the old database isn't in the new one.

If a server still had entries waiting on its own disk when you moved the database, what happens to them depends on the new one. If it's a full copy of the old database, made while every server that uses it was stopped, they're saved as usual. If it's a new, empty database, the server puts them aside at the next start. Then they're saved only if the server reaches the old database again, and they're deleted once they're older than `retention.days`. They come back only at a start when no other entries are waiting on the disk, one put-aside set at a time. Until they come back or get that old, they're safe on the disk.

Make the copy only after you've stopped every server that uses the database. A copy made while one of them still runs can miss entries.

SQLite isn't affected: there, each server has its own database in its world folder. Before you copy that one, stop the server, too.

If a chosen MySQL or PostgreSQL backend cannot start, EventTrail does not switch to SQLite on its own. Changing `database.backend` does not copy old entries to the new database.

With MySQL or PostgreSQL, a world backup doesn't hold the log, because the entries are in the database. Back up the database, too. The safest time is while every Minecraft server that uses it is stopped. If one is running, the backup has to show one single moment: with MySQL, use `mysqldump --single-transaction`; with PostgreSQL, `pg_dump` does that by itself. Don't run `/eventtrail purge shrink` while the backup is being made. With any other backup of a running server, entries can be missing after you restore it, or name the wrong player, block or world, and searches can fail with "EventTrail could not read the requested log data". Always restore the whole backup, never single tables. How to do it is under "Restoring a backup of the database" below.

EventTrail's tables are for EventTrail only, on SQLite, MySQL and PostgreSQL. Don't change them with other programs, don't add rules (triggers) to them, and remove any that another program has left there. With a trigger, entries can be missing, say something wrong, be stored twice or be deleted too early, and a search can leave out an entry or show another one instead. The server log doesn't always say so, and removing the trigger doesn't put right what went wrong before.

TLS to MySQL and PostgreSQL is supported and off by default. When it is on, EventTrail verifies the database server's certificate and host name, and does not fall back to an unencrypted connection. There's one exception on PostgreSQL: when a request to the database is stopped, for example a search at its time limit, the short message that stops it isn't encrypted. It holds no password and no entries. And on MySQL, if EventTrail refuses the database's certificate, the database itself can answer with one short error message that isn't encrypted ("Bad handshake"). It holds no password and no entries, either.

The steps are under "Encrypt the connection to your database (TLS)" below. Take a moment when nobody is online: while the connection fails, nothing is recorded. Before Part 1, stop every Minecraft server that uses this database, because Part 1 restarts it, and make a copy of `config/eventtrail-server.properties`. If it doesn't work, stop the server, put your copy back and start it again. Then EventTrail records as before, without encryption. If you change the file by hand instead, set `ssl=false` **and** empty `sslCaFile`; otherwise the Minecraft server doesn't start. If you've set the database to accept only encrypted connections, undo that, too.

What to know when you switch TLS on:

- MySQL (`database.mysql.ssl=true`) also needs `database.mysql.sslCaFile`, a PEM file holding the CA certificate that signed the database server's certificate. With TLS on, EventTrail can't use a MySQL database whose `host` is an IPv6 address. Set an IPv4 address or a name instead.
- PostgreSQL (`database.postgresql.ssl=true`) needs a server certificate whose subject alternative names include the host name or IP address EventTrail connects to; a certificate with only a common name is refused, and so is a host name with an underscore (_). `database.postgresql.sslCaFile` is optional; when it is blank, the PostgreSQL driver's default root certificate settings apply.
- On PostgreSQL, EventTrail doesn't notice in some cases that a certificate has expired: when the CA has expired, or when the expired certificate itself is in the file you set as `sslCaFile`. Renew them in time. `/eventtrail status` still says then that the certificate is verified.
- The CA file may hold only certificates, at most 64, as plain text. If there's any other text in it, or if Notepad saved it as "UTF-8 with BOM", the Minecraft server doesn't start. Choose "UTF-8" there instead.
- If `/eventtrail status` says `TLS: Disabled`, the line with `ssl` is missing or misspelled, or it stands in the file a second time with `false`. EventTrail doesn't warn about that. If a CA file is set, the Minecraft server doesn't start then. If it says `TLS policy: Certificate and hostname verification required`, EventTrail has no working connection right now; look at the line `Database`.
- If your database password ends in a backslash, write it as two (`\\`). With only one, EventTrail also swallows the next line of the settings file. If that's the line for TLS, TLS stays off. Look at `/eventtrail status` after the first start: it says whether TLS is on. If you correct such a password later, look at the `ssl` line again, too: EventTrail may have written `false` there by then.
- If the server log says `AUDIT LOGGING DISABLED` with `STORAGE_INIT_FAILED` after you've switched TLS on, the certificate can be the reason, though no message says so. [[When Recording Stops]] lists what to check.
- A CA file can be set only while that backend's `ssl` setting is `true`, and a relative path is read from the `config` folder. The `ssl` settings must be exactly `true` or `false`.

### Encrypt the connection to your database (TLS)

TLS encrypts what the Minecraft server and the database send each other, so nobody in between can read it.

**Do you need this?**

- The database runs on the same computer as the Minecraft server: **no.** You can stop reading here.
- You use SQLite: **no.**
- The database runs on another computer: **yes, it's a good idea.**

First make sure that EventTrail works with your database without TLS. Then do the three parts below. It takes about 10 minutes.

Does the database belong to a hosting company? Ask them for their "CA certificate" file, name it `eventtrail-ca.pem`, and go straight to Part 2.

#### Part 1: on the database computer

The two boxes below are for a database that's installed on Linux itself, not in Docker. We tried them together with EventTrail, with MySQL 8.4 and PostgreSQL 17, but only in a test setup where `sudo` and `systemctl` were replaced. So look for error messages if it doesn't say DONE. There's no box for Windows yet, because we haven't tried one on a real Windows computer.

You copy one box, change one line and paste it. The box does everything else.

1. Stop every Minecraft server that uses this database. The box restarts it, and entries being saved in that moment could be lost.
2. Open the box that fits you below, and copy it into a text editor such as Notepad.
3. In the line with `<--`, write your database computer's IP address between the quotes, such as `"192.168.1.50"`. It has to be exactly what you have behind `host=` in EventTrail's settings. If you already have a name there instead of an IP address, write that name.
4. Copy everything again and paste it into the window that your box names. Press Enter.
5. Wait until it says **DONE**. Below that, there's a text that starts with `-----BEGIN CERTIFICATE-----`. You need it in Part 2.

Does this database already use certificates that you or someone else set up? Then don't use the box, because it replaces them.

<details>
<summary><b>PostgreSQL on Linux</b></summary>

Paste it into the terminal. It may ask for your password.

```bash
(
DB=""     # <-- your database's IP address goes between the quotes

if [ -z "$DB" ]; then echo "STOP: write your database's IP address between the quotes at the top, then paste again."; exit 1; fi
set -e
mkdir -p ~/eventtrail-tls
cd ~/eventtrail-tls
case "$DB" in *:*) NAME="IP:$DB";; *[!0-9.]*) NAME="DNS:$DB";; *) NAME="IP:$DB";; esac
echo "subjectAltName=$NAME" > names.txt
openssl req -x509 -newkey rsa:3072 -nodes -days 3650 -keyout ca-key.pem -out ca.pem -subj "/CN=EventTrail database CA"
openssl req -newkey rsa:3072 -nodes -keyout server-key.pem -out server.csr -subj "/CN=database"
openssl x509 -req -in server.csr -CA ca.pem -CAkey ca-key.pem -CAcreateserial -days 3650 -extfile names.txt -out server-cert.pem
FOLDER=$(cd / && sudo -u postgres psql -Atc "SHOW data_directory")
sudo install -b -o postgres -g postgres -m 600 server-cert.pem server-key.pem "$FOLDER"/
cd /
sudo -u postgres psql -q -c "ALTER SYSTEM SET ssl = 'on'" -c "ALTER SYSTEM SET ssl_cert_file = 'server-cert.pem'" -c "ALTER SYSTEM SET ssl_key_file = 'server-key.pem'"
sudo systemctl restart postgresql
echo
echo "DONE. This is the text for eventtrail-ca.pem:"
cat ~/eventtrail-tls/ca.pem
)
```

</details>

<details>
<summary><b>MySQL on Linux</b></summary>

Paste it into the terminal. It may ask for your password.

```bash
(
DB=""     # <-- your database's IP address goes between the quotes

if [ -z "$DB" ]; then echo "STOP: write your database's IP address between the quotes at the top, then paste again."; exit 1; fi
set -e
mkdir -p ~/eventtrail-tls
cd ~/eventtrail-tls
case "$DB" in *:*) NAME="IP:$DB";; *[!0-9.]*) NAME="DNS:$DB";; *) NAME="IP:$DB";; esac
echo "subjectAltName=$NAME" > names.txt
openssl req -x509 -newkey rsa:3072 -nodes -days 3650 -keyout ca-key.pem -out ca.pem -subj "/CN=EventTrail database CA"
openssl req -newkey rsa:3072 -nodes -keyout server-key.pem -out server.csr -subj "/CN=database"
openssl x509 -req -in server.csr -CA ca.pem -CAkey ca-key.pem -CAcreateserial -days 3650 -extfile names.txt -out server-cert.pem
sudo install -b -o mysql -g mysql -m 600 ca.pem server-cert.pem server-key.pem /var/lib/mysql/
sudo systemctl restart mysql 2>/dev/null || sudo systemctl restart mysqld
echo
echo "DONE. This is the text for eventtrail-ca.pem:"
cat ~/eventtrail-tls/ca.pem
)
```

</details>

The box also made a folder called `eventtrail-tls` with a few files. Don't send them to anyone. Only the text for `eventtrail-ca.pem` isn't secret.

#### Part 2: on the Minecraft server

1. If the Minecraft server is still running, stop it.
2. Open its `config` folder. EventTrail's settings file, `eventtrail-server.properties`, is in there. Make a new text file next to it and call it `eventtrail-ca.pem`.
3. Paste the text from Part 1 into the new file, from `-----BEGIN CERTIFICATE-----` to `-----END CERTIFICATE-----`, both lines included. Nothing else may be in the file. Save it. If you got the file from your hosting company, just put it there instead.
4. Open `eventtrail-server.properties` and find the lines for your database. At the end, they should look like the example below, with your own values. Only two of them change: `ssl` and `sslCaFile`. Put them above the password line. The others stay as you have them. In the file there's other text between these lines; leave it there.
5. Save the file and start the Minecraft server.

If you use PostgreSQL:

```properties
database.backend=postgresql
database.serverId=survival
database.postgresql.host=192.168.1.50
database.postgresql.port=5432
database.postgresql.database=eventtrail
database.postgresql.username=eventtrail
database.postgresql.ssl=true
database.postgresql.sslCaFile=eventtrail-ca.pem
database.postgresql.password=your-password
```

If you use MySQL:

```properties
database.backend=mysql
database.serverId=survival
database.mysql.host=192.168.1.50
database.mysql.port=3306
database.mysql.database=eventtrail
database.mysql.username=eventtrail
database.mysql.ssl=true
database.mysql.sslCaFile=eventtrail-ca.pem
database.mysql.password=your-password
```

What the three important lines mean:

- **`host`** is the database computer's IP address, the same one as in Part 1. An IP address is enough; there's no extra setting for a host name. The line can't be empty.
- **`ssl=true`** turns TLS on.
- **`sslCaFile`** is the file from step 2. If you keep it somewhere else, write the whole path with the file's name at the end, for example `C:/certs/eventtrail-ca.pem` or `/home/minecraft/certs/eventtrail-ca.pem`. Use `/` on Windows too.

#### Part 3: check that it works

Type `/eventtrail status`. If it says **`TLS: Active; certificate and hostname verified`**, you're done. The certificates last ten years. If the database's address changes one day, do Parts 1 and 2 again.

#### It doesn't work?

**The Minecraft server doesn't start.** EventTrail can't use `eventtrail-ca.pem`. The file may hold only the text from BEGIN to END. Windows sometimes calls it `eventtrail-ca.pem.txt` without showing it; the name has to be `eventtrail-ca.pem`. If you wrote a path behind `sslCaFile=`, check that too.

**`/eventtrail status` says `AUDIT LOGGING DISABLED`.** Go through these in order, and restart the Minecraft server after each change:

1. Is the address behind `host=` exactly the one you wrote in the box in Part 1? If not, use the box again with the right address, and put the new text into `eventtrail-ca.pem`.
2. Did you use the box more than once? Then only the text from the last time works.
3. Try it without TLS: write `ssl=false` and leave `sslCaFile=` empty. If it still doesn't work, TLS isn't the problem. Check the address, the user name, the password and the firewall.
4. Still stuck? [Ask for help on GitHub](https://github.com/BetaPetey/EventTrail/issues). Never post your password or any file from the `eventtrail-tls` folder.

## SQLite

SQLite keeps its data under the world folder (`eventtrail/eventtrail.db`). Keep that database on a local disk, used by EventTrail only. Don't let that disk fill up, and don't let another program lock EventTrail's database for more than about a second: the entries of a save that fails because of that can be missing (see [[Known Limits]]). Do not delete its `-wal`, `-shm` or `-journal` files or the `eventtrail.db.eventtrail.lock` file.

The log is part of the world folder. If you want to put back an older copy of the world, follow "Putting back an older world" below.

To back up the log, stop the server and copy the whole `eventtrail` folder, with every file in it. A copy made while the server runs, for example by a backup mod, can miss entries or be damaged. The log of the running server isn't changed by it.

EventTrail checks the disk at the start, and with SQLite it records only on one that it can use. On Windows, that's a drive in the computer itself with NTFS. On Linux, you need version 5.8 or newer, a 64-bit Intel, AMD or ARM processor, the world on ext4, XFS, Btrfs or ZFS, and a UTF-8 language setting. In Docker, the world can't lie inside the container itself. [[When Recording Stops]] says how to check each.

If the check fails, the Minecraft server runs without recording, and the server log says `AUDIT LOGGING DISABLED` with `SQLITE_VERIFICATION_UNAVAILABLE`. MySQL and PostgreSQL work on such a server, too, but the disk spool stays off. If the database can't be reached for longer, entries are lost, and `/eventtrail purge shrink` doesn't start.

`database.sqlite.synchronous` is `FULL` by default. `NORMAL` allows recently committed entries to be lost after an operating-system crash or power failure. Any other value, `OFF` included, fails start-up.

## Putting back an older world

With SQLite, the log is part of the world folder. If you put back an older copy of the world, the log goes back with it, and the newer entries are no longer in it. Do it in this order:

1. If you put the world back because of griefing, look up first who did it, and write it down. Afterwards, the log doesn't show it any more.
2. Stop the server.
3. Move the whole world folder to another place, and keep it. The newer entries are in its `eventtrail` folder.
4. Put the backup in its place. Never unpack it over the old world: files from two copies would mix, and the log can be damaged.
5. If the backup reaches back further than `retention.days`, and you want to keep those entries, read "Keeping and removing old entries" below before you start the server.

If you delete the world to start a new one, move its `eventtrail` folder to another place first. We haven't tried putting that folder into another copy of the world. If you try it, move the folder that's there away first, and put in the whole other one.

## Restoring a backup of the database

This is for MySQL and PostgreSQL.

1. Stop every Minecraft server that uses the database, also if it's only one.
2. Make a backup of the database as it is now. The entries since the old backup are only in there.
3. If the old backup reaches back further than `retention.days`, and you want to keep those entries, set `retention.days=0` on every one of these servers. Each deletes its own old entries at its next start. Leave the number at `0` for as long as you want to keep these entries. If you set it back to 90, for example, the next start deletes everything older than 90 days, without a warning.
4. Restore the whole backup into an empty database: never over the tables that are there, and never single tables. Otherwise, entries can name the wrong player, and new ones can be lost. If the empty database has a new name, enter it in the settings of every server. If you also put back an older server folder, take the one from the same time.
5. Start the servers only when the restore is finished, and run `/eventtrail status` on each. The server log can warn that the database `no longer has` some actions. After a restore, that's normal.

## The settings file is gone

This is for MySQL and PostgreSQL. You notice it when a search suddenly finds nothing old, or when the server log says `Initializing SQLite storage` although you use MySQL or PostgreSQL.

1. Stop the server, and don't start it again before steps 2 and 3 are done.
2. Put the old `config/eventtrail-server.properties` back. If you no longer have it, write the old values into the new file: `database.backend`, that database's host, port, name, username and password, the same `database.serverId`, and `retention.days`. If you copy the file from another of your servers, change `database.serverId` to this server's own ID before the start. With the same ID, the two histories mix, and they can't be separated again. **If you don't know the old `retention.days`, write `0`.** Then nothing is deleted. Leave it at `0` until you're sure of the old number. With 90, everything older than 90 days is deleted from the old database at the next start.
3. If the connection used TLS, set `ssl` and `sslCaFile` again, too. Otherwise EventTrail connects without encryption and doesn't warn.
4. Start the server and look for an old entry. If you find none, stop the server again: the server ID or the database is a different one.

The server ID is in an older server log, in the line `Initializing MySQL storage (server id: ...)` or `Initializing PostgreSQL storage (server id: ...)`. A line with `SQLite` doesn't show it. What was saved in the SQLite database in between isn't copied over.

## World backups on Windows

If a backup mod copies your world on Windows while the server runs, look first whether its last backup is complete. EventTrail's lock files can get in its way, with SQLite, MySQL and PostgreSQL. Then do one of these:

1. Stop the server before each backup. That's the safest way.
2. Or let the backup mod leave out these three files: `eventtrail.db.eventtrail.lock`, `spool.db.eventtrail.lock` and `eventtrail.db-shm`. EventTrail makes them again by itself. After that, make a backup and open it: it has to hold the world's `region` folder and, with SQLite, `eventtrail/eventtrail.db`, and the server log must show no error from the backup mod.

This is how you write it in four backup mods. We know these settings from their public source code. So far, we've tried only the one for FTB Backups 2 with the mod itself. If something stands in such a list already, keep it.

- **FTB Backups 2:** without this, the whole backup stops each time, so you have no usable backup from it. Stop the server and open `config/ftbbackups2.json`. Look for the line with `"excluded"` and put the three names between its square brackets: `"excluded": ["eventtrail.db.eventtrail.lock", "spool.db.eventtrail.lock", "eventtrail.db-shm"]`. Don't add a second `"excluded"`, and if there's a comma behind the closing bracket, leave it there. With its normal settings, the mod makes a new backup only if a player has been online since the last one. Tried with FTB Backups 2 on Windows with SQLite: without this line, the backup failed; with it, the ZIP was complete, and all entries from before the backup were in the restored copy. With PostgreSQL, we've tried it only with this line: the ZIP was complete, too, and the restored copy started and went on recording. With MySQL or PostgreSQL, a world backup doesn't hold the entries that are in the database, so the database needs a backup of its own. If you start a copy that was made while the server ran, the server log then warns once that the disk spool was not closed cleanly. That's normal for such a copy.
- **FTB Backups 3:** the list is `excluded_files` in its server settings. Write `glob:` in front of each name, such as `glob:spool.db.eventtrail.lock`. Without this, it still makes its ZIP, but writes two errors into the server log at each backup. We saw that with version 21.1.5 and SQLite, and haven't tried yet to restore such a ZIP. Versions before 21.1.3 stop.
- **Simple Backups:** the list is `ignored_files` in its common settings, and it wants the folders, too: `eventtrail/eventtrail.db.eventtrail.lock`, `eventtrail/spool/spool.db.eventtrail.lock` and `eventtrail/eventtrail.db-shm`. Without this, it goes on, but reports errors at each backup; with `collectErrors` set to `false`, it stops.
- **Advanced Backups:** the list is `blacklist` in its settings. Without this, it goes on and says "completed with errors".

Leave out no other file of EventTrail's: `eventtrail.db`, `eventtrail.db-wal` and the files in `spool` hold entries. A backup made while the server runs can still miss the newest entries or hold a damaged EventTrail database. Searches in such a copy can fail with "EventTrail could not read the requested log data". So with SQLite, also copy the whole `eventtrail` folder now and then while the server is stopped. Only that copy of the log is sure to be whole.

## Databases from earlier builds

A database made by an EventTrail build from before the first release can be refused at start. The server log then says `AUDIT LOGGING DISABLED` with `STORAGE_SCHEMA_INIT_FAILED`. [[When Recording Stops]] says what to do.

Until the full release, a database made with an alpha version may have to be reset. You then start EventTrail with a new, empty one, and the old entries aren't copied over.

## Queue and spool

Accepted entries wait briefly in memory before they are written. When the database cannot take them yet, EventTrail keeps them in a disk spool under the world folder (`eventtrail/spool/`) and writes them later, after a restart too. Entries that had reached neither the spool nor the database when the server stops abruptly can be lost.

- The spool is on by default (`database.spool.enabled`).
- Its size cap is `database.spool.maxMegabytes`: 512 by default, from 64 to 65536 (MiB).
- It also stops taking entries while the disk has less than 512 MiB free.
- If entries come in faster than the disk can take them, they wait in memory. Once the memory set aside for them is full, further entries are lost, and the server log warns. On a server with little memory, less is set aside, and the log says so at the start.
- Entries older than `retention.days` expire while they wait.
- If you change `database.backend` or `database.serverId` while entries are waiting, those entries are put aside and aren't written to the new database. They can still be written if the server starts with the old settings again and reaches the old database, as long as they aren't older than `retention.days`. They come back only at a start when no other entries are waiting on the disk, one put-aside set at a time. Until they come back or get that old, they're safe on the disk. If the spool's file is damaged, its entries are put aside, too, and are never written.
- Entries that were put aside are deleted at a start once they are older than `retention.days`. If EventTrail cannot read how old they are, it keeps them and looks again at the next start.
- If EventTrail cannot write to the spool, the entries it could not write are lost. The spool then takes no new entries for 60 seconds, or until the next start. The server log says so the first time it happens after a start, and says which; a later loss may have no message of its own.
- If saving stops for long, or a server hangs or doesn't record after a start, see [[Known Limits]], "Database and lookups".
- If you turn the spool off while entries are waiting, they stay on disk and are not written while it is off.
- When you stop the server, EventTrail first saves what is still in memory. If the database doesn't answer, that can take up to about a minute with the default settings. If your host's panel ends the server before that, the last entries can be missing. Give the server more time to stop, if the panel lets you.

`/eventtrail status` shows the spool's state.

## Keeping and removing old entries

`retention.days` (90 by default) sets how long entries are kept; `0` keeps them with no time limit. Old entries are removed in small batches: a limited pass at server start, then a catch-up. With players online the catch-up goes on slowly; once no real players have been online for 5 minutes it runs at full speed. When it has caught up, it checks again after 30 minutes. `/eventtrail maintenance status` shows the progress.

**Your server was off for a long time, or you've put back an old backup, and you want to keep the old entries:**

1. Set `retention.days=0` before the first start. Otherwise every entry older than `retention.days` is deleted.
2. If you've already started it, and even the newest entry was too old, that start deleted nothing from the database and only warned about the clock. The next start deletes them all, also an automatic restart at night. Stop the server and set the number before that.
3. Leave the number at `0` for as long as you want to keep these entries. If you set it back to 90, for example, the next start deletes everything older than 90 days, without a warning. So change it back only when the server's clock is right, and no entry that you want to keep is older than the new number of days. What counts is the time that the entry shows. A lookup shows only the last 365 days, so older entries can be there without showing up in it.

Every entry older than `retention.days` is deleted from the next start on, without a question, and can't be brought back. That also goes for a server that was off for a long time, for an old backup, and when you make the number smaller or change it from `0` to another number. The number stands in `config/eventtrail-server.properties`, not in the world. If you move the world to another server folder, or a new version of your pack brings its own `config` folder, copy this file over before the first start. Otherwise EventTrail makes a new file with its defaults, without a warning: entries older than 90 days are deleted, and if you used MySQL or PostgreSQL, it now records into a new SQLite database instead. If the line `retention.days` is missing, misspelled, or swallowed by a line above it that ends in a backslash (see [[Configuration]]), 90 counts, too. So keep a copy of this file, and check `retention.days` before the first start after a move.

If that has happened with MySQL or PostgreSQL, follow "The settings file is gone" above.

The clean-up goes by the server's clock, and on a wrong clock it can delete entries that should stay. Check the clock before you start the server, and keep a backup. A purge by hand goes by the same clock, and nothing checks the clock first. If the clock is ahead, it deletes entries that many days too early, and it can delete all of them. Fix the clock before you purge.

- If the clock is some days ahead when the server starts, entries are deleted that many days too early, without a warning. For example, with `retention.days=90` and a clock that is ten days ahead, entries that are only 80 days old are deleted, too.
- If the clock is ahead by about `retention.days` or more, the first start deletes nothing from the database and warns in the server log. But what is logged from then on gets the wrong time. If you start the server a second time on the same wrong clock, every entry from before is deleted. A clock that is far behind is a problem, too: what is logged then gets an old time and can be deleted too early.
- If the clock was behind by more than about `retention.days`, set `retention.days=0` before you start the server on the right clock. Otherwise the entries saved on the wrong clock are deleted at that start, without a warning. They keep their wrong time, so they stay only as long as the number is `0`. If you change it later, the next start deletes them, without a warning.
- Entries that still wait on the server's disk, or were put aside there, are deleted by the same clock, without that check. They can already be lost at that first start, and the server log then only says how many. The same happens if the clock jumps ahead by about `retention.days` or more while the server runs and entries are waiting on its disk.
- If the clock jumps ahead by more than a day while the server runs, the clean-up of the database stops, and the server log warns, too.
- If the server log says that EventTrail `skipped its automatic` clean-up, fix the clock before you restart the server or purge. If the clock is right, the entries really are that old, and the next start deletes them. To keep them, stop the server and set `retention.days=0` before you start it again. Leave it at `0` for as long as you want to keep them: with another number, the next start deletes everything older than that, without a warning.
- If the server log says that the clock is `earlier than the newest stored action`, check the clock. If it's right, change nothing and nothing is lost: this comes from entries that were saved while the clock was ahead. It ends by itself once their time has passed.
- To be completely safe, set `retention.days=0`. Then EventTrail never deletes anything by itself, and you purge by hand. If you change it to another number later, the next start deletes everything older than that, without a warning.

On MySQL and PostgreSQL, the server log can say that EventTrail deleted no old entries because the database has no entries of this server. On a new database that is normal. Otherwise, check `database.serverId` and which database the server reaches.

Removing entries does not always shrink the database files at once. On Linux with an ARM processor, the SQLite file doesn't get smaller by itself yet: use `/eventtrail purge shrink` there.

To delete old entries yourself, or to make the database smaller, use `/eventtrail purge` and `/eventtrail purge shrink` from the server console. Each asks you to confirm first; see [[Commands]].

See also [[When Recording Stops]] and [[Configuration]].
