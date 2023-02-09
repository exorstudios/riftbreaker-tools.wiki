# Guides
# Entity files
## Using mods for buildings
<details> 
In the Riftbreaker, towers can be modded just as the weapons of the mech. These mods are called [weapon mods](https://riftbreaker.fandom.com/wiki/Weapon_mods) and enhance the tower in many different ways.

Using the entity file, it is possible to allow other buildings to use mods too.

### EquipmentComponent
A great example of a building that allows for "slots" to be filled with an entity is the [Flora Cultivator](https://riftbreaker.fandom.com/wiki/Flora_Cultivator). In there you can choose from all the different sapling it should plant.

In the entity file for that building, it has the code for it:
```lua
EquipmentComponent
{
    equipment
    {
        Equipment Equipment
        {
            slots
            {        
                EquipmentSlot
                {
                    name            "MOD_1"
                    allow_types        "saplings"
                    subslots_count    "1"
                }                            
            }
        }
    }
}
```
The name of the EquipmentSlot can be MOD_1, MOD_2, MOD_3 for all the available mod slots.

The allow_types references the type of an entity in a blueprint, here it is in the file "items/loot/saplings/biomas_sapling_item":
```
EntityBlueprint
{ 
	name "items/loot/saplings/biomas_sapling_item"

	InventoryItemDesc
	{
		type 			"saplings"
		name 			"resource_name/biomas_sapling"
		icon			"gui/hud/flora/biomass_sapling_icon"
		bigger_icon 	"gui/hud/flora/biomass_sapling_icon"
		is_persistant 	"1"
	}

	DatabaseDesc
	{
		plant_prefab		string:"biomas_sapling"
		biome_requirement	string:"jungle"
	}
}
```
Towers and weapons don't have the EquipmentComponent inside their file, since they have auto-generated EquipmentComponent based on level and receive mod slots based on quality.

</details>  

# Lua files
# GUI / Texture files
# Mesh files
# DAT files
## Modifying original files by creating injection files 
<details>   

### Information 
Sometimes you want to modify files which are either very long or are often changed by the developers so you have to re-edit them after every patch to keep up with the game version.

For this case, the developers added an option to create injection files which are automatically added to the original files they belong to.

Example: The file "weapon_stats.dat" is very long. It would be tedious to keep up with updating it every patch. So you create "XYZ_weapon_stats.dat" where you add your new stuff. 
### Requirements
The file you create has to have the original file name in its name.

Like in the example, original file name: "weapon_stats.dat", injection file name: "XYZ_weapon_stats.dat" where XYZ can be whatever you want, like the name of the mod you are creating.

Supported paths:

* scripts\blueprint_tables\* (not vegetation_lifecycle.dat)
* scripts\buildings\*
* scripts\debug\*
* scripts\hud\*
* scripts\units\*
</details> 

# Audio files
# Ingame
# Crashes
# Errors
