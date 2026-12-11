# Settings Reference

## profiles/default.yml

This is the file that the plugin creates on the first start. It lists every setting with its accepted values and its default, and the comments explain what each one does. The same settings can be written in a profile, in a world file or, for a few of them, in a tier, and the [[Menu]] shows all of them.

A setting you leave out uses the value of the next level: the world file, then the profile, then the built-in default (see [[Configuration]]).

```yaml
# Default profile. Worlds use it unless their file says otherwise.
# A world file only needs the settings that differ from its profile.

# TIME: when day and night happen
time:
  # Sets the time of day when night starts. The value 0 is sunrise, 6000 is noon, 12000 is sunset and 18000 is midnight.
  # Accepted values: 1 to 23999
  night-starts-at: 12000

  custom-cycle:
    # When true, day and night last the number of real seconds set below instead of the normal Minecraft duration.
    enabled: false
    # How many real seconds the day lasts when the custom cycle is enabled.
    # Accepted values: 1 to 86400
    day-seconds: 600
    # How many real seconds the night lasts when the custom cycle is enabled.
    # Accepted values: 1 to 86400
    night-seconds: 600

# SLEEP: whether sleeping makes the night pass, and how many players it takes
sleep:
  # When true, sleeping makes the night pass in this world when enough players are asleep. When false, players can still lie in a bed and set their respawn point, but the night does not pass. This only applies to worlds that have a clock of their own, so the Nether and worlds that follow another world are not affected.
  allowed: true
  # The percentage of the players in the world who must be asleep for the night to pass. For example, 50 means that half of the players must be asleep. Spectators are not counted.
  # Accepted values: 1 to 100
  players-needed-percent: 100

  animation:
    # When true, the night passes quickly in front of the players, with a title on the screen that shows the time of day, instead of jumping to the morning at once.
    enabled: false
    # How many real seconds the night takes to pass when the animation is enabled.
    # Accepted values: 1 to 120
    seconds: 10
    # How the time of day is written in the animation title. The value 24h shows 18:30 and the value 12h shows 6:30 PM.
    # Accepted values: 24h, 12h
    clock-format: 24h

  progress:
    # When true, players in the world receive a chat message telling how many players are asleep and how many are needed for the night to pass.
    chat: true
    # When true, the same information is shown above the hotbar of the players in the world.
    action-bar: false

# PVP: the basic rules
pvp:
  # Sets when players can fight each other. The value cycle allows combat only at night, the value always allows it at any time and the value never forbids it.
  # Accepted values: cycle, always, never
  mode: cycle
  # When true, a potion, an arrow or a fire charge fired by a dispenser does not hurt players while combat is off in this world, and never hurts a player who is protected or immune. When false, dispensers always hurt players. Players who fire at each other are not affected by this setting.
  block-traps: true

  keep:
    # The percentage of hotbar stacks a player keeps when killed by another player. The other stacks drop where the player died.
    # Accepted values: 0 to 100
    hotbar: 0
    # The percentage of main inventory stacks a player keeps when killed by another player. The other stacks drop where the player died.
    # Accepted values: 0 to 100
    inventory: 0
    # The percentage of armor pieces a player keeps when killed by another player. The other pieces drop where the player died.
    # Accepted values: 0 to 100
    armor: 0
    # The percentage of the offhand item a player keeps when killed by another player. The offhand holds a single stack, so the item is usually kept whole or dropped whole.
    # Accepted values: 0 to 100
    offhand: 0
    # When true, the percentage applies to the items inside each stack, so a player can keep part of a stack. When false, each stack is kept whole or dropped whole.
    split-stacks: false

# PROTECTION: who cannot be hit, and where
protection:
  # How many seconds of protection from combat a player gets after joining the server for the first time. The time only counts while the player is online. Use 0 to turn it off.
  # Accepted values: 0 to 604800
  newbie-seconds: 0
  # How many seconds of protection from combat a player gets after respawning. Use 0 to turn it off.
  # Accepted values: 0 to 3600
  respawn-seconds: 0
  # When true, players can fight inside GriefPrevention claims whenever combat is allowed in the world. When false, those claims are protected from combat.
  allow-pvp-in-claims: false

# DIFFICULTY: changes with day and night
difficulty:
  # When true, the world uses the day difficulty from sunrise and the night difficulty from sunset.
  enabled: false
  # The difficulty the world uses during the day. It only applies when the difficulty change is enabled.
  # Accepted values: PEACEFUL, EASY, NORMAL, HARD
  day: NORMAL
  # The difficulty the world uses during the night. It only applies when the difficulty change is enabled.
  # Accepted values: PEACEFUL, EASY, NORMAL, HARD
  night: HARD

# NOTIFICATIONS: what players see when day or night starts
notify:
  chat:
    # When true, players in the world receive a chat message when day or night starts.
    phase-change: true
    # When true, a player is told in the chat that combat is not allowed when their hit on another player is blocked.
    pvp-blocked: true

  title:
    # When true, players in the world see a large title on the screen when day or night starts.
    enabled: true
    # How many seconds the title takes to appear.
    # Accepted values: 0.0 to 30.0
    fade-in: 1.0
    # How many seconds the title stays fully visible.
    # Accepted values: 0.0 to 30.0
    stay: 1.0
    # How many seconds the title takes to disappear.
    # Accepted values: 0.0 to 30.0
    fade-out: 1.0

  sound:
    # When true, players in the world hear a sound when day or night starts.
    enabled: true
    day:
      # The sound played when the day starts.
      name: minecraft:entity.chicken.ambient
      # How loud the daybreak sound is.
      # Accepted values: 0.0 to 1.0
      volume: 1.0
      # How low or high the daybreak sound is. The value 1 is the normal pitch.
      # Accepted values: 0.5 to 2.0
      pitch: 1.0
    night:
      # The sound played when the night starts.
      name: minecraft:entity.ghast.ambient
      # How loud the nightfall sound is.
      # Accepted values: 0.0 to 1.0
      volume: 1.0
      # How low or high the nightfall sound is. The value 1 is the normal pitch.
      # Accepted values: 0.5 to 2.0
      pitch: 1.0

  countdown:
    # When true, countdown messages are sent in the chat before day or night starts, at the moments listed in notify.countdown.seconds.
    enabled: false
    # The numbers of seconds before the change at which a countdown message is sent. For example, 60 and 10 send one message one minute before the change and another ten seconds before it.
    # Accepted values: 1 to 86400
    seconds:
    - 60
    - 30
    - 10
    - 5
    - 4
    - 3
    - 2
    - 1

  boss-bar:
    # When true, a bar at the top of the screen shows the time left until day or night starts.
    enabled: false
    # Whether the boss bar is solid or divided into segments.
    # Accepted values: SOLID, SEGMENTED_6, SEGMENTED_10, SEGMENTED_12, SEGMENTED_20
    style: SOLID
    color:
      # The color of the boss bar during the day.
      # Accepted values: PINK, BLUE, RED, GREEN, YELLOW, PURPLE, WHITE
      day: YELLOW
      # The color of the boss bar during the night.
      # Accepted values: PINK, BLUE, RED, GREEN, YELLOW, PURPLE, WHITE
      night: PURPLE

# DEATH PENALTY: money lost when killed by a player
death-penalty:
  # When true, a player killed by another player loses a percentage of their money. This needs a money plugin that works with Vault. The percentage comes from the permission dnp.losemoney.<percentage>, for example dnp.losemoney.10 for ten percent.
  enabled: false
  # When true, money is only lost if the death happens at night. When false, it is lost at any time of the day.
  only-at-night: true
  # When true, the money lost by the player who died is given to the player who killed them. When false, that money simply disappears.
  killer-gets-money: true
  # The most money a player can lose in a single death, however high the percentage is. Use 0 for no limit.
  # Accepted values: 0.0 or more
  max-amount: 0.0

# TIERS: perks from tiers/<name>.yml, given by the permission dnp.tier.<name>
tiers:
  # When true, players who have the permission of a tier (dnp.tier.<name>) receive its benefits in this world. When false, tiers are ignored here and every player uses the values of the world itself.
  enabled: true

# LEADERBOARD: how kills and deaths between players are counted
ranking:
  # How many minutes must pass before the same player killing the same player again counts for the leaderboard. This stops two players from taking turns killing each other to climb the leaderboard. Use 0 to count every kill.
  # Accepted values: 0 to 1440
  repeat-kill-minutes: 10
```

