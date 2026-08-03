<img width="1920" height="1080" alt="20260801000352_1" src="https://github.com/user-attachments/assets/a4a83e8f-f4a3-463c-b597-ca399b8c506c" />
# Vehicle Spawner

Resource version: **2.0**

Version 1.0.8 keeps the rugged 3-by-2 tablet layout and adds visible left/right controls for the full vehicle-category list. The category row also supports mouse-wheel and trackpad scrolling, while the vehicle catalog continues to load additional cards automatically.

A Qbox resource that adds a **Vehicle Spawner** tablet item to `ox_inventory`.
It reads the live vehicle table from `qbx_core`, groups vehicles by category, displays the registered make/model/price, and spawns only server-registered models.

## Requirements

- `qbx_core`
- `ox_lib`
- `ox_inventory`
- OneSync (already required by Qbox)
- The PLOKS vehicle resource started if you want to spawn its add-on vehicles

## Installation

1. Put the `vehicle_spawner` folder in your server resources, for example:

   ```text
   resources/[local]/vehicle_spawner
   ```

2. Open `ox_inventory/data/items.lua`. Paste the contents of `install/ox_inventory_item.lua` anywhere inside the main `return { ... }` table.

3. Copy `install/vehicle_spawner.png` to:

   ```text
   ox_inventory/web/images/vehicle_spawner.png
   ```

4. Make sure the required resources start first in `server.cfg`:

   ```cfg
   ensure ox_lib
   ensure qbx_core
   ensure ox_inventory
   ensure PLOKS_CARS
   ensure vehicle_spawner
   ```

   If your PLOKS resource folder has a different name, use that name. Remove the `ensure PLOKS_CARS` line if you do not use the pack.

5. Give yourself the `vehicle_spawner` item with your admin inventory tool/command, then perform a complete server restart.

## Optional admin-only access

The tablet item itself controls access by default. For admin-only spawning, change this in `config.lua`:

```lua
Config.RequireAce = true
```

Then add an ACE rule to `server.cfg`:

```cfg
add_ace group.admin vehicle_spawner.use allow
```

## Behavior and security

- Every spawn request is validated on the server.
- The player must still possess the tablet item.
- Arbitrary model injection is rejected; the model must exist in Qbox's registered vehicle table.
- The spawn area must be clear.
- A cooldown prevents button spam.
- One spawned vehicle per player is enabled by default; spawning another deletes the previous one.
- Spawned vehicles are temporary and are **not** inserted into player-owned vehicle/garage tables.
- All Qbox vehicle types are enabled by default; use `Config.AllowedTypes` or `Config.BlockedModels` to remove categories/models you do not want players to spawn.

All of these settings can be changed in `config.lua`.

## Vehicle pictures

- PLOKMJNB/FiveM-Civ-Car-Pack vehicles use the image filenames published in that repository's README.
- GTA vehicles use the official FiveM vehicle-reference image path.
- If a custom model has no published image, its card shows a model-code fallback.

To add a picture for another custom vehicle, put the image under `html/images/vehicles/`, add it to the `files` list in `fxmanifest.lua`, and add an override in `config.lua`:

```lua
Config.ImageOverrides = {
    ['mycustomcar'] = 'images/vehicles/mycustomcar.webp',
}
```

## Credits and image sources

- PLOKS pack metadata and pack image filenames: https://github.com/PLOKMJNB/FiveM-Civ-Car-Pack
- GTA vehicle reference data and official images: https://docs.fivem.net/docs/game-references/vehicle-references/vehicle-models/
