# A Quick Note
Modding is no easy task- it may take a little bit to adjust to a codebase.

I say this because my codebase definitely isn't the best, as it *heavily* improved over the time since I started this passion project. You may see some things that are written terribly, and then you may see some things that are written with sanity in mind.

# What You Will Need
Tanks Rebirth **automatically** compiles mods for you, given that you have the `.NET 8 SDK` (1.7 or higher) or the `.NET 6 SDK` (1.6.2 or lower), so you don't need an IDE per-se, but I ***highly*** recommend one as it has autocomplete and autofill. If you are looking for something in the codebase, you can just scan through an IDE as opposed to scanning through source files yourself.

Recommended IDEs:
- Visual Studio Community 2022 (2019 and older *will not* work with `.NET 6.0` or `8.0`)
- JetBrains Rider

If you don't want to use disk space on an IDE, here are some options:
- Visual Studio Code (better than something like Notepad)
- Sublime Text
- Notepad++

I personally advocate for Visual Studio Community since that's what I use every day. For that reason, I will be showing image examples through VS2022.

# Before You Start
Keep in mind that the built-in mod loader is *not* fully functional yet, and is subject to inadequacies.

If there is anything that you think needs adding, check the #suggestions channel of [my discord server](https://discord.gg/KhfzvbrrKx).

And most importantly, mods will always be stored at:

`*` = if you compile for yourself on Linux, for now

Windows: `...\Documents\My Games\Tanks Rebirth\Mods\`
MacOS*:
Linux*: `~\Documents\My Games\Tanks Rebirth\Mods\`

A mod would be in a folder like shown.

![image](https://user-images.githubusercontent.com/60587654/184577183-7ec354d6-638c-4bc0-96f9-6ead0e8b54fb.png)

## Starting Out
Among the very first things you need to know is how the game loads mods.

As of **v1.1** of this mod loader, the entry point from a mod to Tanks Rebirth my by making a class that inherits from `TanksMod`, which is located in `TanksRebirth.GameContent.ModSupport`. It provides a few properties and methods to get yourself into the game's code.

![image](https://user-images.githubusercontent.com/60587654/215614790-f2dcb3b9-1610-4ad7-b985-4756d19bffa0.png)

After installing the template, this is what should be inside of it. I included a lot of the namespaces that could be useful.

Until the in-game mod skeleton maker is available, you will need to change the name of your `.csproj` file to what you want the name of the mod to be. Be sure that the folder name is the same as the name of your mod's project.

If you are working with a stable (?), openly released version of the game (one of the [tags](https://github.com/RighteousRyan1/TanksRebirth/tags)), or self-build and choose to not change source, you can just leave the current version of the game's [DLL](https://www.techtarget.com/searchwindowsserver/definition/dynamic-link-library-DLL), as the template will always be updated with the most recent release of the game on this GitHub page.

But, if you are working with an in-development version of the game, I suggest changing this path to the current directory of your game until you decide to share it with someone. Eventually this game will require you to install it through an installer so it always goes to the same directory.

![image](https://user-images.githubusercontent.com/60587654/184726786-1ce64bf4-4e56-4327-8a5c-dfb627762018.png)

When all of that is set up, all you have left to do is to open the `.csproj` with the IDE of your choice!

Be sure consult the [documentation](https://github.com/RighteousRyan1/TanksRebirth/wiki/Documentation) if you need any pointers.

## Beginner

TODO LATER: explain the basics of programming a mod- particularly for this game

## Intermediate

## Advanced

## Expert