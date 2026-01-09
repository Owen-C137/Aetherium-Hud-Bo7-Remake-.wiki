# Customizing HUD Colors in AetheriumHUD

This guide explains how to change the color themes for various HUD elements in AetheriumHUD.

## Step 1: Locate Theme Image Files

In APE, find these files:

- `i_mtl_ui_hud_loadout_theme_aetherium`
- `i_mtl_ui_hud_compass_theme_aetherium`
- `i_mtl_ui_hud_party_member_theme_aetherium`
- `i_mtl_ui_hud_player_info_theme_aetherium`

## Step 2: Change Theme Image Colors

For each of the above, change the image to one of the color variants located in:

`model_export\_OwensAssets\bo7\aetherium_hud\sat_hud_colors`

# Choosing the Correct Color File

Make sure you use the correct corresponding color file. For example, if you want to change to blue, then in APE change:

`i_mtl_ui_hud_loadout_theme_aetherium` to use the file:

`model_export\_OwensAssets\bo7\aetherium_hud\sat_hud_colors\blue\ui_hud_loadout_theme_aetherium.png`

### Available Colors

- Firery Orange
- Blue
- Red
- Yellow
- Green
- Grey

## Alternative: Change Color in Lua

You can also change the color directly in the Lua file by using the `setRGB(r, g, b)` function on the image. For example, if you load the grey version:

```lua
self.image:setRGB(0.6, 0.3, 0) -- Brown
self.image:setRGB(0, 1, 1) -- Cyan
self.image:setRGB(1, 0, 1) -- Pink
```

> **Note:** If the grey version does not work as expected, you may need to create a white color version of the images for best results.

---

## Summary

1. Find the theme image files in APE
2. Swap to your desired color variant from `sat_hud_colors`
3. Or, use `setRGB` in Lua for dynamic color changes
4. Rebuild your map to see the changes
