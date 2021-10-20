# SWeaponBase

### Overview

`SWeaponBase` is, as the name suggests, the base weapon class in Project Isolation. It's intended to be used as a platform to build custom weapons off of, featuring a ton of customisable parameters. It's built for modularity and flexibility, and should hold up for all kinds of weapons, from snipers to shotguns and flintlocks to blasters. 

***
### Functions

* `void StartFire();` - In order to allow for the possibility of automatic fire, we employ a start/stop system for firing, rather than passing a click directly into a fire function. `StartFire` spawns a timer which, if `bAutomaticFire` is set to `true`, will loop infinitely with a timer length of `rateOfFire`. If you're building a non-automatic weapon and have `bAutomaticFire` set to `false`, the timer will not loop. In Unreal we can specify 2 values for timers - the delay between executions and an initial delay. In the case of `StartFire`, our initial delay is always 0 so gunshots are always fired instantly when the player clicks.

* `void StopFire();` - `StopFire` is intrinsically linked to `StartFire`. It clears the timer that we set whenever `StartFire` is called, meaning that the gun stops looping its fire function and hence stops firing.

* `void Fire();` - `Fire` is where we actually handle all the firing logic. It's called from the timer in `StartFire` at intervals of the `rateOfFire` variable. `Fire` handles a lot of things, so let's go through them one-by-one.
    * Checking if we can fire - The first important element of our `Fire` function is of course making sure that we can actually fire. This is also the first instance of something that will be rather common in the whole `SWeaponBase` class - casting to `SCharacterController`. `SCharacterController` stores a lot of data for our weapon, as you'll see if you take a look through the code and look for the telltale `CharacterController->` pointers as we access data within this class. We don't store this data within `SWeaponBase`, as logical as it may seem, because every time the player swaps weapons, their previously equipped weapon is destroyed, and the next time we spawn it all its variables are returned to their defaults. Say we have a default value of 7 rounds of ammunition loaded into the gun. Having this value stored within `SWeaponBase` would mean that rather than reloading, the player would simply be able to switch weapons, then switch back to our original weapon and have 7 rounds loaded again. Similarly, Project Isolation features weapon health. We don't want the player to be able to reset the weapon's health value simply by switching weapons. We don't store data within `SCharacter` in order to prevent clutter in this class. More details on this can be found in the SCharacterController class overview. With the role of `CharacterController` summarised, let's actually get to the point 😛 . The first part of `Fire` is casting to `CharacterController` so we have a local reference, and then we check to see if the player can fire, is not reloading, and if there is ammunition in the clip (`weaponParameters.clipSize`).
    * Now that we know that we _can_ fire, we can set up the parameters we need to successfully execute the function. This takes the form of vector calculations. We start with 3 variables - `traceStart`, `traceStartRotation` and `lengthMultiplier`, where `traceStart` and `traceStartRotation` are derived from the `meshComp` socket of name `muzzleSocketName`. We then calculate the vector direction of the muzzle, derived from `traceStartRotation`, and essentially 'move it forward' by distance `lengthMultiplier`. This leaves us with a start point (`traceStart`) and an end point (`traceEnd`) between which to draw our line trace. This is also where we subtract one from our weapon's loaded ammunition.
    * Finally, we can actually fire the shot. We do this using a line trace, executed with unreal's `LineTraceSingleByChannel()` function. We call this within the condition of the if statement as there's no point in executing all the following code (such as applying damage) 
 
* `void Reload();` - `Reload` is not as explicit as it might first appear. This is not the function where we actually update the weapon's ammunition. This is down to our weapon animations - we want these to play _before_ we actually update the ammunition in the weapon, so that if the player switches weapons during a reload (it's best not to restrict this, so players can switch weapons when they need to) their weapon isn't reloaded. Essentially, we don't want the player to be able to press reload, have the ammunition updated, and _then_ play the reload animation, as this lets the players press reload, and then potentially swap weapons without waiting for the animation to finish, but still ending up with a reloaded weapon. We combat this with `UpdateAmmo`, which is called after we check if we are not reloading, if a reloading montage exists, and if there is any point in reloading (player's ammo isn't full). After that, we play an animation, set a timer based on its length, and call `UpdateAmmo`.

