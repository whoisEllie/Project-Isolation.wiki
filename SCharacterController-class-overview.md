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
    * A map is a data type which arranges values according to a 'key', which can be any other data type. In this case, we use the `AmmoType` enumerator as a key, which you can see specified in our definition of `TMap`. We use TEnumAsByte to pass through the individual elements of our enumerator. The other part, the value associated with our key is passed through as `int32` - so an integer. This gives us 4 (by default, as there are 4 values in `AmmoType`) 'slots', which each hold an integer value. This lets us access our ammunition values by simply passing through an enumerator value, such as the one found in `ammoType`. 

***
### Uses

`SCharacterController` is truthfully a class that isn't necessary, at least in theory. The values within it could be placed in either `SCharacter` or into any other persistent class that lives for the duration of a session or level. All that's necessary is that it lives for that duration. It's placed in `SCharacterController` as a Character class will always have a Character Controller, so we're utilising an already existing class. It's not in `SCharacter` in order to keep that class relatively clean, and only used for actions and variables that are relevant to `SCharacter` itself. 