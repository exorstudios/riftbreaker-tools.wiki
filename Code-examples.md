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



# Timer
## TimerComponent
```lua
function timer_based_unit:OnTimerElapsedEvent( evt )
    local handler = self[evt:GetName()]
    handler(self)
end

function timer_based_unit:RequestTimerCallback( function_name, timeout)
    -- Ensure entity has TimerComponent
    EntityService:CreateComponent( self.entity, "TimerComponent")
    QueueEvent( "SetTimerRequest", self.entity, function_name, timeout )
end

function timer_based_unit:OnInit()
    self:RegisterHandler( self.entity, "TimerElapsedEvent", "OnTimerElapsedEvent")

    self:RequestTimerCallback("SpawnUnits", 10.0)
    self:RequestTimerCallback("DoRandomStuff", 3.0)
end

function timer_based_unit:DoRandomStuff()
    -- do stuff
end

function timer_based_unit:SpawnUnits()
    -- do stuff
end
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
function L4L_Load()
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
