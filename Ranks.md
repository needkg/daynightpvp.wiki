# Ranks

A rank overrides a few per-player settings for whoever holds the permission `dnp.rank.<name>` (give it to a group in your permissions plugin). The file name of a rank must be in lowercase, for example `ranks/vip.yml`: a file such as `VIP.yml` is ignored and a warning in the server log asks you to rename it. You can also create and change ranks in the [[Menu]]. Only `pvp.keep.*` (including `pvp.keep.split-stacks`) and `protection.respawn-seconds` can be set in a rank; the rank with the highest `priority` wins as a whole, and anything it leaves out falls back to the world. Resolution: rank, then world file, profile and default. `ranks.enabled: false` turns ranks off in a world.

```yaml
# ranks/vip.yml
priority: 10
pvp:
  keep:
    hotbar: 100     # percent of stacks kept
    inventory: 50
    armor: 100
    offhand: 100
    split-stacks: true   # apply the percent to the items inside each stack
protection:
  respawn-seconds: 30
```

With every `pvp.keep.*` at 0 (the default) a death works as in vanilla. If the server or another plugin already keeps the whole inventory, partial keep does nothing. Items with Curse of Vanishing that are kept stay in the inventory. Each slice keeps that percentage of its stacks, chosen at random (so a lone stack, such as the offhand, is kept at 50% or more and lost below that; use `split-stacks` for real probabilities); by default a stack is kept or lost whole. With `pvp.keep.split-stacks: true` the percent applies to the items inside each stack instead: 75% of a stack of 64 keeps 48 and drops 16, and a single item (a sword) is kept with that chance.
