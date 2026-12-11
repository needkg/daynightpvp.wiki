# WorldGuard

When WorldGuard is installed, DayNightPvP registers one flag.

```
allow-pvp-on-day   Allows PvP during the day inside a region (both players must be inside)
```

Set it on a region with WorldGuard's own command, for example `/region flag arena allow-pvp-on-day allow`. It is one of the rules checked for every hit, as listed in [[Configuration]].

If WorldGuard is missing or fails to load, only this feature turns off and the log says why.
