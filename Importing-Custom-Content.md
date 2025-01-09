# Importing Content

Importing content has been made very simple with the `ImportContent<T>` method. Be aware that this method does load all raw forms of content, such as fonts, 3D models, and shaders. Font loading will be explained further down this section, then 3D models and shaders.

You can import the following types via `ImportAsset<T>`: `Texture2D`, `Model`, `Effect`

However, `Model` and `Effect` require extra steps.

## Texture Import

For importing your textures, `.png` or `.jpg` are the best files types to import. you just input a relative file path into the `ImportAsset<T>` method. For example, if your image file is in your mod's directory, just pass `"filename"`, but if you create a folder for your textures (e.g: `textures`), you will pass `"textures/filename"` into the method. - notice the lack of a file extension. The method will find the extension itself.

## Sound Import

Sounds can be imported or just directly played through the Tanks Rebirth framework.

To play a sound you want to play, you will have to create a new `OggAudio`. Tanks Rebirth only supports the OGG Vorbis format, since disk space optimization is always great. In order to import your sound, you must get the path to your mod, via your mod's `ModPath` property.

```cs
OggAudio ExampleAudio = new OggAudio(Path.Combine(ModPath, "example_sound.ogg"));
```

Folders can be prepended, as always.

To play your sounds, we would just call `ExampleAudio.Play();`.

## Font Import

To import your own fonts into the game, you must follow these steps:

1) Initialize your own `FontSystem` via `FontStashSharp`
2) Register your font's data to the `FontSystem` via `FontSystem.AddFont`.
    - Use `File.ReadAllBytes` on your font's directory as the parameter for `AddFont`
3) Declare a `SpriteFontBase` for your font to use for in-game rendering.
4) Assign `FontSystem.GetFont` to your declared `SpriteFontBase`.
    - The parameter for `GetFont` is the size of your font.
5) You can render this font by using `TankGame.SpriteRenderer.DrawString`

## Shader/Model Import

For your own shaders and 3D models- you will need to compile them yourself. To do so, the easiest way is to use SuperAndyHero's [EasyXNB](https://github.com/SuperAndyHero/EasyXnb/releases/tag/2.5). This program compiles your own HLSL `.fx` files/`.fbx` model files into Tanks Rebirth's supported shader/model format.

Once you have access to your compiled shader/model, you just input the file path WITHOUT the extension into `ImportAsset<T>`, using either `Effect` for shaders and `Model` for 3D models for the generic parameter, `T`.