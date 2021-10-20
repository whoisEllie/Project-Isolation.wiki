# SCharacterController

### Overview

SCharacterController, while it doesn't contain a lot of code, is both highly scalable and relatively important in the context of the game. It stores all weapon information that needs to persist after a weapon is destroyed (either in the case that it's swapped for another weapon or dropped)

***
### Variables

* `enum AmmoType;` - An enumerator holding all of the possible ammunition types in the game. This is set here as a static variable, and includes Pistol Ammo, Rifle Ammo, Shotgun Ammo and Special Ammo. 

* `int clipCapacity;` - The maximum amount of bullets that can be stored in the gun's magazine. Set in Blueprint.

* `int clipSize;` - The current amount of ammunition that the player has in the clip. 

* `TEnumAsByte<AmmoType> ammoType;` - The ammo type being used by the weapon. Set in Blueprint.

* `float weaponHealth;` - The health of the current weapon, out of 100.0.

* `TArray<FsingleWeaponParams> weaponParameters;` - An array of the above values, starting from `clipCapacity` and ending with `weaponHealth`

* `TMap<TEnumAsByte<AmmoType>, int32> ammoMap;` - A map based on the values of the enumerator defined by `AmmoType`.

***
### Uses