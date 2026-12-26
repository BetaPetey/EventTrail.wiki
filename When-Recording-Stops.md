The console message `AUDIT LOGGING DISABLED - [CODE]` means EventTrail is not recording new events, and events missed meanwhile are not filled in later. Players online with `command.eventtrail.status` are also warned in chat, with the same code. If this happens while the server is running, the entries still waiting in memory are lost, too, up to 4,096. Entries that already wait on the server's disk normally stay there.

1. Run `/eventtrail status` for the code. If its advice differs from this page, follow this page.
2. Keep the code and the whole database, files included, before you change anything.
3. Do not create an empty database in its place or switch backends to get past it. There are three exceptions: `STORAGE_SCHEMA_INIT_FAILED`, `SQLITE_VERIFICATION_UNAVAILABLE`, and a damaged SQLite log under `STORAGE_INIT_FAILED`. For these, follow the parts below: they say when another database is right.

After you've fixed the cause, restart the Minecraft server. EventTrail doesn't start recording again by itself. Recording is back when `/eventtrail status` says `Recording: Available for new events`.

If there's no code, but older entries are suddenly missing, look at "The settings file is gone" on [[Storage]].

With SQLite, recording can also stop if the disk with the database was gone for a few seconds, for example a USB drive that drops out, or if another program locked the beginning of `eventtrail.db`. The code can then be `STORAGE_QUIESCENCE_UNPROVEN` or another one. Once recording has stopped, it doesn't start again when the disk is back. Make sure that the disk is there and that no other program uses the file, and then restart the server. What was only in memory when recording stopped is lost, up to 4,096 entries, and so are entries from memory whose save failed while the disk was away. The server log says how many. Entries that were already waiting on the server's disk normally stay there and are saved at the next start. But they often wait on the same disk: if their file was hit, too, the server log says that it "will be set aside at the next start", and those entries aren't saved. In our one test of the next start, after 8 seconds without the disk, all 80 waiting entries were saved, once each. Recording hadn't stopped in that test, and the waiting file could still be read. We know this from tests on Windows of the part that saves entries and from the code, not from a server whose drive dropped out.

## SQLITE_VERIFICATION_UNAVAILABLE

If this server used MySQL or PostgreSQL until now, its settings file was probably lost or replaced, and EventTrail now tries SQLite. Don't start the server again before you've read "The settings file is gone" on [[Storage]].

EventTrail can't use SQLite on this server's disk or system. The log doesn't say which part is missing, so check them one by one. After each change, restart the server and run `/eventtrail status`.

**On Windows:** open the properties of the drive that holds the world folder. "File system" has to say NTFS. If it says ReFS or exFAT, or if it's a network drive, move the server's folder to an NTFS drive in the computer.

**On Linux:** run these in the same place where the server runs. In a container, that's inside it.

1. `uname -m`. It has to say `x86_64` (Intel or AMD) or `aarch64` (ARM). With another processor, SQLite can't be used.
2. `stat -f -c %T <the world folder>`. It has to say `ext2/ext3` (also for ext4), `xfs`, `btrfs` or `zfs`. If it doesn't, move the server's folder to such a disk. In Docker, the world has to lie in a volume or, with Docker on Linux, in a folder of the host, not inside the container; in Docker Desktop, use a named volume. On Unraid, use `/mnt/cache/...` instead of `/mnt/user/...`.
3. `uname -r`. If the number is below 5.8, SQLite can't be used. Update Linux, or use MySQL or PostgreSQL. In a container, this is the number of the machine it runs on.
4. `cat /etc/os-release`. If it says Alpine, use an image based on Ubuntu or Debian, or use MySQL or PostgreSQL.
5. If all four are fine, it's most likely the language setting. Set `LC_ALL=C.UTF-8`: with a start script, add `export LC_ALL=C.UTF-8` above the line that starts Java; with a systemd service, add `Environment=LC_ALL=C.UTF-8` under `[Service]`; with Docker, add `-e LC_ALL=C.UTF-8`; in a panel, add a variable of that name, if it lets you.

If nothing helps, use MySQL or PostgreSQL (see [[Storage]]). If EventTrail has never recorded on this server, you lose nothing by switching. Otherwise, keep the old database: its entries aren't copied over.

## STORAGE_INIT_FAILED

EventTrail couldn't start with its database. The message doesn't say why. With MySQL or PostgreSQL, check first that the database is running, and that the host, port, database name, username and password in EventTrail's settings are right. If TLS is on, check these, too:

