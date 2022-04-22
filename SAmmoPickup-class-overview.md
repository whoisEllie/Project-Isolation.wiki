# SAmmoPickup

### Overview

`SAmmoPickup` provides a single, integrated class which handles updating the ammunition for the player character. It's designed to be very plug-and-play, and only requires setting up a single map of structs - the top-level map is driven by `EAmmoType` from [`SCharacterController`](https://github.com/whoisEllie/isolation-game/wiki/SCharacterController-class-overview), and the internal map is driven by the local enum `EAmmoAmount`

***
### Variables

* `FAmmoTypeData` - The struct that details the data for each type of ammunition, which includes the meshes for full/empty states and the amount of ammunition each state should award the player with.

* `MeshComp` - The sole mesh component in this class, we swap it out throughout the implementation using `SetStaticMesh()`.

* `AmmoData` - The main map which stores all the data required for this class to function, mapping [`EAmmoType`](https://github.com/whoisEllie/isolation-game/wiki/SCharacterController-class-overview) onto `FAmmoTypeData`

* `AmmoAmount` - The local enum implementation of `EAmmoAmount` which allows us to specify the amount of ammo to spawn

* `AmmoType` - The local implementation of [`EAmmoType`](https://github.com/whoisEllie/isolation-game/wiki/SCharacterController-class-overview), which allows us to specify the type of ammunition to spawn

* `bIsEmpty` - A simple variable keeping track of whether the pickup is empty of ammunition (and hence, whether the player can interact with it)

* `bDrawDebug` - Whether we should draw debug strings on pickup

* `PickupSFX` - The sound effect to play when ammunition is picked up

***
### Functions

* `virtual void Interact() override;` - An override for the `Interact()` function found within [`SInteractInterface`](https://github.com/whoisEllie/isolation-game/wiki/SInteractInterface-class-overview). Within it we implement all the pickup logic required for this class.

* `virtual void OnConstruction(const FTransform& Transform) override;` - An override for the construction script. This is called every time a variable is changed, the asset is moved, etc., and allows you to preview the asset in the editor.

* `void SetEmptyMesh();` - A simple function that updates the mesh to it's empty variant and `bIsEmpty` to `true`

***
### Uses

`SAmmoPickup` is a one-stop shop for any type of ammunition pickups. It handles visualisation in the editor through the use of construction script and integrates with [`EAmmoType`](https://github.com/whoisEllie/isolation-game/wiki/SCharacterController-class-overview) in order to stay up to date with other changes in game design and function. All you need in order to use it is to fill out the map of models and variables that's editable when creating a child actor class in engine. After that, you can edit `AmmoAmmount` and `AmmoType` in the editor and see the actor update in realtime, as seen below:

![Hnet-image](https://user-images.githubusercontent.com/37041249/164740158-31dc8814-086e-4c42-81bf-2f1cc7b22d2c.gif)
