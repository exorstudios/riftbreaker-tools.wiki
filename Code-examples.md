# FindService
## FindService:FindEmptySpotInRadius
```lua
local l_emptyspot = FindService:FindEmptySpotInRadius( entity, min_range, max_range, "", "")
l_emptyspot          -- seems useless
l_emptyspot.first    -- is a boolean, returns true/false if a spot has been found
l_emptyspot.second   -- is a vec3, returns the actual coordinates we searched for
l_emptyspot.second.x -- returns the spots x coordinates
l_emptyspot.second.y -- returns the spots y coordinates
l_emptyspot.second.z -- returns the spots z coordinates
```
***
 
# Simple Save + Load function
## Requirements
```lua
local l_db = PlayerService:GetOrCreateGlobalDatabase("NameOfDatabase")
```
## Save  
```lua
function Save()
    l_db:SetInt("Kills", variable_kills)
    l_db:SetInt("CurrentPlayerLevel", variable_currentplayerlevel)
end
```  
## Load  
```lua
function Load()
    variable_kills = l_db:GetInt("Kills")
    variable_currentplayerlevel = l_db:GetInt("CurrentPlayerLevel")
end
```  
***



# Simple mod version check
## Requirements
```lua
local mod_version = 1
local l_db = PlayerService:GetOrCreateGlobalDatabase("NameOfDatabase")
l_db:SetInt("Version", mod_version ) -- on first start
```
## Version check
```lua
function CheckForVersionUpdate()
    ConsoleService:Write("> Checking for mod version update")

    if l_db:GetIntOrDefault("Version", 1) < mod_version then
        ConsoleService:Write(">> New mod version found")
        ConsoleService:Write(">> Current version: " .. tostring(l_db:GetInt("Version")))
        ConsoleService:Write(">> New version: " .. tostring(mod_version ))
        -- do stuff here
        -- do stuff here
        ConsoleService:Write(">> Update completed")
        l_db:SetInt("Version", mod_version )
    else
        ConsoleService:Write(">> No new mod version found")
    end

end
```
***



# Write in the console when debug is enabled
## Requirements
```lua
local debug = false  -- somewhere at the beginning of your script, change between false/true to enable or disable debug
```  
## Function
```lua
local function WriteIfVerbose( text )
    if debug == true and text ~= NIL then
        ConsoleService:Write(text)
    end
end
```  
***



# Find enemy ground units
## Function
```lua
   local l_player = PlayerService:GetPlayerControlledEnt( 0 )
   local predicate = {
	signature = "TeamComponent",  -- only allows xyzComponent, not xyzDesc
	type="ground_unit",
	filter = function(entity)
		return EntityService:IsInTeamRelation(l_player, entity, "hostility")
	end
   }
```
***


# Show a popup with buttons
## Functions
```lua
function day_cycle_machine:ShowEventPopup()

	GuiService:OpenPopup(self.entity, "gui/popup/popup_template_1button", '<style="header_35">A random event just happened</style>\r\nEvent kind:<style="big_red"> Negative</style>\r\nRiggs just broke a servo reducing his walking speed by 30%')
	self:RegisterHandler(self.entity, "GuiPopupResultEvent", "OnGuiPopupResultEvent")

end


function day_cycle_machine:OnGuiPopupResultEvent( evt )

	if ( evt:GetResult() == "button_ok" ) then
		ConsoleService:Write("Ok!")
	end
	self:UnregisterHandler(evt:GetEntity(), "GuiPopupResultEvent", "OnGuiPopupResultEvent")
end
```
***
# Refreshing Gui Text
## Information
Here, we have a child entity attached to the real entity. The child entity is the Gui text we want to configure, the real entity is the player.
The idea is to have a text above the player head, which refreshes when the player killed an enemy.
## Requirements: Entity file
We have to add the child to the real entity 
```lua
	EntityBlueprint
        {
	        IdDesc
		{
			name "player_kills"
		}
			
                TransformDesc
                {
                        position
                        {
                                x "0"
			        y "7"
			        z "0"
		        }
               }

	       GuiDesc
	       {
	               def_name                 "gui/template/text_label"
		       use_database_component     "1"
	       }
	
	       DatabaseComponent
	       {
	               tooltip_content            	string:"Kills: 0"
	       }
        }	
```
## Autoexec: Lua file  
```lua
g_kills = 0
RegisterGlobalEventHandler("EntityKilledEvent", function(evt)

    if (EntityService:IsInTeamRelation(PlayerService:GetPlayerControlledEnt(0), evt:GetEntity(), "hostility")) and (evt:GetOwner() == PlayerService:GetPlayerControlledEnt(0)) then

        local l_c_player_kills = EntityService:GetChildByName( PlayerService:GetPlayerControlledEnt(0), "player_kills" )
        g_kills = g_kills+1

        local database = EntityService:GetDatabase( l_c_player_kills )
        database:SetString("tooltip_content", tostring("Kills: " .. g_kills) )

    end

end)
```  