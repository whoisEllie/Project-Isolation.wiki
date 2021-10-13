# SCharacter

### Overview

`SCharacter` is the foundational class for project isolation. As the name suggests, this is the class which holds all the data and functions that the player will use to interact with the world. If we imagine all of project isolation as a flow chart, the `SCharacter` class is the centre of it all, with other classes (and indeed, mechanics implemented in these classes), branching out from `SCharacter` in various directions. This is where we implement the player's inputs, and potentially pass them through to other classes, such as the weapon.

***
### Functions

* `void MoveForward(float value);` - `MoveForward` is one of unreal's default functions, included with `CharacterMovementComponent.h`. We call it to allow the player to move forward/backwards (as `value` can be both positive and negative, with a negative value being backwards movement). UE4 documentation [here](https://docs.unrealengine.com/4.26/en-US/API/Runtime/Engine/GameFramework/ADefaultPawn/MoveForward/))

* `void MoveRight(float value);` - `MoveRight` is one of unreal's default functions, included with `CharacterMovementComponent.h`. We call it to allow the player to move right/left (as `value` can be both positive and negative, with a negative value being movement to the left). UE4 documentation [here](https://docs.unrealengine.com/4.26/en-US/API/Runtime/Engine/GameFramework/ADefaultPawn/MoveRight/))

* `void LookUp(float value);` - `LookUp` is one of unreal's default functions. We call it to pass through the respective mouse axis (Y in this case) as an input with which to move a component. In Project Isolation, we move a Spring Arm Component, as Cameras don't support receiving this type of input.

* `void LookRight(float value);` - `LookRight` is one of unreal's default functions. We call it to pass through the respective mouse axis (X in this case) as an input with which to move a component. In Project Isolation, we move a Spring Arm Component, as Cameras don't support receiving this type of input.

* `void ExecCrouch();` - `ExecCrouch` is an alternative to UE4's built in `Crouch` function. Said crouch function is essentially a switch between two different capsule component heights, and as such instantly switches between a standing and a crouched state. `ExecCrouch` takes an alternative approach, where based on the player's current state, we either set the player to be crouched or standing. Following that, a chunk of code located in the `Tick` function switches a `targetHalfHeight` between the `defaultCapsuleHalfHeight` (or the half height of the player's capsule when the player is standing) and the `finalCapsuleHalfHeight` which is the half height of the capsule while the player is crouching. An `FMath::FInterpTo` function then smoothly transitions between the player's current capsule half height, and the desired value of `targetHalfHeight`.

* `void StartSprint();` - As we use two inputs for the sprinting implementation (An `IE_Pressed` and an `IE_Released`), we need to map this to two functions. `StartSprint` is called when the player presses down the chosen sprint key, and does exactly what it says on the tin, it puts the player into the sprinting state and updates any relevant variables.

* `void StopSprint();` - `StopSprint` is the opposite of `StartSprint`, and is called when the player releases the chosen sprint key. Note that it is only executed if the player stops sprinting by releasing the sprint key, not if the player crouches while they are sprinting. It does the same thing as `StartSprint`, but in reverse, putting the player into the walking state (if and only if the player is in the sprinting state at the time of execution) and updates any relevant variables.

* `void UpdateMovementSpeed();` - `UpdateMovementSpeed` exists in order to avoid cluttering functions such as `StartSprint` with numerous updates to the player's movement speed (`GetCharacterMovement()->MaxWalkSpeed`). It's called in `ExecCrouch`, `StartSprint` and `StopSprint` after they finish executing any required code, and updates the maximum movement speed based on the current movement state of the player. The movement speeds get updated based on the variables `sprintSpeed`, `walkSpeed` and `crouchMovementSpeed`, with each applying to their respective movement state.

* `void UpdateWeapon(TSubclassOf<ASWeaponBase> newWeapon);` - `UpdateWeapon` is called every time we need to give the player a weapon. This does not assign a weapon to either the primary or secondary weapon slot, rather, it puts the weapon in the player's hands. The reference to this weapon is stored in the `currentWeapon` variable. The function takes a `TSubClassOf<ASWeaponBase>` as an input. It first destroys the current weapon the player has equipped, spawns the weapon that was passed through and then attaches it to the player character's skeletal mesh. Note that weapons will always be spawned regardless of collision overlaps, so make sure that any weapons you attempt to spawn have their collision response set to `Ignore` on all channels.

* `void SwapToPrimary();` - A function that exists because I don't know how to get UE to pass arguments through when using `PlayerInputComponent->BindAction()`. All it does is call `UpdateWeapon(primaryWeapon)`

* `void SwapToSecondary();` - A function that exists because I don't know how to get UE to pass arguments through when using `PlayerInputComponent->BindAction()`. All it does is call `UpdateWeapon(secondaryWeapon)`

* `void StartFire();` - `StartFire` passes the player's input through to the `currentWeapon` function of the same name.

* `void StopFire();` - `StopFire` passes the player's input through to the `currentWeapon` function of the same name.

* `void Reload();` - `Reload` passes the player's input through to the `currentWeapon` function of the same name.

***
### Variables

* `USkeletalMeshComponent* meshComp;`

* `UCameraComponent* cameraComp;`

* `USpringArmComponent* springArmComp;`

* `TSubclassOf<ASWeaponBase> primaryWeapon;`

* `TSubclassOf<ASWeaponBase> secondaryWeapon;`

* `ASWeaponBase* currentWeapon;`

* `bool isCrouching;`

* `bool isSprinting;`

* `float finalCapsuleHalfHeight;`

* `float defaultCapsuleHalfHeight;`

* `float crouchSpeed;`

* `float sprintSpeed;`

* `float walkSpeed;`

* `float crouchMovementSpeed;`

### Uses

#WIP