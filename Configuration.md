The server's settings are in `config/eventtrail-server.properties`, created on first start. EventTrail reads the file when the server starts, so a change applies after a restart. Stop the server before you edit it: at start EventTrail can write the file again in its own order. Your own comments and valid values stay.

## Main settings

- `retention.days` (90; 0 to 36500; 0 turns off clean-up of old entries. With a smaller number, or when you change 0 to another number, older entries are deleted from the next start on, without a question; see [[Storage]]);
- `retention.reclaim.enabled` (`true`; lets EventTrail give free space back on suitable SQLite files while the server is idle; with `retention.days=0` it does nothing);
- `lookup.maxRadiusBlocks` (500; 1 to 10000);
- `lookup.maxDaysWithoutExtendedPermission` (0: no limit; 0 to 36500; see [[Permissions]]);
- `inspect.pageSize` (5; 1 to 50; inspect mode only, as lookups use `per-page:`);
- `permissions.source` (not written by default; `auto` when absent; see [[Permissions]]);
- `permissions.operatorLevel` (3; 1 to 4; the operator level a player needs when the operator check decides; see [[Permissions]]).

## Recording switches

Each is `true` by default. Set to `false`, it turns off one kind of entry:

- `recording.blocks.multiPlace.enabled` (the other parts of a block made of several parts, such as the second half of a door; the first part is always recorded);
- `recording.blocks.explosions.enabled`;
- `recording.containers.access.enabled` (container opens and closes);
- `recording.containers.deposits.enabled` and `recording.containers.withdrawals.enabled`;
- `recording.entities.kills.enabled` and `recording.players.deaths.enabled`;
- `recording.items.drops.enabled` and `recording.items.pickups.enabled`; and
- `recording.items.uses.enabled` (arrows and fireworks used in bows and crossbows).

Ordinary block breaks and placements have no switch, so you can't turn them off.

## Database

- `database.backend` (`sqlite`, `mysql` or `postgresql`; default `sqlite`);
- `database.serverId` (blank; required for `mysql` and `postgresql`, up to 64 characters; see [[Storage]]);
- `database.poolSize` (10; 1 to 50), `database.connectionTimeoutMs` (10000; 1000 to 60000) and `database.queryTimeoutSeconds` (30; 1 to 300);
- `database.spool.enabled` (`true`) and `database.spool.maxMegabytes` (512; 64 to 65536);
- `database.sqlite.synchronous` (`FULL` or `NORMAL`; default `FULL`);
- `database.mysql.host` (`127.0.0.1`), `.port` (3306), `.database` (`eventtrail`), `.username` (`eventtrail`), `.password` (blank), `.ssl` (`false`) and `.sslCaFile` (blank); and
- `database.postgresql.host` (`127.0.0.1`), `.port` (5432), `.database` (`eventtrail`), `.username` (`eventtrail`), `.password` (blank), `.ssl` (`false`) and `.sslCaFile` (blank).

The MySQL and PostgreSQL settings are used only when that backend is chosen. TLS rules are on the [[Storage]] page. With MySQL or PostgreSQL, leave `database.poolSize` and `database.spool.enabled` at their defaults: with a very small pool and no spool, entries can be lost during a long search. See [[Known Limits]], "Database and lookups".

In this file a backslash is special: write `\\` for each `\`, in a password and in a path such as `sslCaFile`. In a path you can also write `/`, for example `C:/certs/ca.pem`. Use only plain letters, digits and ordinary signs in the password, the user name and the server ID. Any other letter is read wrong unless you write it as a code, such as `\u00e9` for an e with an acute accent. A single backslash at the end of a line also swallows the next line, for example the one that switches TLS on. So never end a line that way: EventTrail can then connect without encryption, without a warning, and write `ssl=false` into the file. If you use TLS, look at `/eventtrail status` after each change to this file: it has to say `TLS: Active`.

If the swallowed line is the one with the password, the server log can show your password, or a part of it. If the line before it is `database.serverId`, `/eventtrail status` can show it, too. You usually notice it because EventTrail can't log in to the database, or the server doesn't start. If you've filled in the password since then, look at `Server ID` in `/eventtrail status`: there must be nothing behind your server's own ID. If that has happened:

1. Stop the server, and change the password at the database. If other servers use the same account, they need the new password, too.
2. In this file, take the backslash out. If EventTrail has already joined the two lines into one, take the second one out of it.
3. Write the new password into its own line. There has to be only one such line, and EventTrail may have made an empty one further down.
4. Start the server again.

The old password can also stay in EventTrail's database, so don't use it again. If the line before it was `database.serverId`, entries made until then stay under the wrong server name, and searches don't show them any more. Don't post the old log or an old crash report anywhere, for example in a bug report.

Keep database passwords only in the server's own configuration file.

## Values EventTrail cannot use

Most numbers outside their range are moved to the nearest allowed value, and most values that are not a whole number are replaced by the default. EventTrail writes the new value into the file without a warning. For example, `retention.days=-1` becomes `0`, which keeps everything. A `true`/`false` setting with any other value uses its default and logs a warning.

These stop the whole server from starting, with an error in the server log that says what is wrong:

- a `retention.days` that is not a whole number, such as `365d`. No entries are deleted;
- a `lookup.maxDaysWithoutExtendedPermission` or `permissions.operatorLevel` that is not a whole number in its range;
- an unknown `database.backend`, or a `database.sqlite.synchronous` other than `FULL` or `NORMAL`;
- with MySQL or PostgreSQL chosen: a blank or too long `database.serverId`, an `ssl` value other than `true` or `false`, or a CA file that breaks the rules on the [[Storage]] page;
- any of `retention.days`, `inspect.pageSize`, `lookup.maxRadiusBlocks`, `permissions.source`, `permissions.operatorLevel` or a `recording.*` switch given twice with different values;
- a settings file that cannot be read or saved, that is a link, that is larger than 1 MiB, or that holds a `\u` without a whole code behind it, as in `C:\users` with a single backslash.

Any other key given twice takes the last value in the file.
