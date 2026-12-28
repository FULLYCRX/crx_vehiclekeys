# crx_vehiclekeys

An all-in-one, drop-in replacement for `qb-vehiclekeys` and `qbx_vehiclekeys` built for FiveM. Supports **QBCore**, **QBox**, **ESX**, and **Standalone** setups with **oxmysql** per-character persistence (`qb-multicharacter` compatible), automatic framework/target/inventory/dispatch detection, and fallbacks.

---

## Features

- **Drop-In Compatibility:** Provides native exports, cross-resource export handlers (`__cfx_export_*`), and events for `qb-vehiclekeys` and `qbx_vehiclekeys`, ensuring seamless compatibility with existing garage, dealership, and police scripts.
- **Persistent Per-Character Keys (`oxmysql`):** Automatically creates a `crx_vehiclekeys` SQL table and saves keys per character (`citizenid` / `identifier`). Fully compatible with `qb-multicharacter` (each character has their own separate keyring) and includes a JSON fallback when `oxmysql` is not present.
- **GTA 6-Style Key Fob Cloner (`keycloner`):**
  - Use within **8 meters** (configurable `5–10m`) of a locked vehicle to pull out a signal scanner and open the circular frequency dial UI.
  - Move your mouse around the dial until the ring shakes and glows red to lock onto the key fob frequency—unlocking the doors and adding the vehicle's keys to your character permanently.
- **Third-Eye Door Lockpicking:** Target the driver-side door (`ox_target`, `qb-target`, `qtarget`) with a lockpick to trigger a 4-stage `ox_lib` WASD skill check (**4x Medium** for normal `lockpick`, **4x Easy** for `advancedlockpick`).
  - Picking a civilian door does **not** alert police.
  - Failing more than 3 times (on the 4th fail) jams the door lock, sets off the car alarm, alerts police, and requires smashing the driver window to get inside.
  - Lockpicking or hotwiring any **Emergency Vehicle** (Class `18`) triggers the car alarm and police dispatch **immediately**.
- **Custom HTML Wire Hotwiring:** Use a `lockpick` or `advancedlockpick` inside a vehicle to open an *Among Us*-style wire connection minigame to jump the starter.
- **Smart Police Dispatch & Car Alarms:**
  - Smashing the driver-side window of a locked vehicle from outside lets you enter immediately without keys, triggers a single-cycle car alarm, and sends 1 police dispatch alert (crash/driving damage never triggers false alarms).
  - Hotwiring triggers the car alarm and police dispatch—**unless** the window was already smashed or the lock was jammed, preventing duplicate police alerts on the same vehicle.
- **3-Second Armed NPC Hijacking & Carjacking:**
  - Aim a firearm at a non-law-enforcement NPC driver for 3 seconds (`ox_lib` progress bar). The driver waits inside with their hands up until the progress bar finishes, then hands over the keys, steps out, and flees on foot with a phone in hand calling the police (without despawning).
  - If the driver is killed before the 3 seconds finish, the hijack fails immediately—you can still walk up and throw their body out of the driver's seat to take the keys.
  - Law enforcement peds (Cop, Highway Cop, Sheriff, FIB, SWAT) cannot be hijacked.
- **Trunk Hiding & Removal:**
  - Third-eye the trunk (`Get in Trunk`) on any unlocked vehicle with a trunk to climb inside during a 3-second sequence with an exterior passenger-style camera view.
  - Press **`Backspace`** or **`ESC`** to climb out (blocked if someone locks the car from the outside), or have another player third-eye the trunk and select **`Remove Person from Trunk`**.
- **Locked Door Exit Prevention:** Players seated inside a locked vehicle cannot exit (`F` is disabled) until the vehicle is unlocked.
- **Deceased Drivers & Vehicle Search:**
  - Pulling a deceased NPC driver from the driver's seat grants the keys.
  - Press **`H`** while in the driver's seat of a keyless vehicle to search the interior for keys or loose cash.
- **vMenu / Spawner Support:** Automatically grants and saves keys when spawning vehicles via vMenu or spawner menus.
- **Key Fob & Commands:** Toggle locks with **`L`** (configurable keybind), `/lockcar`, `/unlockcar`, `/givekeys [id]`, and admin `/addkeys [id] [plate]` with chat autocomplete suggestions.
- **Keep Engine Running:** Hold **`F`** while exiting an unlocked running vehicle to leave the engine and lights on.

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

- [ox_lib](https://github.com)
- [oxmysql](https://github.com) *(recommended for persistent per-character SQL storage)*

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
5. **Configure Inventory Items:** Add `lockpick`, `advancedlockpick`, and `keycloner` to your inventory system:

   - **`ox_inventory` (`ox_inventory/data/items.lua`):**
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

     ['keycloner'] = {
         label = 'Key Fob Cloner',
         weight = 250,
         client = {
             export = 'crx_vehiclekeys.UseKeyCloner'
         }
     },
     ```

   - **`qb-inventory` / `ps-inventory` / `qs-inventory` (`qb-core/shared/items.lua`):**
     *(Usable item callbacks are registered automatically by `crx_vehiclekeys`)*
     ```lua
     ['lockpick'] = {
         ['name'] = 'lockpick',
         ['label'] = 'Lockpick',
         ['weight'] = 160,
         ['type'] = 'item',
         ['image'] = 'lockpick.png',
         ['unique'] = false,
         ['useable'] = true,
         ['shouldClose'] = true,
         ['combinable'] = nil,
         ['description'] = 'A basic lockpick set for doors and ignitions.'
     },

     ['advancedlockpick'] = {
         ['name'] = 'advancedlockpick',
         ['label'] = 'Advanced Lockpick',
         ['weight'] = 200,
         ['type'] = 'item',
         ['image'] = 'advancedlockpick.png',
         ['unique'] = false,
         ['useable'] = true,
         ['shouldClose'] = true,
         ['combinable'] = nil,
         ['description'] = 'High-grade tension tools and picks.'
     },

     ['keycloner'] = {
         ['name'] = 'keycloner',
         ['label'] = 'Key Fob Cloner',
         ['weight'] = 250,
         ['type'] = 'item',
         ['image'] = 'keycloner.png',
         ['unique'] = false,
         ['useable'] = true,
         ['shouldClose'] = true,
         ['combinable'] = nil,
         ['description'] = 'Handheld RF scanner used to clone nearby vehicle key fobs.'
     },
     ```

   - **ESX (`items` SQL table):**
     *(Usable item callbacks are registered automatically by `crx_vehiclekeys`)*
     ```sql
     INSERT INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
         ('lockpick', 'Lockpick', 1, 0, 1),
         ('advancedlockpick', 'Advanced Lockpick', 1, 0, 1),
         ('keycloner', 'Key Fob Cloner', 1, 0, 1);
     ```

6. **Customize:** Adjust keybinds, timers, distances, chances, and blacklists in `config.lua`.

---

## Commands & Controls

| Command / Key | Description |
| :--- | :--- |
| **`L`** | Toggle lock/unlock on your nearest keyed vehicle |
| **`H`** | Search the vehicle interior for keys or cash (when seated without keys) |
| **Hold `F`** | Exit an unlocked vehicle while leaving the engine running |
| **`Backspace` / `ESC`** | Climb out of a trunk (when hiding inside an unlocked vehicle) |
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

-- Trigger GTA 6-style key fob cloner scanner
exports['crx_vehiclekeys']:UseKeyCloner()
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
