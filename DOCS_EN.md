# Your own server right in the browser

The complete anotherstrike guide: run it, tune it, and invent your own game rules.

- [About](#about-the-project)
- [CS comparison](#comparison-with-the-original-cs-16)
- [Start](#start)
- [Running](#running)
- [Site files](#site-files)
- [For players](#for-players)
- [server.ini](#serverini)
- [mods.ini](#modsini)
- [Admin](#admin)
- [Functions](#functions)
- [Maps, bots, help](#maps-bots-help)
- [Mods](#mods)

## About the project

anotherstrike is a standalone multiplayer shooter in the spirit of Counter-Strike 1.6 that runs in the browser. Players install nothing: they open a link and join. It reads GoldSrc maps and models (`.bsp` v30, `.mdl` v10) but runs on its own code, not on Valve’s engine.

### What it consists of

| Part      | What it does                                        | Written in              |
|-----------|-----------------------------------------------------|-------------------------|
| Server    | game rules, physics, hit detection, mods, database  | C, SQLite               |
| Client    | graphics, movement prediction, HUD                  | C → WebAssembly, WebGL2 |
| Web layer | loading, menus, console, sound, touch controls      | JavaScript              |
| Bots      | a separate program that joins like ordinary players | C                       |

## Comparison with the original CS 1.6

This compares the base game without mods. Mods can add or change a lot.

### Technology

| Aspect             | CS 1.6                    | anotherstrike                                                                |
|--------------------|---------------------------|------------------------------------------------------------------------------|
| How to play        | installed game            | a link in the browser, with touch controls                                   |
| Engine             | GoldSrc                   | custom, C and WebGL2                                                         |
| Networking         | UDP                       | WebSocket (ws / wss)                                                         |
| Players per server | up to 32                  | configurable, 200 by default; the real limit depends on hardware and network |
| Extensions         | Metamod, AMX Mod X (Pawn) | mods in C with hot reload; AMXX plugins do not run                           |

### Gameplay

| Aspect               | CS 1.6                                            | anotherstrike                                                                 |
|----------------------|---------------------------------------------------|-------------------------------------------------------------------------------|
| Round objectives     | bomb, hostages                                    | so far only eliminating the enemy; when time runs out CT wins                 |
| Buying weapons       | with money in a buy zone                          | no economy; chosen in the gunmenu mod menu, or unlocked with XP in gunxp      |
| Weapons              | 24 firearms, knife, 3 grenades, shield            | the same 24 firearms, knife and 3 grenades; no shield                         |
| Recoil               | original                                          | ported from ReGameDLL_CS; AK-47 and M4A1 spread is off by default (gv_spread) |
| Armor                | vest and helmet, protection depends on the weapon | simplified: absorbs 15% of damage from players, no helmet                     |
| Bunny hop            | speed is capped, stamina applies                  | no cap or stamina by default (gv_bhopcap, gv_stamina)                         |
| Spectators and radar | both                                              | spectators only, no radar                                                     |
| Extras               | through plugins                                   | ready mods: admin, deathmatch, zombie, map vote, statistics, weather          |

This is an independent project and is not affiliated with Valve.

## Start

In just a few minutes you'll have your own server to invite friends to. Only two steps.

1.  **Run it**Pick a map and a port.[How to run](#install)
2.  **Tune it**Gravity, rounds, mods.[Settings](#server)

## Running

The server is a ready-made program — you just start it. Open a terminal in the server folder.

### Linux

``` text
./anotherstrike -map fy_pool_day
```

### Windows

``` text
anotherstrike.exe -map fy_pool_day
runserver.bat              # сайт с игрой и сервер сразу
```

After `runserver.bat`, open `http://localhost:8000` in your browser.

> **Tip.** If the client isn't in `..\client\project`, edit the `SITE` line in `runserver.bat`.

### Running permanently on a VPS

To make the server start automatically and restart on crash, create `/etc/systemd/system/anotherstrike.service`:

``` text
[Unit]
Description=anotherstrike
After=network.target

[Service]
WorkingDirectory=/opt/anotherstrike
ExecStart=/opt/anotherstrike/anotherstrike -map fy_pool_day -port 27015
Restart=always

[Install]
WantedBy=multi-user.target
```

``` text
sudo systemctl enable --now anotherstrike
journalctl -u anotherstrike -f     # смотреть лог
```

### Your own domain and HTTPS

If the site is served over `https`, the game connects to `wss://your-domain/csws`. A Caddy example that obtains the certificate itself:

``` text
example.com {
    reverse_proxy /csws 127.0.0.1:27015
    root * /opt/anotherstrike/site
    file_server
}
```

## Site files

The game runs in a browser, so all of its files live on the website. The total is about 66 MB. You don't have to keep everything in one big `engine.data`: models, sounds, sprites, sky and textures can be placed as separate files, and the client downloads each one as needed.

### Website folder structure

``` text
site/
├── index.html
├── main.js и остальные .js
├── engine.css
├── engine.js
├── engine.wasm
├── engine.data          основной пакет
├── models/
│   ├── gign.mdl         модели игроков, шапки, v_ p_ w_ оружие
│   └── gignT.mdl        текстуры модели, если они отдельным файлом
├── sound/
│   ├── weapons/         .wav
│   ├── player/
│   └── mymod/
├── sprites/
│   ├── hud.txt
│   ├── weapon_ak47.txt
│   └── 640_pain.spr     и остальные .spr
├── sky/
│   └── space.jpg        для gv_skybox = pano:space
└── wads/
    ├── wads.txt         список WAD, по имени в строке
    └── cstrike.wad      текстуры карт
```

Example `wads/wads.txt`:

``` text
cstrike.wad
halflife.wad
```

### What the client fetches from where

| Files                   | From where                                                | When                       |
|-------------------------|-----------------------------------------------------------|----------------------------|
| Models, sounds, sprites | the models, sound, sprites folders                        | when first needed          |
| Sky                     | sky                                                       | when a panorama is enabled |
| Map textures            | wads                                                      | when a map loads           |
| Maps .bsp               | from the game server — no need to put them on the website | on join and map change     |

### Rules

- **Anything already inside `engine.data` is not downloaded from the website.** To make the first load smaller, those files should not be inside the package. If you replace a built-in file, give the new one a different name.
- `decals.wad` (bullet marks) must be inside `engine.data`: the client does not download it separately.
- Letter case in names must match. It's easiest to use lowercase everywhere (except `T` in texture files).
- For a missing file the website must return a 404 error, not the main page.
- Added a file: ask players to refresh the page.

### Where to host

Any web server will do: Caddy, nginx, or ordinary static hosting. The folders must sit next to `index.html`. A Caddy example with compression:

``` text
example.com {
    encode gzip zstd
    reverse_proxy /csws 127.0.0.1:27015
    root * /opt/anotherstrike/site
    file_server
}
```

If a file fails to load, open the browser console (F12) and look for `[assets]`, `[sound]` or `[map]` lines.

## For players

What's worth showing to your players.

### Keys

| Key       | Action               |
|-----------|----------------------|
| `W A S D` | movement             |
| `B`       | weapon menu          |
| `Tab`     | scoreboard           |
| `V`       | third-person view    |
| `M`       | server menu          |
| `~ / Ё`   | console              |
| `Y, U`    | chat and team chat   |
| `G`       | drop weapon          |
| `Q`       | previous weapon      |
| `H`       | hitboxes, if allowed |

### Chat and console commands

| Command         | What it does                          |
|-----------------|---------------------------------------|
| `/rank`, `/top` | your rank and top players (stats mod) |
| `rtv`           | vote to change the map (mapvote)      |
| `guns`          | weapon menu                           |
| `firelight`     | light a lamp (lamp)                   |

### URL parameters

Append them to the site address. The first goes after `?`, the rest after `&`.

| Parameter     | Values                                           | If omitted                                              | What it does                                                   |
|---------------|--------------------------------------------------|---------------------------------------------------------|----------------------------------------------------------------|
| `server`      | address like `wss://site/csws` or `ws://IP:port` | the same domain (/csws), and without https port 27015   | the server to connect to                                       |
| `name`        | any nickname up to 31 characters                 | the name from the menu or PlayerNNN                     | your nickname                                                  |
| `master`      | master server address                            | /master on the same domain, and without https port 8080 | where to get the server list                                   |
| `motd`        | 0                                                | enabled                                                 | 0 = don't show the welcome window                              |
| `hud`         | 0                                                | enabled                                                 | 0 = hide debug text                                            |
| `rec`         | just write `rec`                                 | off                                                     | record actions for debugging                                   |
| `trailpts`    | number of points, at most 65536                  | 4096, 8192 or 16384 depending on device quality         | grenade trail limit                                            |
| `traildetail` | a number greater than 0 and less than 20         | 1, 2 on phones                                          | higher number = sparser trail points                           |
| `lights`      | 0 and above                                      | 4, 8 or 16 depending on quality                         | how many light sources are visible; 0 = off                    |
| `lite`        | 0 or 1                                           | 1                                                       | 0 = disable lightweight graphics                               |
| `taps`        | 1, 2 or 4 (0 = auto)                             | 0                                                       | shadow antialiasing                                            |
| `direct`      | 0 or 1                                           | 1                                                       | 0 = a different antialiasing method if you have picture issues |
| `shcache`     | 0 or 1                                           | 1                                                       | 0 = don't cache map shadows (for comparison)                   |

``` text
https://example.com/?name=Вася
https://example.com/?server=wss://другой-сервер.com/csws&motd=0
https://example.com/?hud=0&lights=0
```

## server.ini

This is the main settings file. Open it in Notepad, change the number after `=`, save, and **restart the server**.

| Setting           | Default | What it does                                                              |
|-------------------|---------|---------------------------------------------------------------------------|
| `sv_decal_time`   | `60`    | server settings (applied after restart) seconds a mark lives, 0 = disable |
| `sv_decal_max`    | `300`   | maximum marks (no more than 1024)                                         |
| `gv_gravity`      | `800`   | gravity: lower number, higher jumps                                       |
| `gv_roundtime`    | `120`   | round length in seconds                                                   |
| `gv_gametime`     | `1800`  | how many seconds one map lasts                                            |
| `gv_friendlyfire` | `0`     | 1 = you can hurt teammates                                                |
| `gv_nofalldamage` | `0`     | 1 = falling doesn't hurt                                                  |
| `gv_spawnhealth`  | `100`   | health on spawn                                                           |
| `gv_spawnarmor`   | `0`     | armor on spawn                                                            |
| `gv_respawndelay` | `3`     | seconds after death until the player respawns (where respawn is enabled)  |
| `gv_hitboxes`     | `0`     | 1 = allow viewing hitboxes (H key)                                        |
| `gv_debughits`    | `0`     | 1 = log every shot, for debugging. Normally 0                             |
| `gv_mdlhits`      | `1`     | 1 = hitboxes come from the player model, 0 = simple cylinders             |

### Connections

| Setting       | Default | What it does                                                                                                            |
|---------------|---------|-------------------------------------------------------------------------------------------------------------------------|
| `sv_timeout`  | `15`    | seconds without a single packet (pong counts too) after which a dead connection is closed and the slot freed; 0 = never |
| `sv_afktime`  | `0`     | seconds without a usercmd from a live connection before AFK kick (background tab, minimized); 0 = disabled              |
| `sv_maxperip` | `6`     | connections from one IP (behind Caddy, X-Forwarded-For is used); 0 = no limit. loopback (127.0.0.1) is not limited      |

### Chat

| Setting            | Default | What it does                                                                       |
|--------------------|---------|------------------------------------------------------------------------------------|
| `sv_chat_lines`    | `8`     | how many recent chat messages are visible on screen                                |
| `sv_chat_maxlen`   | `100`   | maximum player message length in characters (never more than 200)                  |
| `gv_playercollide` | `0`     | collisions: 0 = none, 1 = only between enemies, 2 = everyone is solid              |
| `gv_knife_push`    | `250`   | knife push on any player, units/s: away from the attacker / up (0 and 0 = disable) |
| `gv_knife_push_up` | `120`   | how much a knife hit lifts the target up                                           |

### Dropped weapons (g - drop, q - previous weapon)

| Setting          | Default | What it does                                                                |
|------------------|---------|-----------------------------------------------------------------------------|
| `gv_pickup_mode` | `0`     | pickup: 0 = walk over the weapon, 1 = press E while aiming at it            |
| `gv_drop_time`   | `60`    | how many seconds a weapon lies on the floor, 0 = until the end of the round |

### Jumping and bunnyhop

| Setting       | Default | What it does                                                               |
|---------------|---------|----------------------------------------------------------------------------|
| `gv_autobhop` | `1`     | 1 = holding jump auto-repeats on landing, 0 = like CS: press each time     |
| `gv_bhopcap`  | `0`     | 1 = like CS 1.6: a jump above speed 300 cuts it to 240, 0 = no speed limit |
| `gv_stamina`  | `0`     | 1 = stamina like CS 1.6: frequent jumps lower, slowdown after landing      |

### Surf

| Setting            | Default | What it does                                                |
|--------------------|---------|-------------------------------------------------------------|
| `gv_airaccelerate` | `10`    | air acceleration (CS: 10, on surf servers 100-150), integer |
| `gv_maxvelocity`   | `2000`  | speed limit per axis, units/s (no more than 65535)          |

### Sky and lighting (applied after restart)

| Setting            | Default  | What it does                                                                                                               |
|--------------------|----------|----------------------------------------------------------------------------------------------------------------------------|
| `gv_skybox`        | `day`    | day, evening, night, cloudy, nightcloudy, color:203050 (custom color, no \#), pano:space (sky/space.jpg image on the site) |
| `gv_lightval`      | `1`      | lighting brightness: 1 = normal, 0.3 = dark, 2 = brighter                                                                  |
| `gv_fog`           | `0`      | fog: 0 = none, 0.3 = light, 1 = thick                                                                                      |
| `gv_shadows`       | `2`      | shadows: 0 = off, 1 = as before, 2 = shadows from both sides of walls                                                      |
| `gv_spread`        | `0`      | AK-47 and M4A1: 0 = bullets land on the crosshair (standing and walking), 1 = CS 1.6 spread                                |
| `gv_onegun`        | `0`      | 1 = at most one primary weapon and one pistol                                                                              |
| `gv_smoke`         | `0`      | smoke grenade: 0 = volumetric smoke (fast), 1 = sprite-based (old look), 2 = thick haze (figures sink into it)             |
| `gv_smoke_sprites` | `100`    | how many sprites in the cloud on PC (8..180), only for gv_smoke = 1. Fewer on phones                                       |
| `gv_smoke_color`   | `969696` | thick haze color (only for gv_smoke = 2), RRGGBB without \#: 969696 grey, 4a5a22 swamp                                     |
| `gv_secure`        | `1`      | encryption: 0 = off, 1 = optional, 2 = required                                                                            |

### Miscellaneous

| Setting               | Default | What it does                                                         |
|-----------------------|---------|----------------------------------------------------------------------|
| `gv_map_weapons`      | `1`     | 0 = no weapons lying on the map                                      |
| `gv_item_respawn`     | `30`    | seconds until a picked-up map weapon reappears, 0 = in the new round |
| `gv_break_respawn`    | `0`     | respawn time of broken map objects, in seconds; 0 = default          |
| `gv_nade_on_death`    | `0`     | 1 = a grenade in a dead player's hand explodes                       |
| `gv_nade_death_delay` | `0`     | how many seconds until it explodes                                   |

### Encryption and secrets

`gv_secure`: 0 disabled, 1 allows both plain and encrypted clients, 2 only encrypted. The `server.key` file is created on first launch, and its public part is written to `server_key.h`.

Never share or publish `server.key`, `server.db*`, `keys.txt`, `admins.txt` or the master server key.

### Launch parameters

| Parameter     | Value                                                | Default    |
|---------------|------------------------------------------------------|------------|
| `-port`       | port                                                 | 27015      |
| `-map`        | starting map (without .bsp)                          | —          |
| `-maxplayers` | max players, up to MAX_PLAYERS − 1                   | 200        |
| `-mapdir`     | maps folder                                          | maps       |
| `-modeldir`   | player models folder                                 | models     |
| `-tick`       | ticks per second, 10–128                             | 60         |
| `-snap`       | snapshots per second; tick must be divisible by snap | 20         |
| `-origin`     | site address, e.g. https://mysite.com                | —          |
| `-config`     | server settings file                                 | server.ini |
| `-mods`       | mods file                                            | mods.ini   |
| `-db`         | database file, overrides db_file from \[stats\]      | server.db  |
| `-set`        | variable for this run only: -set gv_gravity=600      | —          |
| `-mod`        | mod                                                  | —          |

## mods.ini

Click a mod name to see its settings. Save the file and the server picks it up on its own. The tables show what applies when a line is absent. `—` means empty.

#### admin — first in the list

| Setting            | Default | What it does                                       |
|--------------------|---------|----------------------------------------------------|
| `enabled`          | `0`     | 1 = mod enabled, 0 = disabled                      |
| `closed`           | `0`     | 1 = entry only with a key from keys.txt (or admin) |
| `vote_ban_minutes` | `30`    | how many minutes a vote ban lasts                  |

#### weather —

| Setting           | Default | What it does                          |
|-------------------|---------|---------------------------------------|
| `enabled`         | `0`     | 1 = mod enabled, 0 = disabled         |
| `day_seconds`     | `1200`  | in-game day length in seconds         |
| `weather_seconds` | `180`   | how often the weather is re-rolled    |
| `clear`           | `50`    | chances: clear                        |
| `cloudy`          | `30`    | cloudy                                |
| `overcast`        | `20`    | overcast                              |
| `fade`            | `20`    | smooth transition, seconds            |
| `start_hour`      | `12`    | which hour to start at                |
| `fog_chance`      | `15`    | chance of fog when weather changes, % |
| `fog_density`     | `0.5`   | density of that fog, 0..1             |

#### deathmatch —

| Setting             | Default | What it does                                                                         |
|---------------------|---------|--------------------------------------------------------------------------------------|
| `enabled`           | `0`     | 1 = mod enabled, 0 = disabled                                                        |
| `team_score`        | `1`     |                                                                                      |
| `respawn_delay`     | `3`     |                                                                                      |
| `ammo_reward`       | `1`     |                                                                                      |
| `reward_teamkill`   | `0`     |                                                                                      |
| `streak_kills`      | `3`     | 0 = disabled                                                                         |
| `streak_grenade`    | `he`    | he, flash или smoke                                                                  |
| `sounds`            | `1`     | 0 = turn off all mod sounds (sound/dm/\*.wav files)                                  |
| `sound_firstblood`  | `1`     | first kill of a streak                                                               |
| `sound_streak`      | `1`     | kill streaks (2, 3 and up to 255)                                                    |
| `sound_headshot`    | `1`     | headshot kill                                                                        |
| `sound_global`      | `0`     | 0 = world sound from the killer (quieter with distance), 1 = everyone hears the same |
| `hp_per_kill`       | `10`    | health per kill, 0 = disable                                                         |
| `hp_headshot`       | `15`    | for a headshot kill (instead of hp_per_kill)                                         |
| `hp_knife`          | `20`    | for a knife kill (instead of hp_per_kill)                                            |
| `hp_max`            | `100`   | kills don't raise health above this                                                  |
| `hud_top`           | `1`     | leader caption: name, kills / deaths                                                 |
| `hud_place`         | `1`     | «You are \#N» caption                                                                |
| `hud_top_channel`   | `12`    | HUD channels 0..15 (15 is taken by scorehud, 14 by gunmenu)                          |
| `hud_place_channel` | `13`    |                                                                                      |
| `hud_top_x`         | `0.01`  | from the left edge, 0..1 (-1 = centered)                                             |
| `hud_top_y`         | `0.03`  | from the top, 0..1                                                                   |
| `hud_place_x`       | `0.01`  |                                                                                      |
| `hud_place_y`       | `0.07`  |                                                                                      |
| `hud_labels`        | `ru`    | ru или en                                                                            |

#### gunxp — instead of gunmenu, B = menu and shop

| Setting         | Default         | What it does                                                        |
|-----------------|-----------------|---------------------------------------------------------------------|
| `enabled`       | `0`             | 1 = mod enabled, 0 = disabled                                       |
| `save_by`       | `key`           | key = by browser key, name = by nickname                            |
| `keep_items`    | `1`             | 1 = purchases forever, 0 = until you leave the server               |
| `xp_kill`       | `10`            |                                                                     |
| `triple_kills`  | `3`             |                                                                     |
| `triple_xp`     | `3`             |                                                                     |
| `ultra_kills`   | `6`             |                                                                     |
| `ultra_xp`      | `5`             |                                                                     |
| `levels_1`      | `—`             |                                                                     |
| `levels_2`      | `—`             |                                                                     |
| `level_style`   | `0`             | 0 = weapons from the menu, 1 = weapons granted by level             |
| `show_on_spawn` | `1`             |                                                                     |
| `multi_pick`    | `0`             | 1 = you can change weapons as often as you like, 0 = once per round |
| `menu_seconds`  | `15`            | seconds until the menu closes itself, 0 = never                     |
| `grenades`      | `1`             |                                                                     |
| `he_level`      | `3`             |                                                                     |
| `flash_level`   | `6`             |                                                                     |
| `smoke_level`   | `9`             |                                                                     |
| `hud`           | `1`             |                                                                     |
| `hud_channel`   | `11`            |                                                                     |
| `hud_x`         | `0.01`          |                                                                     |
| `hud_y`         | `0.11`          |                                                                     |
| `levelup_sound` | `gunxp/levelup` | file sound/gunxp/levelup.wav                                        |
| `item_hp`       | `150`           |                                                                     |
| `hp_value`      | `50`            |                                                                     |
| `item_armor`    | `100`           |                                                                     |
| `armor_value`   | `100`           |                                                                     |
| `item_nades`    | `200`           |                                                                     |
| `item_vampire`  | `400`           |                                                                     |
| `vampire_value` | `15`            |                                                                     |
| `item_regen`    | `500`           |                                                                     |
| `regen_value`   | `2`             |                                                                     |
| `item_damage`   | `800`           |                                                                     |
| `damage_value`  | `15`            |                                                                     |
| `item_protect`  | `700`           |                                                                     |
| `protect_value` | `15`            |                                                                     |
| `item_noflash`  | `250`           |                                                                     |
| `item_xp`       | `600`           |                                                                     |
| `xp_value`      | `5`             |                                                                     |

#### gunmenu —

| Setting        | Default | What it does                                                        |
|----------------|---------|---------------------------------------------------------------------|
| `enabled`      | `0`     | 1 = mod enabled, 0 = disabled                                       |
| `multi_pick`   | `0`     | 1 = you can change weapons as often as you like, 0 = once per round |
| `menu_seconds` | `15`    | seconds until the menu closes itself, 0 = never                     |
| `give_he`      | `0`     | 1 = give a HE grenade                                               |
| `give_flash`   | `0`     | 1 = give a flashbang                                                |
| `give_smoke`   | `0`     | 1 = give a smoke grenade                                            |

#### trails —

| Setting   | Default | What it does                  |
|-----------|---------|-------------------------------|
| `enabled` | `0`     | 1 = mod enabled, 0 = disabled |
| `life`    | `2.5`   |                               |
| `step`    | `0.15`  |                               |

#### mapvote —

| Setting        | Default        | What it does                                                                                                        |
|----------------|----------------|---------------------------------------------------------------------------------------------------------------------|
| `enabled`      | `0`            | 1 = mod enabled, 0 = disabled                                                                                       |
| `maplist`      | `mapcycle.txt` | THE ONLY map list: a server file, one map per line (no .bsp), \# = comment. No file = all .bsp from the maps folder |
| `vote_before`  | `60`           | how many seconds before the map time ends to start voting (0 = disable)                                             |
| `vote_seconds` | `20`           | voting duration                                                                                                     |
| `choices`      | `5`            | maps in the menu (1..8), current map not offered                                                                    |
| `allow_stay`   | `1`            | 1 = the menu includes "stay on this map"                                                                            |
| `rtv`          | `1`            | 0 = disable the rtv command                                                                                         |
| `rtv_percent`  | `60`           | percentage of players that must type rtv                                                                            |

#### winwar —

| Setting                | Default             | What it does                                                                        |
|------------------------|---------------------|-------------------------------------------------------------------------------------|
| `enabled`              | `0`                 | 1 = mod enabled, 0 = disabled                                                       |
| `winwar_visual_preset` | `1`                 | 1 = in winter (by the dates below) hats and snowballs, without rule changes         |
| `winwar_active`        | `0`                 | 1 = winwar mode at any time of year (disable gunmenu, gunxp, zombiemod, deathmatch) |
| `winwar_rounds`        | `1`                 | 1 = rounds, 0 = deathmatch                                                          |
| `winwar_he_explode`    | `1`                 | 1 = the snowball also explodes, 0 = direct hit only                                 |
| `winwar_respawn_delay` | `3`                 | seconds, deathmatch only                                                            |
| `winwar_startmonth`    | `12`                | season start: month and day                                                         |
| `winwar_startday`      | `1`                 |                                                                                     |
| `winwar_endmonth`      | `2`                 | season end (inclusive); end before start = wraps over New Year                      |
| `winwar_endday`        | `28`                |                                                                                     |
| `force`                | `0`                 | 1 = force winter for visual_preset regardless of date (for testing)                 |
| `hat`                  | `winwar/santa_cap`  | models/\<hat\>t.mdl (T) and \<hat\>ct.mdl (CT) on the site                          |
| `he_model`             | `winwar/w_snowball` | flying HE model (empty = regular)                                                   |
| `he_touch`             | `0`                 | visual_preset only: 1 = HE explodes on touching a player                            |
| `hat_fix1`             | `—`                 |                                                                                     |

#### scorehud —

| Setting      | Default | What it does                                 |
|--------------|---------|----------------------------------------------|
| `enabled`    | `0`     | 1 = mod enabled, 0 = disabled                |
| `x`          | `-1`    | screen position 0..1, -1 = centered          |
| `y`          | `0.90`  |                                              |
| `size`       | `0.85`  |                                              |
| `channel`    | `15`    | HUD message channel (0..15)                  |
| `labels`     | `ru`    | ru = "фраги / смерти", en = "frags / deaths" |
| `colors`     | `1`     | 1 = team scores in team colors               |
| `spectators` | `1`     | 1 = spectators also see team scores          |

#### zombiemod — after gunmenu; don't enable together with deathmatch

| Setting                          | Default                                        | What it does                                                    |
|----------------------------------|------------------------------------------------|-----------------------------------------------------------------|
| `enabled`                        | `0`                                            | 1 = mod enabled, 0 = disabled                                   |
| `zmod_time_to_infect`            | `10`                                           |                                                                 |
| `zmod_health_zombie`             | `4200`                                         |                                                                 |
| `zmod_respawn_zm_after_death`    | `0`                                            |                                                                 |
| `zmod_frags_f_human`             | `1`                                            |                                                                 |
| `zmod_frags_f_zombie`            | `1`                                            |                                                                 |
| `zmod_frags_f_zombie_knife`      | `5`                                            |                                                                 |
| `zmod_ammo`                      | `2`                                            |                                                                 |
| `zmod_knockback`                 | `1`                                            |                                                                 |
| `zmod_knockback_power`           | `1`                                            | global knockback multiplier: 2 = twice as strong                |
| `zmod_knockback_max`             | `600`                                          | speed limit from bullets                                        |
| `zmod_kb_usp`                    | `3.0`                                          |                                                                 |
| `zmod_kb_deagle`                 | `3.8`                                          |                                                                 |
| `zmod_kb_ak47`                   | `4.0`                                          |                                                                 |
| `zmod_kb_m4a1`                   | `4.5`                                          |                                                                 |
| `zmod_kb_awp`                    | `12.0`                                         |                                                                 |
| `zmod_kb_glock18`                | `3.0`                                          |                                                                 |
| `zmod_kb_p228`                   | `3.0`                                          |                                                                 |
| `zmod_kb_fiveseven`              | `3.5`                                          |                                                                 |
| `zmod_kb_elite`                  | `3.0`                                          |                                                                 |
| `zmod_kb_m3`                     | `9.5`                                          |                                                                 |
| `zmod_kb_xm1014`                 | `9.5`                                          |                                                                 |
| `zmod_kb_mac10`                  | `3.0`                                          |                                                                 |
| `zmod_kb_tmp`                    | `3.0`                                          |                                                                 |
| `zmod_kb_mp5`                    | `3.0`                                          |                                                                 |
| `zmod_kb_ump45`                  | `3.0`                                          |                                                                 |
| `zmod_kb_p90`                    | `3.5`                                          |                                                                 |
| `zmod_kb_galil`                  | `4.5`                                          |                                                                 |
| `zmod_kb_famas`                  | `4.5`                                          |                                                                 |
| `zmod_kb_aug`                    | `4.5`                                          |                                                                 |
| `zmod_kb_sg552`                  | `4.5`                                          |                                                                 |
| `zmod_kb_scout`                  | `4.0`                                          |                                                                 |
| `zmod_kb_sg550`                  | `4.5`                                          |                                                                 |
| `zmod_kb_g3sg1`                  | `4.0`                                          |                                                                 |
| `zmod_kb_m249`                   | `4.0`                                          |                                                                 |
| `zmod_pick_hud_seconds`          | `10`                                           | ZOMBIE / HUMAN this many seconds before infection               |
| `zmod_pick_hud_y`                | `0.82`                                         | caption height (round clock at the bottom of the screen)        |
| `zmod_knockback_duck`            | `1`                                            |                                                                 |
| `zmod_knockback_dist`            | `280`                                          |                                                                 |
| `zmod_first_zombie_no_knockback` | `1`                                            |                                                                 |
| `zmod_model`                     | `zombie2`                                      | models/zombie2.mdl (client and server)                          |
| `zmod_knife`                     | `v_knife_zombie`                               | models/v_knife_zombie.mdl (client)                              |
| `zmod_voice`                     | `zombie`                                       | sound/zombie/death1..3.wav (client)                             |
| `zmod_sound_scream`              | `zombie/scream1,zombie/scream2,zombie/scream3` |                                                                 |
| `zmod_huddamage`                 | `0`                                            |                                                                 |
| `zmod_stack`                     | `0`                                            |                                                                 |
| `zmod_stack_power`               | `150`                                          |                                                                 |
| `zmod_stack_up`                  | `100`                                          |                                                                 |
| `zmod_stack_max`                 | `1200`                                         |                                                                 |
| `zmod_knife_bonus`               | `50`                                           | +knife damage vs zombies if it's less than zmod_knife_crit_from |
| `zmod_knife_crit_from`           | `190`                                          |                                                                 |
| `zmod_knife_crit`                | `720`                                          | damage instead of this from zmod_knife_crit_from and above      |
| `zmod_health_infect`             | `500`                                          | +HP per infection                                               |
| `zmod_kill_he`                   | `1`                                            | \+ grenades per zombie kill                                     |
| `zmod_kill_flash`                | `0`                                            |                                                                 |
| `zmod_kill_smoke`                | `0`                                            |                                                                 |
| `zmod_he_damage_ct`              | `1`                                            |                                                                 |

#### masterserver —

| Setting    | Default         | What it does                  |
|------------|-----------------|-------------------------------|
| `enabled`  | `0`             | 1 = mod enabled, 0 = disabled |
| `master`   | `—`             |                               |
| `url`      | `—`             |                               |
| `hostname` | `AnotherStrike` |                               |
| `mode`     | `auto`          |                               |
| `key`      | `—`             |                               |
| `interval` | `30`            |                               |

#### stats —

| Setting   | Default | What it does                  |
|-----------|---------|-------------------------------|
| `enabled` | `0`     | 1 = mod enabled, 0 = disabled |

#### lamp — light: lamp grenade and the firelight command

| Setting        | Default | What it does                                    |
|----------------|---------|-------------------------------------------------|
| `enabled`      | `0`     | 1 = mod enabled, 0 = disabled                   |
| `kind`         | `2`     | which grenade lights up: 1 HE, 2 flash, 3 smoke |
| `seconds`      | `30`    | how long it burns                               |
| `radius`       | `8`     | meters                                          |
| `intensity`    | `2`     | 0..8                                            |
| `r`            | `255`   |                                                 |
| `g`            | `220`   |                                                 |
| `b`            | `160`   |                                                 |
| `fire_command` | `1`     | the firelight console command                   |

## Admin

Keeping order on the server: who may join, who to kick, and how to manage it remotely.

Keep `[admin]` as the first section in `mods.ini` so that chat commands from a muted player stop there.

- **Closed server:** `closed = 1`. Entry key hashes live in `keys.txt`, one per line with a comment. The game console shows a hash: `hash key`.
- **First admin:** a line «password-or-hash name» in `admins.txt`. When the mod loads, it is moved into `server.db` and erased from the file.
- **Permissions:** `k` kick, `b` ban, `m` mute, `t` teleport, `s` server settings, `a` admins, `u` users, `*` all.

| Command                                                  | What it does                           |
|----------------------------------------------------------|----------------------------------------|
| `who`                                                    | list of players with numbers           |
| `kick <игрок>`                                           | kick                                   |
| `ban <игрок> [число]`                                    | ban; the number sets the duration      |
| `unban <ник>`                                            | unban by the nickname used at ban time |
| `mute / unmute <игрок>`                                  | block or restore chat                  |
| `tp, goto`                                               | teleportation                          |
| `closed`                                                 | close or open the server until restart |
| `hitboxes 0|1`                                           | who may view hitboxes (H)              |
| `admin_add <имя> <пароль|хеш> <права>`                   | add an admin                           |
| `admin_flags <имя> <права>, admin_del <имя>, admin_list` | manage admins                          |
| `user_add | user_pass <имя> <пароль|хеш>`                | add a player or change a password      |
| `user_del | user_block | user_unblock <имя>, user_list`  | manage players                         |

### RCON

Enabled in `[admin]`: `rcon_port` (0 = disabled, the client expects 27020 by default), `rcon_password`, `rcon_bind` (default 127.0.0.1 — keep it and connect over SSH).

``` text
RCON_PASSWORD=пароль python3 rcon.py --port 27020 who
```

## Functions

A reference for mod authors. Browse by group.

`slot`, `victim`, `killer` are player numbers. `pos` is a point on the map.

### Players

| Function       | What it does                                                      | Example                                                   |
|----------------|-------------------------------------------------------------------|-----------------------------------------------------------|
| `game_respawn` | respawn a player (must be on team T or CT)                        | `game_respawn(slot);`                                     |
| `game_damage`  | deal damage; -1 = world damage                                    | `game_damage(slot, -1, 20);`                              |
| `game_kill`    | kill instantly                                                    | `game_kill(slot, -1);`                                    |
| `eng_pinfo`    | announce a new name, team or alive/dead state if you changed them | `eng_pinfo(slot);`                                        |
| `eng_kick`     | kick from the server                                              | `eng_kick(slot, "не шуми");`                              |
| `eng_model`    | change model, knife and voice ("" = defaults)                     | `eng_model(slot, "zombie2", "v_knife_zombie", "zombie");` |
| `eng_hat`      | put on a hat ("" = remove)                                        | `eng_hat(slot, "winwar/santa_cap");`                      |
| `eng_hat_fix`  | adjust hat position on the model                                  | `eng_hat_fix("default 0 0 0 1.0");`                       |
| `eng_spawned`  | turn the player's view after spawn                                | `eng_spawned(slot, 1.57f);`                               |
| `eng_camera`   | show the player a camera view for a while                         | `eng_camera(slot, pos, 0, -0.5f, 3);`                     |
| `eng_flash`    | flash the player for that many milliseconds                       | `eng_flash(slot, 2000);`                                  |

### Weapons

| Function             | What it does                                              | Example                                                    |
|----------------------|-----------------------------------------------------------|------------------------------------------------------------|
| `game_loadout_set`   | allow only this weapon (knife is always allowed)          | `game_loadout_set(slot, 1u << WPN_AK47);`                  |
| `game_has_weapon`    | whether the player may use this weapon (1 = yes)          | `if (game_has_weapon(slot, WPN_AWP)) eng_log("есть AWP");` |
| `game_give_weapon`   | give a weapon with ammo; the last 1 = draw it immediately | `game_give_weapon(slot, WPN_AK47, 1);`                     |
| `game_take_weapon`   | take away a weapon                                        | `game_take_weapon(slot, WPN_AWP);`                         |
| `game_select_weapon` | switch to a weapon                                        | `game_select_weapon(slot, WPN_KNIFE);`                     |
| `game_set_no_pickup` | forbid picking up weapons until the next spawn            | `game_set_no_pickup(slot, 1);`                             |
| `eng_weapon`         | refresh the player's ammo after changing clip or reserve  | `eng_weapon(slot);`                                        |

### Round, map, settings

| Function             | What it does                                          | Example                                             |
|----------------------|-------------------------------------------------------|-----------------------------------------------------|
| `game_round_start`   | start a new round                                     | `game_round_start();`                               |
| `game_round_end`     | end the round; 0 = draw                               | `game_round_end(TEAM_CT);`                          |
| `game_timer_set`     | show the round clock for that many seconds (0 = hide) | `game_timer_set(90);`                               |
| `game_time_left`     | how many seconds remain in the round                  | `int s = game_time_left();`                         |
| `game_map_time_left` | how many seconds remain on the map (-1 = no limit)    | `int s = game_map_time_left();`                     |
| `game_map_exists`    | whether such a map exists (1 = yes)                   | `if (game_map_exists("de_dust2")) eng_log("есть");` |
| `game_change_map`    | change the map                                        | `game_change_map("de_dust2");`                      |
| `game_map_data`      | contents of the current map file and its size         | `long n; const uint8_t *d = game_map_data(&n);`     |
| `game_set_var`       | change a server setting                               | `game_set_var("gv_gravity=600");`                   |
| `game_set_mod`       | select a compiled-in mod (0 = no such mod)            | `game_set_mod("classic");`                          |
| `eng_time`           | server time in seconds, for timers                    | `double t = eng_time() + 5;`                        |
| `eng_log`            | write to the server window                            | `eng_log("игроков: %d", n);`                        |

### Messages and menus

| Function            | What it does                                                              | Example                                                     |
|---------------------|---------------------------------------------------------------------------|-------------------------------------------------------------|
| `eng_chat`          | chat message; first -1 = everyone, second -1 = from the server            | `eng_chat(-1, -1, "Привет");`                               |
| `eng_chat_team`     | message to one team                                                       | `eng_chat_team(TEAM_T, "Атакуем");`                         |
| `eng_chat_team_say` | message to a team on behalf of a player                                   | `eng_chat_team_say(TEAM_T, slot, "за мной");`               |
| `eng_console`       | a line to the player's console (~)                                        | `eng_console(slot, "готово");`                              |
| `hud_params`        | get default caption settings                                              | `HudParams p = hud_params();`                               |
| `eng_hudtext`       | on-screen caption (-1 = everyone)                                         | `eng_hudtext(-1, HUD_MSG, &p, "Старт!");`                   |
| `eng_hudtext_team`  | on-screen caption for one team                                            | `eng_hudtext_team(TEAM_CT, HUD_DHUD, &p, "Защищайтесь");`   |
| `eng_hud_clear`     | clear captions (-1 = all channels)                                        | `eng_hud_clear(-1, HUD_MSG, -1);`                           |
| `eng_menu`          | menu; second number = which keys work (3 = keys 1 and 2), third = seconds | `eng_menu(slot, 3, 10, "1. Да\n2. Нет");`                   |
| `eng_menu_team`     | menu for the whole team                                                   | `eng_menu_team(TEAM_T, 3, 10, "1. Да\n2. Нет");`            |
| `eng_menu_close`    | close the menu                                                            | `eng_menu_close(slot);`                                     |
| `game_menu_open`    | whether the player has a menu open (1 = yes)                              | `if (!game_menu_open(slot)) eng_menu(slot, 1, 5, "1. Ок");` |
| `eng_killfeed`      | «who killed whom» line at the top right                                   | `eng_killfeed(killer, victim, "d_ak47", 1);`                |
| `game_team_color`   | team color as an RRGGBB string                                            | `const char *c = game_team_color(TEAM_T);`                  |

### Sound, visuals, effects

| Function                  | What it does                                               | Example                                                                                                  |
|---------------------------|------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| `eng_sound`               | play sound/….wav (-1 = everyone)                           | `eng_sound(-1, "mymod/boom");`                                                                           |
| `eng_knife`               | knife sound for everyone: 0 miss, 1 hit player, 2 hit wall | `eng_knife(slot, 1, 1);`                                                                                 |
| `eng_reload`              | show reloading to others                                   | `eng_reload(slot);`                                                                                      |
| `eng_attack`              | show a swing to others: 1 LMB, 2 RMB                       | `eng_attack(slot, 1);`                                                                                   |
| `eng_viewanim`            | play a weapon animation in the player's hands              | `eng_viewanim(slot, "draw");`                                                                            |
| `eng_sky`                 | change sky and light                                       | `eng_sky("night light=0.50");`                                                                           |
| `eng_decal`               | a mark on the wall                                         | `eng_decal(pos, normal);`                                                                                |
| `eng_impact`              | bullet sparks                                              | `eng_impact(pos, normal);`                                                                               |
| `eng_decals_clear`        | remove all marks                                           | `eng_decals_clear();`                                                                                    |
| `eng_model_replace`       | show one model instead of another                          | `eng_model_replace(-1, "v_knife", "xmas/v_candy");`                                                      |
| `eng_model_replace_clear` | cancel all replacements of this mod                        | `eng_model_replace_clear();`                                                                             |
| `eng_trail_style`         | set the grenade trail look (number 1..15)                  | `TrailStyle s = {.life=1, .width_head=0.05f, .head={255,0,0,255}, .step=0.15f}; eng_trail_style(1, &s);` |
| `eng_trail_grenade`       | assign a trail style to a grenade: 1 HE, 2 flash, 3 smoke  | `eng_trail_grenade(1, 1);`                                                                               |
| `eng_trail_reset`         | remove all grenade trails                                  | `eng_trail_reset();`                                                                                     |
| `light_params`            | get default lamp settings                                  | `LightParams l = light_params();`                                                                        |
| `eng_light`               | light a light, returns its number (0 = no slots left)      | `int id = eng_light(pos, &l);`                                                                           |
| `eng_light_set`           | move or change a light                                     | `eng_light_set(id, pos, &l);`                                                                            |
| `eng_light_remove`        | remove a light                                             | `eng_light_remove(id);`                                                                                  |
| `eng_light_clear`         | remove all lights of this mod                              | `eng_light_clear();`                                                                                     |

### Mod settings and database

| Function        | What it does                                                      | Example                                                                               |
|-----------------|-------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| `mod_cfg`       | read a string from mods.ini                                       | `const char *t = mod_cfg(&mymod, "title", "Привет");`                                 |
| `mod_cfg_int`   | read an integer                                                   | `int hp = mod_cfg_int(&mymod, "spawn_hp", 50);`                                       |
| `mod_cfg_float` | read a float                                                      | `float k = mod_cfg_float(&mymod, "damage_mul", 2);`                                   |
| `db_exec`       | run SQL immediately; only for creating tables on load             | `db_exec("CREATE TABLE IF NOT EXISTS pts(name TEXT, n INT)");`                        |
| `db_write`      | write to the database without stalling the game; text only via %Q | `db_write("INSERT INTO pts VALUES(%Q, %d)", players[slot].name, 1);`                  |
| `db_query`      | read from the database; row is your function that receives rows   | `db_query(row, NULL, "SELECT n FROM pts WHERE name=%Q LIMIT 1", players[slot].name);` |

### Internal

These are called by the server itself and aren't needed in mods: `eng_break`, `eng_nade`, `eng_drop`, `game_drop_info`, `eng_hurt`, `eng_killed`, `eng_map_changed`, `eng_dbg_shot`, `eng_trail_for`, `eng_trail_nade`, `eng_model_replace_remove_owner`, `eng_light_remove_owner`, `eng_light_reset`, `mods_cur_id`, `db_open`, `db_close`.

## Maps, bots, help

### Maps

Place `name.bsp` in the `maps` folder next to the server and add the name to `mapcycle.txt`, one map per line. Players download the map themselves.

### Models and sounds

Where to put them is described in the [Site files](#hosting) section. The player model is also needed by the server (the `models` folder): hit detection is based on it.

### Bots

Empty server? Start bots:

``` text
cbots.exe 8 --maps maps
```

All parameters are described in the [bots guide](cbots_docs.html).

### If something doesn't work

#### The game doesn't connect to the server

Check that the server is running, the port is open, and that `/csws` is configured for an https site.

#### It says «an encrypted client is required»

Refresh the page.

#### The mod won't enable

Check `enabled = 1`, that the mod is built (`make mods`), and read the server log.

#### A model or sound is missing

Open the browser console (F12) and look for `[assets]` or `[sound]` lines.

#### A setting didn't apply

`server.ini` is read only at launch. Restart the server.

## Mods

### What is a mod

A mod is an add-on program for the server. It changes the rules without you touching the server itself. Each mod has its own folder: `mods/name/`. Settings for all mods live in one file, `mods.ini`.

### How to enable or disable a mod

1.  Open `mods.ini` in a plain text editor.
2.  Find the mod name in square brackets, e.g. `[deathmatch]`.
3.  Under it write `enabled = 1` (enable) or `enabled = 0` (disable).
4.  Save the file. Done. The server notices the change by itself — no restart needed.

### Extras

These commands are typed in a terminal. If you don't need them, skip this part.

**Force the server to reload all mods** (Linux only). Replace `12345` with the server process number, shown by `pidof anotherstrike`:

``` text
kill -USR1 12345
```

On Windows, press Ctrl+Break in the server window instead.

**Start the server with a different mods settings file:**

``` text
./anotherstrike -mods другой.ini
```

**If a mod file isn't in its own folder**, add a line with the path to it under the mod name in `mods.ini`:

``` text
file = путь/к/мод.so
```

### How to write your own mod

A mod is written in C. You need to do two things:

1.  Write functions: what to do when something happens.
2.  List them at the end of the file so the server knows about them.

Such a function is called a hook. For example, the server calls `PlayerKilled` when someone is killed.

### How to build a mod

You need a compiler. Ubuntu and Debian: `sudo apt install build-essential`. Windows: 64-bit MinGW-w64, its `bin` folder must be in PATH (and `libanotherstrike.a` must sit next to the server). Create a `mods/mymod/` folder, put `mymod.c` in it, add a `[mymod]` section with `enabled = 1` to `mods.ini`. Then:

``` text
make mods                    # Linux
1build_server.bat mods       # Windows
```

You don't have to stop the server — it picks up the new mod by itself.

### The simplest mod

It writes the name of the dead player to the server window:

``` c
#include "mod.h"

static void my_killed(int victim, int killer) {      // кого убили, кто убил
    eng_log("%s died", players[victim].name);
}

static GameMod mymod = { .name = "mymod", .PlayerKilled = my_killed };
MOD_REGISTER(mymod)      // без этой строки мод не заработает
```

### Available events (hooks)

| When it happens                                       | Hook                                       |
|-------------------------------------------------------|--------------------------------------------|
| Mod loaded / unloaded                                 | `Load` / `Unload`                          |
| Map loaded / its time ran out                         | `MapStart` / `MapEnd`                      |
| Round started / ended                                 | `RoundStart` / `RoundEnd`                  |
| Player joined / left                                  | `PlayerJoin` / `PlayerLeave`               |
| Player spawned / died                                 | `PlayerSpawn` / `PlayerKilled`             |
| Player changes team (can be denied)                   | `TeamChange`                               |
| Player is being damaged (can be changed or cancelled) | `TakeDamage`                               |
| Player pressed a number in a menu                     | `MenuSelect`                               |
| Player typed a command or chatted                     | `ClientCommand`                            |
| Player is just being let onto the server              | `Connect`                                  |
| Knife hit                                             | `KnifeAttack`, `TeamKnife`, `TeamKnifeHit` |
| Grenade thrown / exploded / flashing                  | `NadeThrown` / `NadeExploded` / `Flash`    |
| Constantly, many times per second                     | `Tick`                                     |
| Same, but the mod defines round rules                 | `RoundThink`                               |

### What a mod can do

| What you need                       | Command                                                         |
|-------------------------------------|-----------------------------------------------------------------|
| Respawn a player                    | `game_respawn(slot);`                                           |
| Deal damage / kill                  | `game_damage(victim, attacker, 20);` / `game_kill(victim, -1);` |
| Message everyone in chat            | `eng_chat(-1, -1, "Привет");`                                   |
| Show a two-item menu for 10 seconds | `eng_menu(slot, 3, 10, "1. Да\n2. Нет");`                       |
| Kick a player                       | `eng_kick(slot, "причина");`                                    |
| Change the map                      | `game_change_map("de_dust2");`                                  |
| Play a sound to everyone            | `eng_sound(-1, "mymod/boom");`                                  |

`slot` is a player number. `-1` means «everyone» or «server».

### Settings for your mod

In `mods.ini` you write:

``` text
[mymod]
enabled = 1
spawn_hp = 50
```

In code you read that number like this (50 is used if the line is absent):

``` text
int hp = mod_cfg_int(&mymod, "spawn_hp", 50);
```

### Common mistakes

- Before working with a player, check they're on the server: `players[slot].in_game`.
- A bug in a mod crashes the whole server.
- If two mods both control rounds, enable only one of them.
- When a mod reloads, everything it remembered in its variables is lost.
- Weapons given in `PlayerSpawn` are immediately overwritten by the game. Health and armor can be changed there.
