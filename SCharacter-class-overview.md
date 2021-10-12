# SCharacter

### Overview

`SCharacter` is the foundational class for project isolation. As the name suggests, this is the class which holds all the data and functions that the player will use to interact with the world. If we imagine all of project isolation as a flow chart, the `SCharacter` class is the centre of it all, with other classes (and indeed, mechanics implemented in these classes), branching out from `SCharacter` in various directions. This is where we implement the player's inputs, and potentially pass them through to other classes, such as the weapon.

### Functions

* `void MoveForward(float value);` - `MoveForward` is one of unreal's default functions, included with `CharacterMovementComponent.h`. We call it to allow the player to move forward/backwards (as `value` can be both positive and negative, with a negative value being backwards movement). UE4 documentation [here](https://docs.unrealengine.com/4.26/en-US/API/Runtime/Engine/GameFramework/ADefaultPawn/MoveForward/))

* `void MoveRight(float value);`

* `void LookUp(float value);`

* `void LookRight(float value);`

* `void ExecCrouch();`

* `void StartSprint();`

* `void StopSprint();`

* `void UpdateMovementSpeed();`

* `void UpdateWeapon(TSubclassOf<ASWeaponBase> newWeapon);`

* `void SwapToPrimary();`

* `void SwapToSecondary();`

* `void StartFire();`

* `void StopFire();`

* `void Reload();`

### Variables

### Uses

#WIP