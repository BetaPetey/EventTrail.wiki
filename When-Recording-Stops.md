The console message `AUDIT LOGGING DISABLED - [CODE]` means EventTrail is not recording new events, and events missed meanwhile are not filled in later.

1. Run `/eventtrail status` for the reason and the safe next step.
2. Keep the code and the whole database, files included, before you change anything.
3. Do not create an empty database in its place or switch backends to get past it.

Recording is back only when EventTrail says so and `/eventtrail status` confirms it.