## config.yml

The global settings: the language, the update checker, the leaderboard and its database. The leaderboard is explained in [[Leaderboard]].

```yaml
# DayNightPvP - global settings.
# Per-world settings live in worlds/<world>.yml, and reusable groups of settings live in profiles/<name>.yml.

# The version of this file's layout. Please do not change it.
config-version: 2

# When true, administrators are told when they join if a newer version of the plugin is available.
update-checker: true

# The language of the plugin's messages. Use en-US, pt-BR, es-ES, ru-RU or the name of any file you add to lang/<code>.yml.
language: en-US

# The leaderboard of kills and deaths between players. Use /dnp top to see it.
ranking:
  # When true, kills and deaths between players are counted for the leaderboard. Set it to false to turn the leaderboard off.
  enabled: true
  # The time zone that decides when each week of the leaderboard starts and ends, for example UTC or America/Sao_Paulo.
  timezone: UTC
  # How many weeks of weekly results are kept. The results of all time are always kept.
  retention-weeks: 12

# Where the leaderboard is stored. These settings only matter when the leaderboard is enabled.
database:
  # The kind of database: sqlite, mysql or mariadb. The value sqlite needs no setup and stores the leaderboard in the file data/dnp.db inside the plugin folder.
  type: sqlite
  # The address of the database server. It is only used when the type is mysql or mariadb.
  host: localhost
  # The port of the database server. It is only used when the type is mysql or mariadb.
  port: 3306
  # The name of the database. It is only used when the type is mysql or mariadb.
  name: daynightpvp
  # The user that connects to the database. It is only used when the type is mysql or mariadb.
  user: root
  # The password of that user. It is only used when the type is mysql or mariadb.
  password: ""
  # Text placed before the name of every table, so that several servers can share one database.
  table-prefix: dnp_
```
