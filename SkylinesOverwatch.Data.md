Singleton: `SkylinesOverwatch.Data.Instance`

## Buildings

Source: `Singleton<BuildingManager>.instance.m_buildings.m_buffer`

* `ushort[] Buildings`

    * `ushort[] PlayerBuildings`

        * `ushort[] Cemeteries`

        * `ushort[] LandfillSites`

        * `ushort[] FireStations`

        * `ushort[] PoliceStations`

        * `ushort[] Hospitals`

        * `ushort[] Parks`

        * `ushort[] PlayerOther`

    * `ushort[] PrivateBuildings`

        * `ushort[] ResidentialBuildings`

        * `ushort[] CommercialBuildings`

        * `ushort[] IndustrialBuildings`

        * `ushort[] OfficeBuildings`

        * `ushort[] PrivateOther`

* `ushort[] BuildingsAbandoned`

* `ushort[] BuildingsWithDead`

* `ushort[] BuildingsWithGarbage`

* `ushort[] BuildingsWithFire`

* `ushort[] BuildingsWithCrime`

* `ushort[] BuildingsWithSick`

* `ushort[] BuildingsUpdated`  

* `ushort[] BuildingsRemoved`  

## Vehicles

Source: `Singleton<VehicleManager>.instance.m_vehicles.m_buffer`

* `ushort[] Vehicles`

    * `ushort[] Cars`

        * `ushort[] Hearses`

        * `ushort[] GarbageTrucks`

        * `ushort[] FireTrucks`

        * `ushort[] PoliceCars`

        * `ushort[] Ambulances`

        * `ushort[] Buses`

        * `ushort[] CarOther`

    * `ushort[] Trains`

    * `ushort[] Aircrafts`

    * `ushort[] Ships`

    * `ushort[] VehicleOther`

* `ushort[] VehiclesUpdated`  

* `ushort[] VehiclesRemoved`  

## Humans

Source: `Singleton<CitizenManager>.instance.m_citizens.m_buffer`

* `uint[]   Humans`

    * `uint[]   Residents`

    * `uint[]   ServicePersons`

    * `uint[]   Tourists`

    * `uint[]   HumanOther`

* `uint[]   HumansUpdated`  

* `uint[]   HumansRemoved`  

## Animals

Source: `Singleton<CitizenManager>.instance.m_instances.m_buffer`

* `ushort[] Animals`

    * `ushort[] Birds`

        * `ushort[] Seagulls`

    * `ushort[] Livestocks`

        * `ushort[] Cows`

        * `ushort[] Pigs`

    * `ushort[] Pets`

        * `ushort[] Dogs`

    * `ushort[] Wildlife`

        * `ushort[] Wolves`

        * `ushort[] Bears`

        * `ushort[] Moose`

    * `ushort[] AnimalOther`

* `ushort[] AnimalsUpdated`  

* `ushort[] AnimalsRemoved`