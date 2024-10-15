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

## Beginning Modding

This modding API is quite trivial at its core- all it requires is you downloading the [template](https://github.com/user-attachments/files/17367251/TemplateMod.zip). This template contains the binaries for the most recent version of the game, version [1.7.1](https://github.com/RighteousRyan1/TanksRebirth/releases/tag/1.7.1-alpha).

Interacting with this game involves the modder taking advantage of [events](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/). The template comes with a brief description commented in the method bodies of what you can do.

To start off, we can modify events that happen into the game by subscribing our own methods to them. For example, we can hook into `Tank.OnDamage`, as said in the comments of the `OnLoad` method.

![image](https://github.com/user-attachments/assets/94d109d6-bff2-49c2-87a4-ea4c644eee35)

Assuming you are using an IDE, pressing tab after entering `+=` will automatically declare a new method under the current one.

Delete the statement that throws a new exception. We don't want our mod to crash the game!

We can see there are 3 parameters here, `victim`, `destroy`, and `context`. In any of the game's events, the by-value parameters, such as integer types, floating point types, and booleans (which, under the hood, are also integer types to an extent) are read-only. Trying to change them will result in no difference to the code the game itself runs.

So, with our method here, `victim` is the tank that was hit by a flying bullet/shell. We can modify the parameters of this tank by typing `victim.` and seeing what intellisense tells us.

![image](https://github.com/user-attachments/assets/e3887bba-3266-4836-8276-d3a3b220b68b)

Here is the beginning of our list of members, properties, and methods included within the `Tank` class. 

Since generally, a tank is destroyed when it's damaged, changing a property will essentially be useless. So, we can call a method that exists within the `Tank` class, `LayMine()`.

![image](https://github.com/user-attachments/assets/dccb5c89-e327-42ef-bf36-e4ca63472d76)

Do note that this method will only place a mine if the tank itself is allowed to place mines and has more mines to spare.

When the mod unloads via your mod's `OnUnload` method, you will have to un-subsubscribe your events via the following syntax:

![image](https://github.com/user-attachments/assets/09b404fa-31d5-42c9-8109-079b9663c177)

The game does not automatically un-hook events, so the moodder must do it themselves.

## Importing Content

Importing content has been made very simple with the `ImportContent<T>` method. Be aware that this method does load all raw forms of content, such as fonts, 3D models, and shaders. Font loading will be explained further down this section, then 3D models and shaders.

You can import the following types via `ImportAsset<T>`: `Texture2D`, `Model`, `Effect`

However, `Model` and `Effect` require extra steps.

### Texture Import

For importing your textures, `.png` or `.jpg` are the best files types to import. you just input a relative file path into the `ImportAsset<T>` method. For example, if your image file is in your mod's directory, just pass `"filename"`, but if you create a folder for your textures (e.g: `textures`), you will pass `textures/filename` into the method. - notice the lack of a file extension. The method will find the extension itself.

### Sound Import

Sounds can be imported or just directly played through the Tanks Rebirth framework.

To play a sound you want to play, you will have to create a new `OggAudio`. Tanks Rebirth only supports the OGG Vorbis format, since disk space optimization is always great. In order to import your sound, you must get the path to your mod, via `Path.Combine(ModLoader.ModsPath, nameof(YourModClass), "yourFileName.ogg");`

`yourFileName.ogg` can have the file prepended, such as `sounds/yourFileName.ogg`, or just add `sounds` as a string parameter before `yourFileName.ogg`.

```cs
OggAudio ExampleAudio = new OggAudio(Path.Combine(ModLoader.ModsPath, nameof(ExampleMod), "example_sound.ogg"));
```

To play your sounds, we would just call `ExampleAudio.Play();`.

### Font Import

To import your own fonts into the game, you must follow these steps:

1) Initialize your own `FontSystem` via `FontStashSharp`
2) Register your font's data to the `FontSystem` via `FontSystem.AddFont`.
    - Use `File.ReadAllBytes` on your font's directory as the parameter for `AddFont`
3) Declare a `SpriteFontBase` for your font to use for in-game rendering.
4) Assign `FontSystem.GetFont` to your declared `SpriteFontBase`.
    - The parameter for `GetFont` is the size of your font.
5) You can render this font by using `TankGame.SpriteRenderer.DrawString`

### Shader/Model Import

For your own shaders and 3D models- you will need to compile them yourself. To do so, the easiest way is to use SuperAndyHero's [EasyXNB](https://github.com/SuperAndyHero/EasyXnb/releases/tag/2.5). This program compiles your own HLSL `.fx` files/`.fbx` model files into Tanks Rebirth's supported shader/model format.

