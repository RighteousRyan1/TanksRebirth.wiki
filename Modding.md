# The Levels of Modding
Modding is no easy task- it may take a little bit to adjust to a codebase.

I say this because my codebase definitely isn't the best, as it *heavily* improved over the time since I started this passion project. You may see some things that are written terribly, and then you may see some things that are written with sanity in mind.

# What You Will Need
Tanks Rebirth **automatically** compiles mods for you, so you don't need an IDE per-se, but I ***highly*** recommend one as it has autocomplete and autofill. If you are looking for something in the codebase, you can just scan through an IDE as opposed to scanning through source files yourself.

Recommended IDEs:
- Visual Studio Community 2022 (2019 and older *will not* work with .NET 6.0)
- JetBrains Rider

If you don't want to use disk space on an IDE, here are some options:
- Visual Studio Code (better than something like Notepad)
- Notepad++

I personally advocate for VS Community since that's what I use every day. For that reason, I will be showing image examples through VS2022.

# Before You Start
Keep in mind that the built-in mod loader is *not* fully functional yet, and is subject to inadequacies.

If there is anything that you think needs adding, check the #suggestions channel of [my discord server](https://discord.gg/KhfzvbrrKx).

And most importantly, mods will always be stored at:

Windows: `...\Documents\My Games\Tanks Rebirth\Mods\`

A mod would be in a folder like shown.

![image](https://user-images.githubusercontent.com/60587654/184577183-7ec354d6-638c-4bc0-96f9-6ead0e8b54fb.png)

## Starting Out
Among the very first things you need to know is how the game loads mods.

When making a mod- you will need to generate a *.NET* ***console application*** from a project template.

Follow the instructions below.

![image](https://user-images.githubusercontent.com/60587654/184576444-49e30f9b-f9b9-4c55-a1ab-4b0ef9ac9a48.png)
![image](https://user-images.githubusercontent.com/60587654/184576540-ce0ce18c-b602-48a5-bcbc-5ade93581c92.png)

Name this to whatever you want- just be sure that the `.sln` name is the same as the folder.

![image](https://user-images.githubusercontent.com/60587654/184577199-14adb66d-9303-4cc3-95cf-1bdc0e9c8837.png)

**Be sure that "Place solution and project in the same directory" is checked**.

This is what you should see- given that you chose to start using the `.NET 6.0` runtime.

![image](https://user-images.githubusercontent.com/60587654/184577548-f9266659-edc1-4fe2-a231-895af7498172.png)

TODO: explain how to setup properly (method/class names, etc)

## Beginner

## Intermediate

## Advanced

## Expert