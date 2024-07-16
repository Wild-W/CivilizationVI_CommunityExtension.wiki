# Events & Processors
> 🌙 **Nightly**\
> This feature isn't released yet.

## Processors
Event dispatch system which influences function execution.

### RegisterProcessor

#### Parameters

| Parameter | Type | Description |
| - | - | - |
| name | `string` | Name of the processor. |
| processor | `function` | Lua function to process data. |

#### Example

```lua
-- The ai will always choose to vote for the city center on the urban development congress resolution
-- Additionally, print the other inputted parameters
RegisterProcessor("DistrictTargetChooser", function (info)
    local outcomeType: string
    if info.outcomeType == OutcomeTypes.A then
        outcomeType = "A"
    else if info.outcomeType == OutcomeTypes.B then
        outcomeType = "B"
    end

    print("Player Id: " .. tostring(info.PlayerId))
    print("Outcome type: " .. outcomeType)
    info.DistrictIndex = GameInfo.Districts.CITY_CENTER.Index

    return true -- Return true to stop execution. Return false to pass execution to original function.
end)
```

### Available processors

| Name | Info Parameters | Description |
| - | - | - |
| DistrictTargetChooser | {<br>  PlayerId: number, -- const<br> OutcomeType: number, -- const<br> DistrictIndex: number -- mutable | Original algorithm scores districts by the number of buildings they can construct for them across entire empire.<br>} |