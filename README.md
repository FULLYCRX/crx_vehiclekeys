# crx_vehiclekeys

An all-in-one, drop-in replacement for `qb-vehiclekeys` and `qbx_vehiclekeys` built for FiveM. Supports **QBCore**, **QBox**, **ESX**, and **Standalone** setups with **oxmysql** per-character persistence (`qb-multicharacter` compatible), automatic framework/target/inventory/dispatch detection, and fallbacks.

---

## Features

- **Drop-In Compatibility:** Provides native exports, cross-resource export handlers (`__cfx_export_*`), and events for `qb-vehiclekeys` and `qbx_vehiclekeys`, ensuring seamless compatibility with existing garage, dealership, and police scripts.
- **Persistent Per-Character Keys (`oxmysql`):** Automatically creates a `crx_vehiclekeys` SQL table and saves keys per character (`citizenid` / `identifier`). Fully compatible with `qb-multicharacter` (each character has their own separate keyring) and includes a JSON fallback when `oxmysql` is not present.
- **Third-Eye Door Lockpicking:** Target the driver-side door (`ox_target`, `qb-target`, `qtarget`) with a lockpick to trigger a 4-stage `ox_lib` WASD skill check (**4x Medium** for normal `lockpick`, **4x Easy** for `advancedlockpick`).
  - Picking the door does **not** alert police.
  - Failing more than 3 times (on the 4th fail) jams the door lock, sets off the car alarm, alerts police, and requires smashing the driver window to get inside.
- **Custom HTML Wire Hotwiring:** Use a `lockpick` or `advancedlockpick` inside a vehicle to open an *Among Us*-style wire connection minigame to jump the ignition.
- **Smart Police Dispatch & Car Alarms:**
  - Smashing the driver-side window lets you enter the vehicle immediately without keys, triggers a single-cycle car alarm, and sends 1 police dispatch alert.
  - Hotwiring triggers the car alarm and police dispatch—**unless** the window was already smashed or the lock was jammed, preventing duplicate police alerts on the same vehicle.
- **3-Second Armed NPC Hijacking & Carjacking:**
  - Aim a firearm at an NPC driver for 3 seconds (`ox_lib` progress bar) or throw an NPC driver out of their car to take the keys.
  - Hijacking does **not** trigger the car alarm; instead, the NPC flees on foot with a phone in hand and calls police dispatch.
- **Deceased Drivers & Vehicle Search:**
  - Pulling a deceased NPC driver from the driver's seat grants the keys.
  - Press **`H`** while in the driver's seat of a keyless vehicle to search the interior for keys or loose cash.
- **vMenu / Spawner Support:** Automatically grants and saves keys when spawning vehicles via vMenu or spawner menus.
- **Key Fob & Commands:** Toggle locks with **`L`** (configurable keybind), `/lockcar`, `/unlockcar`, `/givekeys [id]`, and admin `/addkeys [id] [plate]` with chat autocomplete suggestions.
- **Keep Engine Running:** Hold **`F`** while exiting a running vehicle to leave the engine and lights on.

---

## Supported Integrations (Auto-Detected)

| Category | Supported Resources |
| :--- | :--- |
| **Frameworks** | `qb-core`, `qbx_core`, `es_extended` (ESX), `standalone` |
| **Database** | `oxmysql` (auto-creates table), `json` fallback |
| **Target Systems** | `ox_target`, `qb-target`, `qtarget`, `none` |
| **Inventories** | `ox_inventory`, `qb-inventory`, `ps-inventory`, `qs-inventory`, `esx`, `standalone` |
| **Police Dispatch** | `ps-dispatch`, `cd_dispatch`, `qs-dispatch`, `rcore_dispatch`, `qb-policejob`, `none` |

---

## Dependencies

- [ox_lib](https://github.com/overextended/ox)
- [oxmysql](https://github.com/overextended/oxmysql) *(recommended for persistent per-character SQL storage)*

---

## Installation

1. **Remove Old Key Scripts:** Delete or remove `qb-vehiclekeys` and/or `qbx_vehiclekeys` from your `resources` folder and `server.cfg`.
2. **Add Resource:** Place `crx_vehiclekeys` into your `resources` directory.
3. **Configure `server.cfg`:** Ensure `crx_vehiclekeys` starts **after** `oxmysql`, `ox_lib`, your framework, inventory, and target resources:
   ```cfg
   ensure oxmysql
   ensure ox_lib
   ensure crx_vehiclekeys
   ```
4. **Database Setup:** No manual SQL import is required—`crx_vehiclekeys` automatically creates the `crx_vehiclekeys` table on startup. If you prefer to run it manually, use:
   ```sql
   CREATE TABLE IF NOT EXISTS `crx_vehiclekeys` (
       `id` INT AUTO_INCREMENT PRIMARY KEY,
       `plate` VARCHAR(15) NOT NULL,
       `citizenid` VARCHAR(60) NOT NULL,
       UNIQUE KEY `unique_plate_char` (`plate`, `citizenid`),
       INDEX `idx_citizenid` (`citizenid`)
   ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
   ```
5. **Configure `ox_inventory` (If Applicable):** Add the client export to both `lockpick` and `advancedlockpick` in `ox_inventory/data/items.lua`:
   ```lua
   ['lockpick'] = {
       label = 'Lockpick',
       weight = 160,
       client = {
           export = 'crx_vehiclekeys.UseLockpick'
       }
   },

   ['advancedlockpick'] = {
       label = 'Advanced Lockpick',
       weight = 200,
       client = {
           export = 'crx_vehiclekeys.UseLockpick'
       }
   },
   ```
6. **Customize:** Adjust keybinds, timers, chances, and overrides in `config.lua`.

---

## Commands & Controls

| Command / Key | Description |
| :--- | :--- |
| **`L`** | Toggle lock/unlock on your nearest keyed vehicle |
| **`H`** | Search the vehicle interior for keys or cash (when seated without keys) |
| **Hold `F`** | Exit the vehicle while leaving the engine running |
| `/lockcar` | Lock your nearby vehicle |
| `/unlockcar` | Unlock your nearby vehicle |
| `/givekeys [id]` | Give keys for your current/nearest vehicle to a player (or closest player if ID omitted) |
| `/addkeys [id] [plate]` | *(Admin)* Grant permanent keys for a specific license plate to a player |

---

## Exports

### Client Exports
```lua
-- Check if the local player has keys for a plate
local hasKeys = exports['crx_vehiclekeys']:HasKeys(plate)

-- Give keys for a plate to the local player
exports['crx_vehiclekeys']:GiveKeys(plate)

-- Remove keys for a plate from the local player
exports['crx_vehiclekeys']:RemoveKeys(plate)

-- Trigger lockpick / hotwire action
exports['crx_vehiclekeys']:UseLockpick()
```

### Server Exports
```lua
-- Grant permanent keys to a player's active character
exports['crx_vehiclekeys']:GiveKeys(source, plate)

-- Remove keys from a player's active character
exports['crx_vehiclekeys']:RemoveKeys(source, plate)

-- Check if a player's active character has keys for a plate
local hasKeys = exports['crx_vehiclekeys']:HasKeys(source, plate)
```
