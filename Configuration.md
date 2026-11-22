The server's settings are in `config/eventtrail-server.properties`, created on first start. EventTrail reads the file when the server starts, so a change applies after a restart.

## Main settings

- `retention.days` (90; 0 to 36500; 0 turns off clean-up of old entries; see [[Storage]]);
- `retention.reclaim.enabled` (`true`; lets EventTrail give free space back on suitable SQLite files while the server is idle);
- `lookup.maxRadiusBlocks` (500; 1 to 10000);
- `lookup.maxDaysWithoutExtendedPermission` (0: no limit; 0 to 36500; see [[Permissions]]);
- `inspect.pageSize` (5; 1 to 50; inspect mode only, as lookups use `per-page:`);
- `permissions.source` (not written by default; `auto` when absent; see [[Permissions]]).

## Recording switches

Each is `true` by default and turns off one kind of entry:

- `recording.blocks.multiPlace.enabled` (blocks placed several at a time by one placement);
- `recording.blocks.explosions.enabled`;
- `recording.containers.access.enabled` (container opens and closes);
- `recording.containers.deposits.enabled` and `recording.containers.withdrawals.enabled`;
- `recording.entities.kills.enabled` and `recording.players.deaths.enabled`; and
- `recording.items.drops.enabled` and `recording.items.pickups.enabled`.

Ordinary block breaks and placements have no switch; they are always recorded.

## Database

- `database.backend` (`sqlite`, `mysql` or `postgresql`; default `sqlite`);
- `database.serverId` (blank; required for `mysql` and `postgresql`, up to 64 characters; see [[Storage]]);
- `database.poolSize` (10; 1 to 50), `database.connectionTimeoutMs` (10000; 1000 to 60000) and `database.queryTimeoutSeconds` (30; 1 to 300);
- `database.spool.enabled` (`true`) and `database.spool.maxMegabytes` (512; 64 to 65536);
- `database.sqlite.synchronous` (`FULL` or `NORMAL`; default `FULL`);
- `database.mysql.host` (`127.0.0.1`), `.port` (3306), `.database` (`eventtrail`), `.username` (`eventtrail`), `.password` (blank), `.ssl` (`false`) and `.sslCaFile` (blank); and
- `database.postgresql.host` (`127.0.0.1`), `.port` (5432), `.database` (`eventtrail`), `.username` (`eventtrail`), `.password` (blank), `.ssl` (`false`) and `.sslCaFile` (blank).

The MySQL and PostgreSQL settings are used only when that backend is chosen. TLS rules are on the [[Storage]] page.

Keep database passwords only in the server's own configuration file.

## Values EventTrail cannot use

Most numbers outside their range are moved to the nearest allowed value, and a value that is not a number uses the default. A `true`/`false` setting with any other value uses its default and logs a warning.

These are refused instead, with an error at server start, and are not replaced by a default: `lookup.maxDaysWithoutExtendedPermission` outside 0 to 36500, an unknown `database.backend`, a blank or too long `database.serverId` for MySQL or PostgreSQL, a `database.sqlite.synchronous` other than `FULL` or `NORMAL`, an `ssl` value other than `true` or `false` for the chosen backend, a CA file that breaks the rules on the [[Storage]] page, and any of `retention.days`, `inspect.pageSize`, `lookup.maxRadiusBlocks`, `permissions.source` or a `recording.*` switch given twice with different values. Any other key given twice takes the last value in the file.