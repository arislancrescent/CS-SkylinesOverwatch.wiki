Singleton: `SkylinesOverwatch.Settings.Instance`

## Debug

`true` turns on debugging  
`false` turns off debugging (default). You cannot set it to `false`

* `Debug.BuildingMonitor`

* `Debug.VehicleMonitor`

* `Debug.HumanMonitor`

* `Debug.AnimalMonitor`

## Disabled

`true` turns off a monitor (default). You cannot set it to `true`  
`false` turns on a monitor

You need to explicitly turn on the monitors that you need. Make sure you turn on the entire hierarchy. For example, if you want to track cemeteries, it is not enough to just set `Disabled.Cemeteries` to false. You have to set `Disabled.PlayerBuildings` and `Disabled.BuildingMonitor` to false as well.

Note that you don't have to specify the exact animal to monitor, e.g., seagulls, cows, etc., as long as you enable the animal's category, e.g., birds, livestocks, etc. This is because the exact animals are not actual types; they are prefabs. Monitors are only set at the type level.

* `BuildingMonitor`
    
    * `PlayerBuildings`  
        
        * `Cemeteries`
        
        * `LandfillSites`
        
        * `FireStations`
        
        * `PoliceStations`
        
        * `Hospitals`
        
        * `Parks`
        
        * `PlayerOther`
    
    * `PrivateBuildings`  
        
        * `ResidentialBuildings`
        
        * `CommercialBuildings`
        
        * `IndustrialBuildings`
        
        * `OfficeBuildings`
        
        * `PrivateOther`
    
    * `DeadStatus`    
    
    * `GarbageStatus`
    
    * `FireStatus`
    
    * `CrimeStatus`
    
    * `SickStatus`

* `VehicleMonitor`
    
    * `Cars`
        
        * `Hearses`
        
        * `GarbageTrucks`
        
        * `FireTrucks`
        
        * `PoliceCars`
        
        * `Ambulances`
        
        * `Buses`
        
        * `CarOther`
    
    * `Trains`
    
    * `Aircrafts`
    
    * `Ships`
    
    * `VehicleOther`

* `HumanMonitor`
    
    * `Residents`
    
    * `ServicePersons`
    
    * `Tourists`
    
    * `HumanOther`

* `AnimalMonitor`
    
    * `Birds`
    
    * `Livestocks`
    
    * `Pets`
    
    * `Wildlife`
    
    * `AnimalOther`