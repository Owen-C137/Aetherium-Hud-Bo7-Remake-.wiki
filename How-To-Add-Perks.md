# Adding New Perks to AetheriumHUD

This guide explains how to add custom perks to the AetheriumHUD system.

## Overview

Adding perks involves two main steps:
1. Adding perk configuration to the Lua file
2. Loading perk icons in the zone file

---

## Step 1: Configure Perk in Lua

### File Location
Navigate to: `usermaps\zm_weapon_ports\ui\uieditor\widgets\HUD\Mappings\AtheriumPerks.lua`

### Template Structure

Use this template to add a new perk:

```lua
{
	name = "PERK_NAME",
	cost = PERK_COST,
	description = "PERK_DESCRIPTION",
	image = "PERK_SHADER",
	specialty = "PERK_SPECIALTY",
	clientFieldName = "PERK_CLIENTFIELDNAME"
},
```

### Parameter Definitions

| Parameter | Description | Example |
|-----------|-------------|---------|
| `PERK_NAME` | The actual display name of the perk | `JUGGER-NOG` |
| `PERK_COST` | The amount the perk costs (points) | `2500` |
| `PERK_DESCRIPTION` | Brief description of the perk's effect | `Raises maximum health to withstand more damage` |
| `PERK_SHADER` | The perk shader/icon displayed on screen when active | `bl3_jug` |
| `PERK_SPECIALTY` | The perk's specialty identifier | `specialty_armorvest` |
| `PERK_CLIENTFIELDNAME` | The perk's client field name | `juggernaut` |

### Complete Examples

```lua
{
	name = "JUGGER-NOG",
	cost = 2500,
	description = "Raises maximum health to withstand more damage",
	image = "bl3_jug",
	specialty = "specialty_armorvest",
	clientFieldName = "juggernaut"
},
{
	name = "STAMIN-UP",
	cost = 2000,
	description = "Sprint faster and for a longer duration",
	image = "bl3_marathon",
	specialty = "specialty_staminup",
	clientFieldName = "marathon"
},
```

---

## Step 2: Load Perk Icons

### File Location
Add the perk icon images to one of the following zone files:

- **Option 1 (Map-specific):** `zone_source\zm_your_map.zone`
- **Option 2 (Grouped with HUD):** `zone_source\aetherium_hud.zpkg` *(recommended)*

### Syntax

Add one line per perk icon:

```
image,PERK_IMAGE
```

### Example

```
image,bl3_marathon
image,bl3_jug
```

---

## Summary

1. Open AtheriumPerks.lua
2. Add perk entry using the template
3. Add corresponding `image,` line to your zone file
4. Rebuild your map

Your custom perk will now appear in the AetheriumHUD!