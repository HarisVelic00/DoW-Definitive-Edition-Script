<div align="center">

# Dawn of War – Gameplay Utility Script

**One-key gameplay tools and quality-of-life utilities for *Warhammer 40,000: Dawn of War – Definitive Edition***

![Game](https://img.shields.io/badge/Game-Dawn_of_War_Definitive_Edition-8B0000)
![Language](https://img.shields.io/badge/Language-Lua-2C2D72?logo=lua&logoColor=white)
![Size](https://img.shields.io/badge/Script-single_file-4c9a2a)

</div>

A lightweight, single-file Lua script that binds useful gameplay utilities to the function keys. Refill resources, reveal the map, change the simulation speed, hand your army to the AI, or hide the interface for screenshots, all without opening the console.

---

## Table of Contents

- [Features](#features)
- [Hotkeys](#hotkeys)
- [Installation](#installation)
- [Enable developer mode](#enable-developer-mode)
- [Resource System](#resource-system)
- [Configuration](#configuration)
- [Behavior Notes](#behavior-notes)
- [Compatibility](#compatibility)

---

## Features

- **Resource generator**: fills your resources based on your race.
- **Player control switch**: hand your army to the AI, or take it back.
- **Simulation speed presets**: jump to a faster simulation rate with one key.
- **Fog of war toggle**: reveal the whole map or restore normal vision.
- **Fog effect toggle**: turn the visual fog effect on or off.
- **Clean UI mode**: hide the taskbar, cursor and selection indicators.
- **Instant build**: toggle instant construction.

## Hotkeys

| Key  | Action                | Description                                         |
| :--: | --------------------- | --------------------------------------------------- |
| `F1` | Toggle fog            | Turns the game's fog effect on or off               |
| `F2` | Give resources        | Sets your resources to the configured amounts       |
| `F3` | Switch player control | Switches between AI control and manual control      |
| `F4` | Simulation speed 5    | Sets the simulation rate to 5                       |
| `F5` | Simulation speed 8    | Sets the simulation rate to 8                       |
| `F6` | Simulation speed 40   | Sets the simulation rate to 40                      |
| `F7` | Toggle fog of war     | Reveals the whole map, or restores the fog of war   |
| `F8` | Toggle UI visibility  | Shows or hides the taskbar, cursor and selection UI |
| `F9` | Toggle instant build  | Turns instant construction on or off                |

## Installation

1. Clone or download this repository.
2. Copy `autoexec.lua` into the game's installation folder, usually:

   ```text
   Steam\steamapps\common\Dawn of War - Definitive Edition
   ```

   If you already have an `autoexec.lua` there, back it up or merge the two files first, because copying will replace it.

3. Launch the game. The script loads automatically.
4. Use the hotkeys above in-game.

## Enable developer mode

The script only works with the game's developer mode on:

1. Add the `-dev` launch option. In Steam, right-click the game, then go to **Properties > General > Launch Options** and enter `-dev`. Alternatively, enable `-dev` in Mod Manager.
2. Launch the game.
3. In a skirmish, tick **Enable Cheats** in the game options before you start the match.

Without developer mode and cheats enabled, the game ignores the commands and the hotkeys do nothing.

## Resource System

Pressing `F2` detects your race and sets each of its resources to the amount below.

| Race              | Resources                 | Amount per resource        |
| ----------------- | ------------------------- | -------------------------- |
| Necrons           | Power                     | 100,000                    |
| Dark Eldar        | Requisition, Power, Souls | 100,000 / 100,000 / 10,000 |
| Sisters of Battle | Requisition, Power, Faith | 100,000 / 100,000 / 10,000 |
| All other races   | Requisition, Power        | 100,000 each               |

> [!NOTE]
> `F2` **sets** each resource to the configured value, it does not add to what you already have. Pressing it repeatedly simply refills you to the same amount.

## Configuration

Resource behavior is controlled by two tables at the top of the script.

| Table             | Purpose                                                               |
| ----------------- | --------------------------------------------------------------------- |
| `RESOURCES`       | Which resources each race receives, keyed by the race's internal name |
| `RESOURCE_AMOUNT` | How much of each resource is granted                                  |

```lua
local RESOURCES = {
    default         = { RT_Requisition, RT_Power },
    necron_race     = { RT_Power },
    dark_eldar_race = { RT_Requisition, RT_Power, RT_Souls },
    sisters_race    = { RT_Requisition, RT_Power, RT_Faith },
}

local RESOURCE_AMOUNT = {
    [RT_Requisition] = 100000,
    [RT_Power]       = 100000,
    [RT_Souls]       = 10000,
    [RT_Faith]       = 10000,
}
```

**Change an amount:** edit the number in `RESOURCE_AMOUNT`.

**Customize a race:** add or edit an entry in `RESOURCES`. The key must match the race's internal name (for example `necron_race`). Any race without its own entry uses `default`.

**Change a hotkey or simulation speed:** edit the `bind(...)` lines at the top of the script, for example `bind("F4", "setsimrate(3)")`.

## Behavior Notes

- **Toggle state is tracked by the script.** The toggles for fog of war, UI visibility and instant build assume they start in the game's normal state (map hidden, UI visible, instant build off). If you change those settings through the console, the next keypress may appear to do nothing, press it again to resynchronize.
- **UI mode hides the cursor.** `F8` hides the taskbar, mouse cursor, selection indicators and on-screen messages. Press `F8` again to restore everything.
- **Simulation speed keys are presets.** They set a fixed rate and do not cycle.

## Compatibility

- **Game:** Warhammer 40,000: Dawn of War – Definitive Edition
- **Intended use:** single-player and skirmish against AI. Changing resources, speed or build rules locally is likely to cause desyncs or other issues in multiplayer, so don't use it in online matches.
