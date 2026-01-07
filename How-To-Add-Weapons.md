Go into the: ui\uieditor\widgets\HUD\Mappings\AetheriumWeapons.lua

The use this template:

["WEAPON_CODENAME"] = {
	ingame_name = "WEAPON_INGAME_NAME",
	icon = "WEAPON_IMAGE",
	description = "WEAPON_DESCRIPTION"
},

WEAPON_CODENAME - This is the codename of the wweapon, this is the same name as the one you load in your maps zone for example pistol_standard_zm 
Note: DO NOT add the _zm suffix so you would only add pistol_standard
WEAPON_INGAME_NAME - This is the name of the weapon that shows in game for example: Mr6
WEAPON_IMAGE - This is the image you want to show in the bottom right load out section of the hud
WEAPON_DESCRIPTION - This is the description of the weapon

Full example:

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

Finally any images you add here need to be loaded in your zone:
zone_source\zm_your_map.zone 
or You could add it to the zone_source\aetherium_hud.zpkg to keep it grouped
image,t7_icon_weapon_pistol_standard_pu
image,i_mtl_sat_icon_weapon_sat_ar_hawk_ao