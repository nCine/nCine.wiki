If you are using Visual Studio Code to develop your Lua games, don't forget to follow this guide to make your experience even better!

## Contents
1. <a href="#luals">Lua Language Server</a>
    - <a href="#luals_manual">Manual installation</a>
2. <a href="#lld">Local Lua Debugger</a>

<a name="luals" />

## Lua Language Server

The nCine comes with [LuaCATS](https://github.com/LuaCATS) definitions for the [Lua Language Server](https://luals.github.io/).

This means that the full Lua API is documented, and the IDE will help you autocomplete all functions while checking the correctness of all types passed or returned.

This will make the developing experience very similar to the level you would expect from a C++ IDE. :muscle:

First of all you need to download the _Lua_ extension.

![Lua Language Server](img/VSCode/LuaLanguageServer_Extension.png)

You will then need to open its Addon Manager by using the Command Palette (CTRL + SHIFT + P) and selecting **Lua: Open Addon Manager ...**

Find the nCine in the list and click the **Enable** button.

![Lua Addon Manager](img/VSCode/LuaAddonManager_nCine.png)

<a name="luals_manual" />

### Manual installation

In case you are using a different IDE or you cannot access the addon manager, you can still take advantage of the LuaCATS definition.

You need to download the [nCine-LuaCATS](https://github.com/nCine/nCine-LuaCATS) repository, containing the definition files.

Place it wherever you want, but copy the `.luarc.json` file (and optionally `.editorconfig`) to your workspace.

You will then need to open the file you have just copied and edit the value of the `workspace.library` field to point to the `nCine-LuaCATS` directory that you have downloaded previously.

You should now be able to enjoy the new environment provided by the language server and the definition files.

<a name="lld" />

## Local Lua Debugger

You can add a whole new level to your programming experience with the nCine by installing a Lua debugger.

The one that has been tested to work without issues is the _Local Lua Debugger_ extension.

![Local Lua Debugger](img/VSCode/LocalLuaDebugger_Extension.png)

To enable it, you need to load it in your script by adding:

```lua
local hasModule,lld = pcall(require, "lldebugger")
if hasModule then
	lld.start()
end
```

The previous snippet will try to load it but it will not fail if it is not available. This is very useful if you are running your script outside the IDE.

Now select **Run -> Start Debugging** from the menu or press F5 a first time to create a default `launch.json` file, then repeat the procedure to start a debugging session.

If the `lua` interpreter is not in your path, change the value of the `program.lua` key to the path where you have it installed.

Don't forget to help the interpreter find the nCine library by either copying it in your workspace (it's the file with the `.dll`, `.so` or `.dylib` extension, depending on your platform) or by setting the `package.cpath` string in your script accordingly, before the `require` line tries to load it.

![LLD debugging session](img/VSCode/LocalLuaDebugger_Session.png)
