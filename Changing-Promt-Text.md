# Customizing Cursor Hint Prompts in AetheriumHUD

This guide explains how to change the text and icons for the various cursor hint prompts in AetheriumHUD.

## Step 1: Locate Prompt Widget Files

Navigate to:

`ui\uieditor\widgets\HUD\ZM_CursorHint\Prompts`

Each prompt type has its own widget file:

- `PromptDefault.lua` — Only change the icon for this. **Do not** change the text; it uses the full hint string and is used for everything without a custom prompt. If you change the icon, make sure to include it in your map's zone.
- `PromptBBG.lua`
- `PromptDoors.lua`
- `PromptMysteryBox.lua`
- `PromptPAP.lua`
- `PromptPerks.lua`
- `PromptPowerRequired.lua`
- `PromptPowerSwitch.lua`
- `PromptWallBuy.lua`
- `PromptTemplate.lua` — Ignore this; it's just a template for custom prompts.

---

## Step 2: Example — Editing PromptDoors

### Changing the Prompt Title
Find the line:

```lua
-- Title: "Locked Area"
self.titleText:setText("Locked Area")
```

Change the string to whatever you want the title to say. This is used for both doors and debris.

### Changing the Prompt Description

Do not edit the initial description setup:

```lua
-- Description: "Buy to unlock new areas" or "Clear debris to unlock new areas"
self.descText = LUI.UIText.new()
self.descText:setLeftRight(true, false, 620, 767)
self.descText:setTopBottom(true, false, 467, 474)
self.descText:setText("Buy to unlock new areas")
self.descText:setTTF("fonts/ltromatic.ttf")
self.descText:setRGB(1, 1, 1)
self.descText:setAlignment(Enum.LUIAlignment.LUI_ALIGNMENT_LEFT)
self:addElement(self.descText)
```

Instead, scroll to the bottom of the file and look for logic like this:

```lua
-- Update description and footer based on type
if isDebris then
    self.descText:setText("Clear debris to unlock new areas") -- Change this to update all debris prompt descriptions
    self.footerText2:setText("To Clear") -- Text next to Hold F in the footer
elseif isDoor then
    self.descText:setText("Buy to unlock new areas") -- Change this to update all door prompt descriptions
    self.footerText2:setText("To Open") -- Text next to Hold F in the footer
else
    -- Generic door/debris
    self.descText:setText("Buy to unlock new areas") -- Optional: change if needed
    self.footerText2:setText("To Buy")
end
```

---

## Notes

- Not all prompts will be set up exactly like this. If you're unsure, don't change anything.
- For help, you can message me on Discord: [pzt9gRDPPS](https://discord.gg/pzt9gRDPPS)