Singleton: `SkylinesOverwatch.Helper.Instance`

If your mod removes a tracked asset within the game, consider calling the corresponding helper function below. This helps Skylines Overwatch keeping its records up-to-date. Without making the call, Skylines Overwatch will eventually correct its records to match your actions. These calls simply make the update process more immediate. 

* `public void RequestBuildingRemoval(ushort id)`

* `public void RequestVehicleRemoval(ushort id)`

* `public void RequestHumanRemoval(uint id)`

* `public void RequestAnimalRemoval(ushort id)`
