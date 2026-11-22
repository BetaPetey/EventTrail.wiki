The server's settings are in `config/eventtrail-server.properties`, created on first start. Main settings:

- `retention.days` (90; 0 turns off clean-up of old entries);
- `lookup.maxRadiusBlocks` (500);
- `lookup.maxDaysWithoutExtendedPermission` (0: no limit);
- `inspect.pageSize` (5);
- `permissions.source` (not written by default; `auto` when absent; see [[Permissions]]);
- `database.backend` (`sqlite`, `mysql` or `postgresql`), `database.serverId`, and each backend's connection and TLS settings (see [[Storage]]); and
- the `recording.*.enabled` switches, all on by default, which turn off single kinds of entry.

Keep database passwords only in the server's own configuration file.