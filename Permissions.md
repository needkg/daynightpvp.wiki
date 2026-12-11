# Permissions

| Permission | Default | Effect |
|---|---|---|
| `dnp.admin` | op | Opens the menu and allows every command (`/dnp help`, `status` for every world, `reload`, `pvp`, `why`, `stats` and `ranking`); also receives update notices |
| `dnp.status` | everyone | `/dnp` and `/dnp status` show the status of the world the player is in |
| `dnp.top` | everyone | `/dnp top` shows the leaderboard |
| `dnp.bypass` | nobody | Can hit any player who is not immune or protected, ignoring the day rule, claims and the WorldGuard flag |
| `dnp.immune` | nobody | Cannot hit or be hit |
| `dnp.losemoney.<1-100>` | nobody | Percent of money lost on death; the highest one wins |
| `dnp.rank.<name>` | nobody, except operators | Applies the rank in `ranks/<name>.yml`; the highest `priority` wins. `dnp.rank.*` applies every rank, so the highest priority wins. Operators hold every rank permission unless your permissions plugin denies it to them, so an operator also gets the rank with the highest priority: test ranks with an account that is not an operator |