1. Is the CA file in EventTrail's settings the one that signed the database server's certificate?
2. Does the certificate name exactly the address that stands behind `host=` in the settings?
3. Has the certificate expired?
4. Is TLS switched on at the database, too?

After each change, restart the server and run `/eventtrail status`.

With SQLite, check first that the disk isn't full or write-protected, and that no other program has `eventtrail.db` open. The log doesn't say which of these it is. Then restart the server once. If the code comes back, the log can be damaged, for example because it comes from a backup made while the server ran. Then do this:

1. Stop the server.
2. Move the whole `eventtrail` folder out of the world folder, and keep it. Don't copy a backup over it.
3. Put in the whole `eventtrail` folder from another backup, best from one made while the server was stopped. Take only this folder and not the whole world, so that players keep their progress. The entries since that backup aren't in it. If it reaches back further than `retention.days`, and you want to keep those entries, read "Keeping and removing old entries" on [[Storage]] before you start the server. We haven't tried this in the game.
4. If you have no such backup, leave the folder out. EventTrail then makes a new, empty log and records again. Keep the damaged folder, and open an issue on [GitHub](https://github.com/BetaPetey/EventTrail/issues) with the code.
5. Start the server and run `/eventtrail status`. If the same code comes back, the log wasn't the reason. Stop the server, move the new `eventtrail` folder away, put the first one back, and open an issue with the code.

## STORAGE_SCHEMA_INIT_FAILED

EventTrail reached its database, but couldn't use or make its tables there. The message doesn't say why. Check these in order:

1. Was the database busy, or did the connection break? Look at the database, and restart the Minecraft server once.
2. With MySQL: is it MySQL 8.4 or newer? MariaDB doesn't work.
3. With MySQL or PostgreSQL: does EventTrail's user have all rights on the database?
4. Did this start right after you updated EventTrail, or after you put back a backup from an older version? If the new version has recorded in this database before, go on to 5. If not, it may not be able to use the old database. Stop the server and choose:
   - You need the old entries: put back the EventTrail jar that last recorded in this database.
   - You want the new version: keep the old database, and start with a new, empty one. With SQLite, move the `eventtrail` folder out of the world folder. With MySQL or PostgreSQL, create a new database and enter its name in the settings, on every server that shares it. The old entries aren't copied over.
5. Did the very first start on MySQL break off? Then some tables can be left behind, and every later start is refused. If EventTrail has never recorded there, use a new, empty database.
6. With SQLite: do what `STORAGE_INIT_FAILED` above says about SQLite. It begins with the disk.

If none of these fits, don't make a new database. Keep everything as it is and open an issue on [GitHub](https://github.com/BetaPetey/EventTrail/issues) with the code.

## SQLITE_OWNER_CONFLICT and SQLITE_ACCESS_DENIED

- `SQLITE_OWNER_CONFLICT`: another server, or a Java process left over from this one, still uses the same world folder. End it, and then start again. Don't delete the lock file.
- `SQLITE_ACCESS_DENIED`: the user that runs the server may not read or write a file in the world's `eventtrail` folder. Give it that right, and start again.

## Another code

Don't delete or change anything in the `eventtrail` folder. Check that the disk isn't full or write-protected, and restart the server once. If the code comes back, open an issue on [GitHub](https://github.com/BetaPetey/EventTrail/issues) with it. If it's `SQLITE_RECOVERY_REVIEW_REQUIRED`, `eventtrail.db` is missing, but other files of the same log are still there. Put back the `eventtrail.db` that belongs to them. Never put one from a backup beside them: if you only have a backup, do what `STORAGE_INIT_FAILED` above says about a damaged log. If it's `AUDIT_WRITER_STOPPED`, EventTrail's saving stopped because of an unexpected error. Nothing is recorded until you restart the server, and the entries that were still waiting in memory are lost, up to 4,096.

## A warning about Supplementaries

The server log can say `[EVENTTRAIL_COMPATIBILITY] Supplementaries (supplementaries): adapter integrity check failed`, with a reason in brackets, and near the end `That action was not recorded; the adapter stays on.` EventTrail goes on recording; only that one action is missing from the log. If the reason speaks of a cannon, EventTrail couldn't tell whose shot it was, so what the shot did can have no entry. If it speaks of a Quiver, an arrow went into one without an entry. You don't have to do anything.
