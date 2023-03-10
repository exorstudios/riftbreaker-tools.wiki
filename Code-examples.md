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