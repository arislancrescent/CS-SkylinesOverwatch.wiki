Singleton: `SkylinesOverwatch.Data.Instance`

## General Notes

1. All IDs belong to active entries, except for the `-Removed` ones

2. `CitizenManager` has two parts: `m_citizens` and `m_instances` 
 
    * `m_citizens` contains all humans (no animals) simulated in the game world. All stats are calculated for these. If you want to do anything that's stat-based, use these. Just be aware that even if an entry is active, Citizen.Info might not exist.

    * `m_instances` contains all humans and animals currently visually presented. Only travel position is calculated for these. If you want to remove something visually, this is what you need.

3. Even though IDs reported by Skylines Overwatch are generally active, you should not blindly assume that. By the time your mod receives the IDs, one of them might no longer be active. At least do a sanity check on `m_flag`.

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