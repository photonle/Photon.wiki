A few people have asked about spawning Photon-supported vehicles under their specific circumstances. This is possible to do, and literally done as easily as I can.

When you spawn a vehicle, you need to make sure you tack on the VehicleName (as in car.VehicleName). This little gem is from Sandbox and the Vehicles list (list.Get("Vehicles")). In Sandbox, when you spawn a car, .VehicleName is appended to the entity. With it, we can access the vehicle table, which includes all the info from Vehicles list. The VehicleTable includes all the precious information Photon needs to initialize. Before, you needed to call some internal functions if you were spawning cars outside the Q-menu. Now, when you create a vehicle entity, Photon will check to see if you add the .VehicleName and then automatically do the initialization procedures.

If you, your addon, or your gamemode spawns vehicles without referencing the Vehicles list, my first question is: why...? Shortly followed up by: fuck you. The Vehicles list is where vehicle addons have to live. Without the VehicleName and therefore without the VehicleTable there is simply no way to tell if a vehicle is supposed to have Photon or not, as no identifier is tacked on by default, and multiple specifications can match with a model. VCMod, for example, gets cleverly around this by using the model (afaik) and applying itself that way. That is not something I can support, because, as I said, you can have two different cars that base of the same model.

I would strongly suggest you always spawn cars by referencing the Vehicles list. All the information needed to spawn the car correctly is held in that list, and at the very least, have it pull the VehicleTable when someone spawns a Photon car.


***
> ⚠️ **_NOTE:_** Since [Photon Version 76.3](https://github.com/photonle/Photon/releases/tag/v76.3) this part is not needed anymore. Before that update, Photon used .VehicleTable to get the vehicle data. This was changed because [Facepunch removed setting the .VehicleTable in the sandbox gamemode](https://github.com/Facepunch/garrysmod/commit/960e0d325d557b6173cc52073cf8e01a60333dc0). **But it is still good practice to get the VehicleTable from the Vehicles list.** The Vehicle Table supports some properties, which you might look over when implementing your custom spawn code, such as [setting the collision group](https://github.com/Facepunch/garrysmod/blob/3d44e02ab1335d8927e6e07a4e7c86a7e6c353ce/garrysmod/gamemodes/sandbox/gamemode/commands.lua#L1023) or [spawning the vehicle with an offset](https://github.com/Facepunch/garrysmod/blob/3d44e02ab1335d8927e6e07a4e7c86a7e6c353ce/garrysmod/gamemodes/sandbox/gamemode/commands.lua#L1074-L1076). Latter is used by [TDMs Dodge RAM 3500](https://svn.code.sf.net/p/tdmcarssvn/code/trunk/lua/autorun/tdmcars_dodge.lua#:~:text=Offset%20=%2040). If you do not implement the offset, that vehicle is going to spawn inside the ground.

To get a vehicle from that beloved table, all you need to do is:

```lua
local _____carInfo = list.Get("Vehicles")["vehiclename"]
```

I'm just kidding about the underscores. If you have underscores in front of your variables, then go fuck yourself. There's no way around that. You're just a jackass who has never coded in a professional environment. Try pulling that shit in the .NET industry and see how fast your ass gets kicked out.

I digress.
***
> ⚠️ **_NOTE:_** This is the important part.

For Photon, I personally (and urge others) to make the appearance name the same as the index name. As long as there aren't any quotes in the name, it should index just fine. So to get the Photon vehicle info from the Vehicles list, just right-click>copy on the Sandbox menu over any Photon car, and that should work as a correct index.

So for a quick snippet of what it might look like if you don't use the Vehicles list:

```lua
local ent = ents.Create("prop_vehicle_jeep")
-- all your entity setting up goes here
if youWantThisAsAPhotonCar then
 ent.VehicleName = "photonnameyouwant"
end
ent:Spawn()
```
From there Photon should pick up on it and apply the correct modifications.