# Menu

Administrators open the menu by typing `/dnp` in the game. The menu changes the same files described in [[Configuration]] and applies each change at once, so you do not need to restart the server or to know the names of the settings. The console cannot open a chest, so `help`, `status` and `reload` are also available as text commands. The menu checks the permission `dnp.admin` at every click: if an administrator loses it while the menu is open, the next click closes the menu.

The main menu has five buttons.

| Button | What it does |
|---|---|
| Worlds | Lists the managed worlds with their profile, phase, combat state and time left. Open a world to change its profile or its settings, or to remove it. **Add a world** lists the loaded worlds that are not managed yet; the world you pick starts with the profile `default`. |
| Profiles | Lists the profiles and how many worlds use each one. You can create, duplicate, change and delete profiles. |
| Tiers | Lists the tiers with their priority and permission. You can create, duplicate, change and delete tiers. |
| Language | Lists the files in the folder `lang/`. Click one to change the language of the menu and of the messages. The choice is saved in `config.yml`, and the comments in that file are kept. |
| Reload | Does the same as `/dnp reload`. |

If the file of a world cannot be read, for example because of a typing mistake in the YAML, the world appears in red in the list and the only thing you can do with it is remove it. Correct the file and reload the plugin to use the world again.

## How worlds, profiles and tiers relate

- A world uses one profile, which is `default` unless you choose another one. The value of each setting comes from the file of the world if the world sets it there, otherwise from its profile, otherwise from the default of the plugin. Every setting in the menu shows where its current value comes from.
- Changing a value in a profile changes every world that uses the profile and does not set that value itself. The menu shows how many worlds are affected.
- A tier does not belong to a world. It applies to the players who have the permission `dnp.tier.<name>`, which the tier screen shows, in every world where tiers are enabled. A tier sets only the values listed on its screen. The tier with the highest priority wins as a whole, and the values it does not set come from the world where the player is.
- A world without day and night of its own, such as the Nether, needs another world to follow. When you add one, the plugin makes it follow the first managed world that has a clock. If there is none, the plugin sets `pvp.mode` to `always` for it.

## Screens

- **World:** the buttons are Profile (shows the current profile and lets you pick another one, with the worlds that use each profile), then one button for each group of settings: Time, PvP, Protection, Difficulty, Notifications, Death penalty and Tiers. **Remove this world** asks for confirmation first.
- **Profile:** the item **Worlds using this profile**, the same groups of settings (without the setting World to follow, which only a world can have), **Duplicate this profile** and **Delete this profile**. The profile `default` cannot be deleted, and neither can a profile that a world still uses: the message lists those worlds.
- **Tier:** **Priority** (a whole number from 0 to 1000), **Permission** (the name to give to your players), **Settings of this tier** (the values a tier can set: which items players keep when another player kills them, and the protection time after respawning), **Duplicate this tier** and **Delete this tier**.

## Changing a value

Every setting shows its current value, where the value comes from, and its minimum and maximum when it has them.

- **On and off settings, and settings with a few options:** one left click saves the change. Each click on a setting with options moves to the next option.
- **Numbers:** a left click opens a screen with buttons to add or subtract, **Type a value** to type the number in the chat, **Confirm** to save it and **Cancel** to leave without saving.
- **Texts** (the sound names and the world to follow): a left click asks you to type the value in the chat.
- **Lists** (the seconds of the countdown): a left click opens a screen where you click a number to remove it, add a new number, or restore the default list.
- **Right click** restores the default: the value is removed from the file of that world or profile, so it comes from the next level again. In a tier, a right click makes the tier stop setting the value, so players use the value of the world where they are.

## Typing a value in the chat

When the menu needs a value, it closes the chest and sends messages that say what to type, with examples. What you type is not sent to the other players. If the value is not accepted, the plugin explains why and you can try again. You have 60 seconds to answer.

To cancel, click the red **[Cancel]** text in the chat, or type the word `cancel`. The word of the active language works as well, for example `cancelar` in Brazilian Portuguese and Spanish or `отмена` in Russian. The menu then opens again and nothing is changed. If the 60 seconds pass, nothing is changed either, and you can open the menu again with `/dnp`. The request also ends when you leave the game or open the menu again.

- **Sound names** may be typed with or without `minecraft:`, for example `entity.chicken.ambient`. To see the sounds that exist, type `/playsound ` in the chat without sending it and press the Tab key. The volume and the pitch of each sound are separate settings.
- **Names of profiles and tiers** become file names. Use only lowercase letters, digits, hyphens and underscores, without spaces, with up to 32 characters, and a name that is not already in use.
- **Numbers** accept decimals when the setting does, written with a dot, for example `0.5`.

## Removed files

Removing a world, or deleting a profile or a tier, never erases the file. It is moved to the folder `.removed` inside `worlds/`, `profiles/` or `tiers/`, with the date and the time added to its name, for example `tiers/.removed/vip-20261210-093000.yml`. To bring it back, move the file to its folder, remove the date and the time from its name and run `/dnp reload`.
