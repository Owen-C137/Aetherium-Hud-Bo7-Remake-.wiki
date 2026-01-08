# Customizing Player Character Icons in AetheriumHUD

This guide explains how to change the player character icons in the AetheriumHUD system.

## Step 1: Edit Character Icon Mappings

### File Location
Navigate to: `ui\uieditor\widgets\HUD\Mappings\AetheriumCharacters.lua`

### Example Mapping
You will find entries like:

```lua
["uie_t7_zm_hud_score_char1"] = "i_mtl_ui_icon_operators_nikolai",     -- Nikolai
["uie_t7_zm_hud_score_char2"] = "i_mtl_ui_icon_operators_takeo",       -- Takeo
["uie_t7_zm_hud_score_char3"] = "i_mtl_ui_icon_operators_dempsey",     -- Dempsey
["uie_t7_zm_hud_score_char4"] = "i_mtl_ui_icon_operators_richtofen",   -- Richtofen
```

To change the icon for a player character, simply replace the value (the image name) with the image you want to display for that character.

#### Example (Custom Images)

```lua
["uie_t7_zm_hud_score_char1"] = "custom_icon_nikolai",     -- Nikolai
["uie_t7_zm_hud_score_char2"] = "custom_icon_takeo",       -- Takeo
["uie_t7_zm_hud_score_char3"] = "custom_icon_dempsey",     -- Dempsey
["uie_t7_zm_hud_score_char4"] = "custom_icon_richtofen",   -- Richtofen
```

---

## Step 2: Load Character Icon Images

Add the new character icon images to your zone file so they are available in-game.

### File Location
Add to one of the following:

- **Option 1 (Map-specific):** `zone_source\zm_your_map.zone`
- **Option 2 (Grouped with HUD):** `zone_source\aetherium_hud.zpkg` *(recommended)*

### Syntax
Add one line per character icon:

```
image,ICON_IMAGE_NAME
```

#### Example

```
image,custom_icon_nikolai
image,custom_icon_takeo
image,custom_icon_dempsey
image,custom_icon_richtofen
```

---

## Summary

1. Open AetheriumCharacters.lua
2. Update the icon image names for each character as desired
3. Add the corresponding `image,` lines to your zone file
4. Rebuild your map

Your custom player icons will now appear in the AetheriumHUD!



