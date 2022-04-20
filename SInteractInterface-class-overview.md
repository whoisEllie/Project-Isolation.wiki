#SInteractInterface

### Overview

`SInteractInterface` derives from `UInterface` and is used to communicate between the player and the various intractable objects throughout the project. It implements an `Interact()` function in order to give us a ubiquitous means of communicating between various isolated actors without needing to do computationally expensive and unnecessary casts between them.

***
### Functions

* `virtual void Interact();` - An function that can be implemented by children of this interface by using an override (hence the `virtual` decleration)