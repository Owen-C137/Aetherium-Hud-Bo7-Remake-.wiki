
# Customizing Alternate Ammo Type (AAT) Icons in AetheriumHUD

This guide explains how to change the Alternate Ammo Type (AAT) icons in the AetheriumHUD system.

## Step 1: Edit AAT Icon Mappings

### File Location
Navigate to: `ui\uieditor\widgets\HUD\Mappings\AetheriumAAT.lua`

### Example Mapping
You will find entries like:

```lua
["blast_furnace"] = "i_mtl_ui_icons_elementaldamage_fire",
["dead_wire"] = "i_mtl_ui_icons_elementaldamage_electrical",
["fire_works"] = "i_mtl_ui_icons_elementaldamage_pyro",
["thunder_wall"] = "i_mtl_ui_icons_elementaldamage_storm",
["turned"] = "i_mtl_ui_icons_elementaldamage_toxic",
```

To change the icon for an AAT, simply replace the value (the image name) with the image you want to display for that ammo type.

#### Example (Custom Images)

```lua
["blast_furnace"] = "custom_icon_fire",
["dead_wire"] = "custom_icon_electrical",
["fire_works"] = "custom_icon_pyro",
["thunder_wall"] = "custom_icon_storm",
["turned"] = "custom_icon_toxic",
```

---

## Step 2: Load AAT Icon Images

Add the new AAT icon images to your zone file so they are available in-game.

### File Location
Add to one of the following:

- **Option 1 (Map-specific):** `zone_source\zm_your_map.zone`
- **Option 2 (Grouped with HUD):** `zone_source\aetherium_hud.zpkg` *(recommended)*

### Syntax
Add one line per AAT icon:

```
image,ICON_IMAGE_NAME
```

#### Example

```
image,custom_icon_fire
image,custom_icon_electrical
image,custom_icon_pyro
image,custom_icon_storm
image,custom_icon_toxic
```

---

## Summary

1. Open AetheriumAAT.lua
2. Update the icon image names for each AAT as desired
3. Add the corresponding `image,` lines to your zone file
4. Rebuild your map

Your custom AAT icons will now appear in the AetheriumHUD!