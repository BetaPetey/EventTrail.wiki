The console message `AUDIT LOGGING DISABLED - [CODE]` means EventTrail is not recording new events, and events missed meanwhile are not filled in later. Players online with `command.eventtrail.status` are also warned in chat, with the same code.

1. Run `/eventtrail status` for the reason and the safe next step.
2. Keep the code and the whole database, files included, before you change anything.
3. Do not create an empty database in its place or switch backends to get past it.

Recording is back only when EventTrail says so (`EventTrail audit logging resumed`, also shown to those players) and `/eventtrail status` confirms it.