* `void UpdateAmmo();` - `UpdateAmmo` is a, conceptually at least, very simple function. Called after the animation we play in `Reload` finishes, `UpdateAmmo`, well, updates the ammunition values within `SCharacterController`, and hence, within the weapon itself (which accesses those values). This gains complexity when we introduce the ability for guns to have chambered rounds or not - If they do, we raise the maximum amount of bullets in the gun to 1 more than the regular value, but the amount the player can reload in one go is still just the regular value, meaning reloading from empty won't allow the player to load the whole clip plus a shot in the chamber, as it would in real life.

* `void EnableFire();` - `EnableFire` is a small function we can call to after reloading finishes to enable the player's ability to fire again.

***
### Variables

* `bool bCanFire;` - The variable we use to keep track of whether the player can fire or not, this *must* be true for `Fire` to execute.

* `bool bAutomaticFire;` - `bAutomaticFire` determines whether the weapon will be automatic, or use a semi-auto/not-auto (what's the proper name for that?) system. If it's true, the timer we set in `StartFire` will be set to looping. Set in Blueprints.

* `bool bIsReloading;` - A simple variable to keep track of whether the weapon is currently in its reloading state or not.

* `float rateOfFire;` - `rateOfFire` determines the time between shots on an automatic weapon (i.e. when `bAutomaticFire` is set to true). Set in Blueprints.

* `bool bCanBeChambered;` - `bCanBeChambered` determines the functionality of the `Reload` function. If a weapon can be chambered, it allows it to hold one bullet more than its magazine capacity (simulating a bullet being in the chamber). In the case of a chambered weapon (`bCanBeChambered` is true), the player will reload to a full clip if the weapon is empty, and will reload to a full clip + 1 if there is at least 1 bullet still in the weapon. If this is turned off, then the weapon reloads 'normally', i.e. has a maximum clip size, and each reload will fill that up as much as possible with the remaining ammunition.

* `FName weaponAttachmentSocketName;` - A necessary variable, this determines which socket on the `meshComp` found in your `SCharacter` blueprint the weapon will attack to. Set in Blueprints.

* `FName muzzleSocketName;` - The name of the socket located at the muzzle, this is used for muzzle flash particle effects and the spawning of the line trace. Make sure this is oriented correctly, otherwise the line trace will spawn facing up/down and the weapon will not be usable. Can be debugged with `bShowDebug`

* `FVector traceStart;`

* `FRotator traceStartRotation;`

* `FVector traceDirection;`

* `FVector traceEnd;`

* `float lengthMultiplier;`

* `FCollisionQueryParams queryParams;`

* `FHitResult hit;`

* `float baseDamage;`

* `float headshotMultiplier;`

* `float finalDamage;`

* `TSubclassOf<UDamageType> damageType;`

* `UPhysicalMaterial* normalDamageSurface;`

* `UPhysicalMaterial* headshotDamageSurface;`

* `UPhysicalMaterial* groundSurface;`

* `UPhysicalMaterial* rockSurface;`

* `UNiagaraSystem* enemyHitEffect;`

* `UNiagaraSystem* groundHitEffect;`

* `UNiagaraSystem* rockHitEffect;`

* `UNiagaraSystem* defaultHitEffect;`

* `float animTime;`

* `bool bWaitForAnim;`

* `UAnimMontage* fireMontage;`

* `UAnimMontage* reloadMontage;`

* `UAnimMontage* emptyReloadMontage;`

* `float weaponDegredationRate;`

* `FTimerHandle shotDelay;`

* `FTimerHandle animationWaitDelay;`

* `FTimerHandle reloadingDelay;`


***
### Uses

# WIP