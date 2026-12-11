# Sounds

Sounds in `notify.sound.day.name` and `notify.sound.night.name` are Minecraft sound keys:

```yaml
notify:
  sound:
    enabled: true
    night:
      name: "minecraft:entity.ghast.ambient"
      volume: 1.0
      pitch: 1.0
```

- Use the key with its namespace (`minecraft:...`). The part after the colon is the sound name from the game, lowercase with dots, for example `block.note_block.bell` or `entity.wither.spawn`.
- The full list of sound names is on the Minecraft Wiki ("Sounds.json" / "Sound events"). In game, type `/playsound minecraft:` and press Tab to see every key.
- `volume` goes from `0.0` to `1.0`.
- `pitch` goes from `0.5` to `2.0`. The value `1.0` is the normal pitch, lower values sound deeper and higher values sound sharper.
- In the [[Menu]], the sound name is a text setting: type the name in the chat, with or without `minecraft:`.
- An unknown key logs one warning and plays nothing.

## From 1.x

1.x used enum names such as `ENTITY_GHAST_AMBIENT`. 2.0 does not convert them: write the key instead, lowercase with dots (`minecraft:entity.ghast.ambient`).
