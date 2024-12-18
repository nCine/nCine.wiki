Using Lua with the nCine is simple, you just need to download the Lua version of the nCine and you're ready to write your first script.

## Contents
1. <a href="#lua_script">Your first Lua script</a>

<a name="lua_script" />

## Your first Lua script

Inside the `nCineLua` directory that you have just extracted, you will find a `bin` and a `data` directory. To test that everything works run the `ncinelua.exe` executable from the `bin` directory.

You should see some sprites and particles that you can interact with using the mouse. By default `ncinelua.exe` loads all of its data from the `data` directory, starting with the `data/scripts/script.lua` Lua script.

![nCineLua directory contents](img/nCineLua_contents.png)

You can of course change this behavior by loading a different starting script or by loading data from a different directory, but for now, let's just edit `script.lua`.

For example, with this script from the [first Lua tutorial](https://ncine.github.io/Lua_Tutorial.html#_tutorial_01_callbacks_and_mouse):

```lua
nc = ncine

function nc.on_init()
	texture_ = nc.texture.new(nc.fs.get_data_path().."textures/texture2.png")

	local resolution = nc.application.get_resolution()
	pos_ = {x = resolution.x * 0.5, y = resolution.y * 0.5}
	sprite_ = nc.sprite.new(nc.application.get_rootnode(), texture_, pos_)

	angle_ = 0
end

function nc.on_frame_start()
	angle_ = angle_ + 2 * nc.application.get_interval()

	local radius = nc.application.get_width() * 0.2
	local newpos = {x = pos_.x + radius * math.sin(angle_), y = pos_.y + radius * math.cos(angle_)}
	nc.sprite.set_position(sprite_, newpos)
end

function nc.on_shutdown()
	nc.sprite.delete(sprite_)
	nc.texture.delete(texture_)
end
```

If you now run again `ncinelua.exe`, you should see a rotating sprite at the center of the window.

![Running the first example script from the tutorial](img/LuaTutorial01_script.png)

If you want to run a different script, just open a command prompt or a shell and pass the Lua script as the first argument to `ncinelua.exe`.

You can also put a script named `script.lua` in the `bin` directory, it will be loaded instead of the one in the `data/scripts` directory.

For more information read the complete [nCine Lua Tutorial](https://ncine.github.io/Lua_Tutorial.html) and the [nCine Lua API documentation](https://ncine.github.io/docs/lua_master/).

If you are using [Visual Studio Code](Getting-Started-with-Lua-VSCode), read the linked article to learn how to setup the language server for autocomplete and type checking, and the debugger.
