Detailed explaination of different prefab types and their values

## RailVehicle & RoadVehicle

A powered rail vehicle prefab. The main difference from a ```RoadVehicle``` is around collision handling. ```RailVehicle``` will not be able to to stop and will cause a collision. Other than that, the values loaded are roughly the same between the two.

| Setting | Value Type | Description |
| ---- | ---- | -------------------- |
| ```Id``` | Attribute | A unique identifier for the prefab. Must be the only definition for that prefab. If a prefab already exists with this ```Id``` value, then the new definition will entirely replace the old one. |
| ```Hidden``` | Attribute | A boolean that says whether the prefab should be hidden from the toolbar. Default is ```false```. If it is ```true``` then the prefab will be hidden unless cheats are enabled.
| ```ToolWindow``` | Multiple Elements | Each element reference adds the prefab to that predefined tool window category. A prefab can have as many tool window references as it needs.  |
| ```Class``` | Multiple Elements | Each element reference adds that predefined class type to the prefab. This defines what the vehicle can "run" on. Additional ```class``` definitions can be created up to a maximum flag of ```256```, so ```8``` maximum spline definition types. |
| ```Power``` | Element | The maximum power of the vehicle. Roughly equivalent to ```HP``` (horsepower). |
| ```Weight``` | Element | The weight of the vehicle. Roughly equivalent to ```US tonnes```. |
| ```MaxSpeed``` | Element | The maximum speed the vehicle will reach. Roughly in ```KM/H```. |
| ```CostPerMonth``` | Element | How much the vehicle costs per month in maintenance, in ```game dollars```. |
| ```CostInDepot``` | Element | A scale applied to the maintenance value when the vehicle is in a depot. |
| ```CostInStation``` | Element | A scale applied to the maintenance value when the vehicle is in a station. |

