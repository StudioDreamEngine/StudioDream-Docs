---
title: Utils
---
# Utils

These things might help you thought your journey!

## Timer using time()

```lua
    local RuntimeService = Service("RuntimeService")
    local TimerStart = time()
    local Duration = 10

    RuntimeService.OnStep:Connect(function(dt) -- Continue function render
        if time() - TimerStart >= Duration then -- Subtracts current time with the time start, then checks if its equal or more then the Duration value
            print(tostring(Duration).." seconds passed!") -- If it is, print!
        end
    end)
```