Once you have access to your compiled shader/model, you just input the file path WITHOUT the extension into `ImportAsset<T>`, using either `Effect` for shaders and `Model` for 3D models for the generic parameter, `T`.

## Making Custom Tanks

Making your own tank is also made very simple with the Tanks Rebirth modding API.

To make your own tank, make a new class, and have it extend from `ModTank`, like so:

![image](https://github.com/user-attachments/assets/898ea208-5494-432c-b02f-416c071dd140)

From here, we can override given methods, such as when the tank fires, lays a mine, or is spawned.

For any tank, the modder will want to define properties of the tank when it is spawned, so we will override `PostApplyDefaults`. Your file should look something like this:

![image](https://github.com/user-attachments/assets/775e19d3-8405-470c-bf8c-df5236bae776)

From here, we can change the properties of the AI tank via the parameter `tank`. Here is the code that goes into the overridden method, which creates a tank identical to the Ash tank.

```cs
tank.AiParams.MeanderAngle = MathHelper.ToRadians(30);
tank.AiParams.MeanderFrequency = 15;
tank.AiParams.TurretMeanderFrequency = 40;
tank.AiParams.TurretSpeed = 0.01f;
tank.AiParams.AimOffset = MathHelper.ToRadians(40);

tank.AiParams.Inaccuracy = 0.9f;

tank.AiParams.PursuitLevel = 0.4f;
tank.AiParams.PursuitFrequency = 300;

tank.AiParams.ProjectileWarinessRadius_PlayerShot = 40;
tank.AiParams.ProjectileWarinessRadius_AIShot = 70;
tank.AiParams.MineWarinessRadius_PlayerLaid = 40;
tank.AiParams.MineWarinessRadius_AILaid = 70;

tank.Properties.TurningSpeed = 0.08f;
tank.Properties.MaximalTurn = MathHelper.ToRadians(10);

tank.Properties.ShootStun = 3;
tank.Properties.ShellCooldown = 180;
tank.Properties.ShellLimit = 1;
tank.Properties.ShellSpeed = 3f;
tank.Properties.ShellType = ShellID.Standard;
tank.Properties.RicochetCount = 1;

tank.Properties.Invisible = false;
tank.Properties.Stationary = false;

tank.Properties.TreadPitch = 0.085f;
tank.Properties.MaxSpeed = 1.2f;

tank.Properties.MineCooldown = 0;
tank.Properties.MineLimit = 0;
tank.Properties.MineStun = 0;

tank.AiParams.BlockWarinessDistance = 25;
```

The description for each of these parameters are documented via the XML file given in the `projrefs` folder. Assuming you're in an IDE, you can hover over the properties and they will have a brief description for each.

Before our tank is finalized and ready to be deployed into combat, we must override the properties `Songs`, `Name`, `HasSong`, and `Texture`, so that our file now looks like this:

![image](https://github.com/user-attachments/assets/64d72ce7-be92-4c62-aeee-98c310ebae9f)

The name of the tank is a `LocalizedString`, which means you can have a different translation for each of the game's languages.

To assign a name for English, do the following:

![image](https://github.com/user-attachments/assets/7ab73646-09c9-4959-afbe-c3cdfc3eeceb)

If you wish to have more languages, you can do this:

![image](https://github.com/user-attachments/assets/5910b186-e974-4ffa-9ba9-d86505324ad3)

For each translation, you add a comma after the string representing each language, and add another dictionary entry, which follows this format:

```cs
[LangCode] = "Localized Name",
[LangCode2] = "Localized Name 2",
/* ... and so forth. */
```

`Songs` is for how many 'layers' of songs exist for this tank. For example, the green tank has 4 'layers' of songs. Layer 1 for when a green tank is present with no company, layer 2 for when a green tank has one other tank for company, and so on until 4 tanks are achieved on screen, including at least one green tank. Be sure to have a `Music` folder within your mod, and read the instructions to the `Songs` property carefully from within the IDE.

If you don't have music at the moment, the game automatically assumes you don't. `HasSong` defaults to false, meaning that no music will be played or loaded for your tank upon the loading of the mod.

If you want music to be loaded, change this parameter to true.

```cs
public override bool HasSong => true;
```

The `Texture` property already loads from your mod's directory, so all you need is a texture file within your mod's source files, and put the relative path to that texture (without the extension), and it will be automatically applied to your tank in-game.

All overridable methods can be used and are explained via your IDE.

### Non-essential Overridable Properties

`AssociatedColor` -> Used to give a color to a tank. Used in the campaign success/failure UI, the "Hit!" color effect when your tank destroys something, etc.

## Changing Vanilla Behavior

// TODO