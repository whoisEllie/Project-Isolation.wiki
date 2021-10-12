## Blueprint Quick Start Guide

Welcome to the Blueprint Quick Start Guide! If you're trying to use Project Isolation assets in a project created as BP Only, or are unfamiliar with C++, but wish to use the C++ assets from this repo, fear not! All of Project Isolation is designed with Blueprint interfacing in mind - all the values you'd ever need to tweak are exposed and editable in Blueprint classes.

To get started with Project Isolation you'll need the following:
* A recent release of Unreal Engine 4 (the project is built on 4.27 - it may work with other versions but I'd recommend sticking to 4.27, just to be sure)
* An IDE for use with C++ (don't worry, you don't need to write any code!). I recommend Rider for UE4 if you're using Mac or PC on x86, and VSCode for the time being on an apple silicon Mac
* A C++ project in UE4 (If you created your project as BP Only, don't worry! It's possible to [switch over to a C++ project](https://allarsblog.com/2015/11/05/converting-bp-project-to-cpp/))
* git installed on your computer (not strictly necessary, only if you want easier version control)

The first thing you'll want to do is to create a project if you haven't already. Make sure to do this with the C++ starter project (hence, the requirement for an IDE). This will create a `/Source/MyGameName` folder in your `MyGameName/` folder (so the path would be `MyGameName/Source/MyGameName`. Inside this directory, you may see 2 folders: `Private` and `Public`. These correspond to the folders backed up in this repository, and they include the header and C++ files for the provided classes. If the folders exist and have files in them (i.e. you've already created C++ classes and sorted them into these 2 folders), you can move the .h and .cpp folders into their respective folders. If the folders don't exist (or are empty, if so you can delete them), then you can just drag and drop the `Private` and `Public` folders into `Source/YourGameName` and boom! That's all the C++ that you need to deal with :)



### WIP