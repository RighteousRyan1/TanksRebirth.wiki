## TanksMod

IMPLEMENTS: `ILoadable`

`string Name`

The display name of this mod. Generally named the internal name, but split by PascalCase.

`string InternalName`

The internal name of this mod. This is the name of the project the mod was built in.

`void OnLoad` : `ILoadable`

This method is called when your mod is loaded. Use this method to initialize hooking, add things to your mod, load content, etc.

`void OnUnload` : `ILoadable`

This method is called when your mod is unloaded. BE SURE to remove hooking, unsubscribe events, unload assets, and everything else that may remain in memory otherwise when your mod unloads, unused memory may remain.