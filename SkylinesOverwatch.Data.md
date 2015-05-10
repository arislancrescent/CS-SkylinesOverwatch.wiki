Singleton: `SkylinesOverwatch.Data.Instance`

## General Notes

1. All IDs belong to active entries, except for the `-Removed` ones... obviously.

2. `CitizenManager` has two parts: `m_citizens` and `m_instances`
 
    * `m_citizens` contains all humans (no animals) simulated in the game world. All stats are calculated for these. If you want to do anything that's stat-based, use these. Just be aware that even if an entry is active, Citizen.Info might not exist. Do a `null` check.

    * `m_instances` contains all humans and animals currently visually presented. Only travel position is calculated for these. If you only want to remove something visually, this is what you need.

    * You can go between `m_citizens` entries and `m_instances` entries.

3. Even though IDs reported by Skylines Overwatch are active, you should not blindly assume that. By the time your mod receives the IDs, one of them might no longer be active. At least do a sanity check on `m_flag`.

4. Absent a very good reason, you should not be iterating through anything other than `-Updated` and `-Removed`. Those are the change deltas and are usually sufficient for your needs. The others should be used to determine whether your own records contain invalid entries. If your current design doesn't work with deltas, try changing your design first so it does, before resorting to iterating through full lists. Of course, if the list is very small generally and your calculations are simple, it should be fine to iterate through the others.

5. If you want efficiency and responsiveness, process the deltas on every update. It's not recommended to "poll" the data at predetermined intervals. If you choose to go down the polling route, it's much better to base the gap on update counts, rather than milliseconds. Remember, the game can't throttle your mod if you set a fixed time interval.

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

        * `ushort[] PowerPlants`

        * `ushort[] PlayerOther`

    * `ushort[] PrivateBuildings`

        * `ushort[] ResidentialBuildings`

        * `ushort[] CommercialBuildings`

        * `ushort[] IndustrialBuildings`

        * `ushort[] OfficeBuildings`

        * `ushort[] PrivateOther` Want to know where all the tourists come from? Here.

    * `ushort[] BuildingOther`

* `ushort[] BuildingsAbandoned`

* `ushort[] BuildingsBurnedDown`

* `ushort[] BuildingsWithDead`

* `ushort[] BuildingsWithGarbage`

* `ushort[] BuildingsWithFire`

* `ushort[] BuildingsWithCrime`

* `ushort[] BuildingsWithSick`

* `ushort[] BuildingsCapacityStep1`

* `ushort[] BuildingsCapacityStep2`

* `ushort[] BuildingsCapacityFull`

* `ushort[] BuildingsAdded`  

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

        * `ushort[] PassengerTrains` This does NOT include metro trains, even though MetroTrainAI derives from PassengerTrainAI.

        * `ushort[] MetroTrains`

        * `ushort[] CargoTrains`

        * `ushort[] TrainOther`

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

Yes, animals are "citizens". 

The primary types, e.g., birds, livestocks, etc., are determined through AI type reflection. Those are guaranteed to be accurate. The subtypes, e.g., seagulls, cows, etc., are determined by string matching on prefabs. There is currently an unconfirmed risk: the string matching is done on `GetLocalizedTitle()`. I need someone to test this on a non-English version of C:S to confirm the validity of this risk. 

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