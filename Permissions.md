## Permission nodes

- `command.eventtrail.inspect`
- `command.eventtrail.lookup`
- `command.eventtrail.page`
- `command.eventtrail.status`
- `command.eventtrail.lookup.world`
- `command.eventtrail.lookup.global`
- `command.eventtrail.lookup.extended`
- `command.eventtrail.teleport`

`command.eventtrail` only makes the command root visible; it grants nothing else. `command.eventtrail.status` also covers `/eventtrail maintenance status`. `command.eventtrail.lookup.extended` matters only when `lookup.maxDaysWithoutExtendedPermission` is set above 0: it then allows longer time windows, and grants nothing else.

## Permission source

EventTrail uses one permission source for players, chosen at server start. By default (`permissions.source=auto`) it uses the first that applies:

1. **LuckPerms**, when it is installed. An unset node is denied, and operator status does not bypass it.
2. **Another NeoForge permission handler**, when LuckPerms is not installed and NeoForge's active handler is not its default one (`neoforge:default_handler`). That handler decides through NeoForge's permission API.
3. **FTB Ranks**, when neither of the above applies and FTB Ranks is installed. Only a value set on exactly the node being checked counts; other nodes fall back to the operator check.
4. **The operator check**: operators are allowed, other players are not.

`permissions.source` can also be `luckperms`, `neoforge`, `ftbranks` or `operator` to use only that source. If the chosen source is not installed, or the value is not known, EventTrail uses the operator check and logs a warning; it never falls back to another permission mod on its own. A change applies after a restart.

The server console and RCON are always allowed. Command blocks, functions, fake players and other non-player sources are denied. At start-up EventTrail logs one line naming the permission source and what chose it, for example:

~~~
EventTrail permissions: LuckPerms (unset nodes are denied), chosen by auto
~~~

## FTB Ranks alongside LuckPerms

FTB Ranks also gates commands by itself, under names built from the command path (such as `command.eventtrail` and `command.eventtrail.lookup`). A value an FTB Ranks rank sets on such a name, or on a parent name, allows or denies that command for that player whatever EventTrail's source says. To keep LuckPerms in charge on a server with both, leave every `command.eventtrail` name, and broad entries such as `command` or `command.*`, out of the FTB Ranks rank files.