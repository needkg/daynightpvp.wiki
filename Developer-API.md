# Developer API

```java
DayNightPvPApi api = Bukkit.getServicesManager().load(DayNightPvPApi.class);
api.getPhase(world);            // DAY or NIGHT
api.isPvpAllowed(world);        // world rules only
api.getTimeUntilChange(world);  // Optional<Duration>, empty = clock stopped
api.canDamage(attacker, victim);// full damage rules, no messages or side effects
```

`PvpPhaseChangeEvent` fires on every phase change. Only the `org.callv2.daynightpvp.api` package is public; everything else may change.
