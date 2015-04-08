Singleton: `SkylinesOverwatch.Settings.Instance`

## Instance.Debug

`true` turns on debugging  
`false` turns off debugging (default). You cannot set it to `false`

* `Debug.BuildingMonitor`
* `Debug.VehicleMonitor`
* `Debug.HumanMonitor`
* `Debug.AnimalMonitor`

## Instance.Disabled

`true` turns off a monitor (default). You cannot set it to `true`  
`false` turns on a monitor

You need to explicitly turn on the monitors that you need. Make sure you turn on the entire hierarchy. For example, if you want to track cemeteries, it is not enough to just set `Disabled.Cemeteries` to false. You have to set `Disabled.PlayerBuildings` and `Disabled.BuildingMonitor` to false as well.

* `Disabled.BuildingMonitor`
    
    * `Disabled.PlayerBuildings`  
        * `Disabled.Cemeteries`
        * `Disabled.LandfillSites`
        * `Disabled.FireStations`
        * `Disabled.PoliceStations`
        * `Disabled.Hospitals`
        * `Disabled.Parks`
        * `Disabled.PlayerOther`

    * `Disabled.PrivateBuildings`  
        * `Disabled.ResidentialBuildings`
        * `Disabled.CommercialBuildings`
        * `Disabled.IndustrialBuildings`
        * `Disabled.OfficeBuildings`
        * `Disabled.PrivateOther`

    * `Disabled.DeadStatus`  
    * `Disabled.GarbageStatus`
    * `Disabled.FireStatus`
    * `Disabled.CrimeStatus`
    * `Disabled.SickStatus`

* `Disabled.VehicleMonitor`

    * `Disabled.Cars`
        * `Disabled.Hearses`
        * `Disabled.GarbageTrucks`
        * `Disabled.FireTrucks`
        * `Disabled.PoliceCars`
        * `Disabled.Ambulances`
        * `Disabled.Buses`
        * `Disabled.CarOther`

    * `Disabled.Trains`
    * `Disabled.Aircrafts`
    * `Disabled.Ships`
    * `Disabled.VehicleOther`

* `Disabled.HumanMonitor`
    * `Disabled.Residents`
    * `Disabled.ServicePersons`
    * `Disabled.Tourists`
    * `Disabled.HumanOther`

* `Disabled.AnimalMonitor`
    * `Disabled.Birds`
    * `Disabled.Livestocks`
    * `Disabled.Pets`
    * `Disabled.Wildlife`
    * `Disabled.`AnimalOther