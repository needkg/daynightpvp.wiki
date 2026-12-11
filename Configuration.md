# Configuration

You can change every setting in the [[Menu]] by clicking, or edit the files by hand and type `/dnp reload`. The list of every setting is in the [[Settings Reference]].

## Files

```
plugins/DayNightPvP/
  config.yml            language, update checker, leaderboard and database
  profiles/default.yml  reusable settings (create more profiles as you like)
  worlds/<world>.yml    one file per managed world; the file existing = world managed
  tiers/<name>.yml      perks for players holding dnp.tier.<name> (an example vip.yml is created whenever the tiers/ folder is missing)
  lang/<code>.yml       messages (en-US, pt-BR, es-ES, ru-RU; add your own)
  data/state.yml        internal; restores game rules when custom day length is turned off
  data/dnp.db           the leaderboard, when it uses SQLite
```

## Worlds and profiles

A world file picks a profile and overrides only what it needs:

```yaml
profile: default
time:
  night-starts-at: 13000
notify:
  boss-bar:
    enabled: true
```

The value of every setting is chosen in this order: the world file, then the profile, then the built-in default. A tier can also change a few settings for the players who hold it: see [[Tiers]].

Invalid values fall back to the next level and the log tells you the file, the path and the valid range. The plugin never disables itself because of a bad configuration.

## Messages

Messages use `&` color codes and `&#RRGGBB` hex colors. The files in `lang/` are nested by context (`phase.day.chat`, `commands.help.title`, and so on). A language you add yourself uses the English text for any message it leaves out.

Sounds are registry keys such as `minecraft:entity.ghast.ambient`: see [[Sounds]].

## Order in which each hit is checked

The first rule that decides wins: attacker immune, victim immune, victim protected, attacker bypass, WorldGuard day flag, world phase, GriefPrevention claim.

## Worlds without a clock

The Nether and similar worlds have no day and night of their own. They can follow the phase of another world with `time.follow-world`. When you add one in the [[Menu]], the plugin makes it follow the first managed world that has a clock; if there is none, it sets `pvp.mode` to `always` for it.
