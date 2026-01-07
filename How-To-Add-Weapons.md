# Adding New Weapons to AetheriumHUD

This guide explains how to add custom weapons to the AetheriumHUD system.

## Overview

Adding weapons involves two main steps:
1. Adding weapon configuration to the Lua file
2. Loading weapon icons in the zone file

---

## Step 1: Configure Weapon in Lua

### File Location
Navigate to: `ui\uieditor\widgets\HUD\Mappings\AetheriumWeapons.lua`

### Template Structure

Use this template to add a new weapon:

```lua
["WEAPON_CODENAME"] = {
	ingame_name = "WEAPON_INGAME_NAME",
	icon = "WEAPON_IMAGE",
	description = "WEAPON_DESCRIPTION"
},
```

### Parameter Definitions

| Parameter | Description | Example |
|-----------|-------------|---------|
| `WEAPON_CODENAME` | The weapon's codename without the `_zm` suffix. This matches the name used in your map's zone file. | `pistol_standard` |
| `WEAPON_INGAME_NAME` | The display name shown in-game | `Mr6` |
| `WEAPON_IMAGE` | The icon image asset name for the HUD loadout section | `t7_icon_weapon_pistol_standard_pu` |
| `WEAPON_DESCRIPTION` | Brief description of the weapon | `Semi-auto pistol. Strongest damage in class.` |

> **Important:** Do NOT include the `_zm` suffix in `WEAPON_CODENAME`. For example, if your zone file loads `pistol_standard_zm`, use only `pistol_standard`.

### Complete Examples

```lua
["pistol_standard"] = {
	ingame_name = "Mr6",
	icon = "t7_icon_weapon_pistol_standard_pu",
	description = "Semi-auto pistol. Strongest damage in class."
},
["sat_ar_hawk"] = {
	ingame_name = "M15 MOD 0",
	icon = "i_mtl_sat_icon_weapon_sat_ar_hawk_ao",
	description = "Full-auto assault rifle with balanced stats"
},
```

---

## Step 2: Load Weapon Icons

### File Location
Add the weapon icon images to one of the following zone files:

- **Option 1 (Map-specific):** `zone_source\zm_your_map.zone`
- **Option 2 (Grouped with HUD):** `zone_source\aetherium_hud.zpkg` *(recommended)*

### Syntax

Add one line per weapon icon:

```
image,WEAPON_IMAGE
```

### Example

```
image,t7_icon_weapon_pistol_standard_pu
image,i_mtl_sat_icon_weapon_sat_ar_hawk_ao
```

---

## Summary

1. Open [AetheriumWeapons.lua](ui/uieditor/widgets/HUD/Mappings/AetheriumWeapons.lua)
2. Add weapon entry using the template (without `_zm` suffix)
3. Add corresponding `image,` line to your zone file
4. Rebuild your map

Your custom weapon will now appear in the AetheriumHUD!