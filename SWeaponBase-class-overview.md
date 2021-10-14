# SWeaponBase

### Overview

`SWeaponBase` is, as the name suggests, the base weapon class in Project Isolation. It's intended to be used as a platform to build custom weapons off of, featuring a ton of customisable parameters. It's built for modularity and flexibility, and should hold up for all kinds of weapons, from snipers to shotguns and flintlocks to blasters. 

***
### Functions

* `void StartFire();` - In order to allow for the possibility of automatic fire, we employ a start/stop system for firing, rather than passing a click directly into a fire function. `StartFire` spawns a timer which, if `bAutomaticFire` is set to `true`, will loop infinitely with a timer length of `rateOfFire`. If you're building a non-automatic weapon and have `bAutomaticFire` set to `false`, the timer will not loop. In Unreal we can specify 2 values for timers - the delay between executions and an initial delay. In the case of `StartFire`, our initial delay is always 0 so gunshots are always fired instantly when the player clicks.

* `void StopFire();` - `StopFire` is intrinsically linked to `StartFire`. It clears the timer that we set whenever `StartFire` is called, meaning that the gun stops looping its fire function and hence stops firing.

* `void Fire();` - `Fire` is where we actually handle all the firing logic. It's called from the timer in `StartFire` at intervals of the `rateOfFire` variable. `Fire` handles a lot of things, so let's go through them one-by-one.
    * Checking if we can fire - The first important element of our `Fire` function is of course making sure that we can actually fire. This is also the first instance of something that will be rather common in the whole `SWeaponBase` class - casting to `SCharacterController`. 

* `void Reload();`

* `void UpdateAmmo();`

* `void EnableFire();`

***
### Variables

***
### Uses

# WIP