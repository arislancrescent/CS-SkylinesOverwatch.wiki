Singleton: `SkylinesOverwatch.Data.Instance`

You can use these to check if an ID is of a certain type. For example: If you want to check if an ID you obtained from `BuildingsUpdated` is a cemetery, you can simply call `SkylinesOverwatch.Data.Instance.IsCemetery(id)`. It return `true` if the ID belongs to a cemetery; `false` if not.

A checker exists for all monitored types, including the `-Updated` and `-Removed` ones.

## Buildings

* `public bool IsBuilding(ushort id)`              

* `public bool IsBuildingUpdated(ushort id)`

* `public bool IsBuildingRemoved(ushort id)`

	* `public bool IsPlayerBuilding(ushort id)`

		* `public bool IsCemetery(ushort id)`

		* `public bool IsLandfillSite(ushort id)`

		* `public bool IsFireStation(ushort id)`

		* `public bool IsPoliceStation(ushort id)`

		* `public bool IsHospital(ushort id)`

		* `public bool IsPark(ushort id)`

		* `public bool IsPlayerOther(ushort id)`

	* `public bool IsPrivateBuilding(ushort id)`

		* `public bool IsResidentialBuilding(ushort id)`

		* `public bool IsCommercialBuilding(ushort id)`

		* `public bool IsIndustrialBuilding(ushort id)`

		* `public bool IsOfficeBuilding(ushort id)`

		* `public bool IsPrivateOther(ushort id)`

	* `public bool IsBuildingOther(ushort id)`

* `public bool IsBuildingsAbandoned(ushort id)`

* `public bool IsBuildingsWithDead(ushort id)`

* `public bool IsBuildingsWithGarbage(ushort id)`

* `public bool IsBuildingsWithFire(ushort id)`

* `public bool IsBuildingsWithCrime(ushort id)`

* `public bool IsBuildingsWithSick(ushort id)`

## Vehicles

* `public bool IsVehicle(ushort id)`

* `public bool IsVehicleUpdated(ushort id)`

* `public bool IsVehicleRemoved(ushort id)`

	* `public bool IsCar(ushort id)`

		* `public bool IsHearse(ushort id)`

		* `public bool IsGarbageTruck(ushort id)`

		* `public bool IsFireTruck(ushort id)`

		* `public bool IsPoliceCar(ushort id)`

		* `public bool IsAmbulance(ushort id)`

		* `public bool IsBuse(ushort id)`

		* `public bool IsCarOther(ushort id)`

	* `public bool IsTrain(ushort id)`

		* `public bool IsPassengerTrain(ushort id)`

		* `public bool IsMetroTrain(ushort id)`

		* `public bool IsCargoTrain(ushort id)`

		* `public bool IsTrainOther(ushort id)`

	* `public bool IsAircraf(ushort id)`

	* `public bool IsShip(ushort id)`

	* `public bool IsVehicleOther(ushort id)`

## Humans

* `public bool IsHuman(uint id)`

* `public bool IsHumanUpdated(uint id)`

* `public bool IsHumanRemoved(uint id)`

	* `public bool IsResident(uint id)`

	* `public bool IsServicePerson(uint id)`

	* `public bool IsTourist(uint id)`

	* `public bool IsHumanOther(uint id)`

## Animals

* `public bool IsAnimal(ushort id)`

* `public bool IsAnimalUpdated(ushort id)`

* `public bool IsAnimalRemoved(ushort id)`

	* `public bool IsBird(ushort id)`

		* `public bool IsSeagull(ushort id)`

	* `public bool IsLivestock(ushort id)`

		* `public bool IsCow(ushort id)`

		* `public bool IsPig(ushort id)`

	* `public bool IsPet(ushort id)`

		* `public bool IsDog(ushort id)`

	* `public bool IsWildlife(ushort id)`

		* `public bool IsWolf(ushort id)`

		* `public bool IsBear(ushort id)`

		* `public bool IsMoose(ushort id)`

	* `public bool IsAnimalOther(ushort id)`