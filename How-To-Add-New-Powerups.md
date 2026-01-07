# Adding New Powerups to AetheriumHUD

This guide explains how to add custom powerups to the AetheriumHUD system.

## Overview

Adding powerups involves two main steps:
1. Adding powerup configuration to the Lua file
2. Loading powerup icons in the zone file

---

## Step 1: Configure Powerup in Lua

### File Location
Navigate to: `usermaps\zm_weapon_ports\ui\uieditor\widgets\HUD\AetheriumWidgets\AetheriumPowerupsContainer.lua`

### Template Structure

Use this template to add a new powerup:

```lua
{
	clientFieldName = "POWERUP_CLIENTFIELDNAME",
	name = "POWERUP_NAME",
	image = "POWERUP_IMAGE"
},
```

### Parameter Definitions

| Parameter | Description | Example |
|-----------|-------------|---------|
| `POWERUP_CLIENTFIELDNAME` | The client field name for the powerup | `powerup_instant_kill` |
| `POWERUP_NAME` | The display name of the powerup | `Insta Kill` |
| `POWERUP_IMAGE` | The image/icon displayed on the HUD when grabbed | `i_mtl_sat_ui_hud_zm_powerup_icon_instakill` |

### Complete Examples

```lua
{
	clientFieldName = "powerup_instant_kill",
	name = "Insta Kill",
	image = "i_mtl_sat_ui_hud_zm_powerup_icon_instakill"
},
{
	clientFieldName = "powerup_double_points",
	name = "Double Points",
	image = "i_mtl_sat_ui_hud_zm_powerup_icon_doublepoints"
},
```

---

## Step 2: Load Powerup Icons

### File Location
Add the powerup icon images to one of the following zone files:

- **Option 1 (Map-specific):** `zone_source\zm_your_map.zone`
- **Option 2 (Grouped with HUD):** `zone_source\aetherium_hud.zpkg` *(recommended)*

### Syntax

Add one line per powerup icon:

```
image,POWERUP_IMAGE
```

### Example

```
image,i_mtl_sat_ui_hud_zm_powerup_icon_instakill
image,i_mtl_sat_ui_hud_zm_powerup_icon_doublepoints
```

---

## Summary

1. Open [AetheriumPowerupsContainer.lua](usermaps/zm_weapon_ports/ui/uieditor/widgets/HUD/AetheriumWidgets/AetheriumPowerupsContainer.lua)
2. Add powerup entry using the template
3. Add corresponding `image,` line to your zone file
4. Rebuild your map

Your custom powerup will now appear in the AetheriumHUD!


