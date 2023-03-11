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