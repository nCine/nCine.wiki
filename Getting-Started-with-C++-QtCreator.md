Using C++ to develop your games with the nCine is pretty simple, as long as you already have an IDE that supports CMake installed on your machine.

For this guide let's suppose we are on Windows, we have Qt Creator and CMake installed, and we have already downloaded the nCine.

## Contents
1. <a href="#setup_ide">Setting up the IDE</a>
2. <a href="#compile_run">Compile and run the game</a>

<a name="setup_ide" />

## Setting up the IDE

This guide will show you how to configure and build the `ncPong` game. For this purpose let's download the [ncPong](https://github.com/nCine/ncPong) and the [ncPong-data](https://github.com/nCine/ncPong-data) repositories.

At this point, you should have a situation similar to the next screenshot, where both the nCine, the Pong game, and its data, are stored somewhere in the same directory on your system.

![nCine and ncPong](img/nCine_and_ncPong.png)

Before loading the `ncPong` project, ensure that you have configured a valid kit (a kit is a compilation environment).

Select the _Preferences_ entry in the _Edit_ menu, then select the _Kits_ section.

In my case, as I have Visual Studio 2022 installed, Qt Creator has automatically detected and configured a kit that uses the MSVC compiler and debugger.

![Preferences menu entry](img/QtCreator/Preferences_Menu.png)

![Kits section in Preferences window](img/QtCreator/Preferences_Kits.png)

We can open the `ncPong` project in multiple ways, one way is by pressing the _Open Project…_ button from _Welcome_ mode (CTRL + 1).

![Open Project button](img/QtCreator/OpenProject_Welcome.png)

One other way to perform the same action is by either pressing CTRL + O or by selecting the _Open File or Project…_ entry in the _File_ menu.

![Open Project menu](img/QtCreator/OpenProject_Menu.png)

From the file requester that will open, open the `CMakeLists.txt` file inside the `ncPong` directory.

At this point, you can switch to _Projects_ mode (CTRL + 5) to configure the project.

I have selected both a _Debug_ and a _Release_ configuration so that I can easily switch between the two later.

![Configure Project in Projects mode](img/QtCreator/Projects_ConfigureProject.png)

After pressing the _Configure Project_ button, CMake will run to configure the project.

The configuration process will fail because the project cannot find the location of the nCine directory.

![CMake configuration fail](img/QtCreator/CMake_ConfigurationFail.png)

To pass this information, we need to set up a CMake configuration variable.

From the _Build Settings_ let's switch to the _Current Configuration_ tab, then click the _Add_ button and select _Directory_ from the drop-down menu.

![Add Directory in Current Configuration](img/QtCreator/CurrentConfiguration_AddDirectory.png)

A new key and value pair will appear, both with an initial value of `<UNSET>`.
We can then write `nCine_DIR` as the _Key_, and the path to the `cmake` directory inside the nCine directory as the _Value_.

![nCine Directory in Current Configuration](img/QtCreator/CurrentConfiguration_nCineDir.png)

We are now ready to press the _Run CMake_ button and see that the configuration phase can be completed successfully.

![CMake configuration success](img/QtCreator/CMake_ConfigurationSuccess.png)

<a name="compile_run" />

## Compile and run the game

At this point, you are ready to build the project. There are multiple ways to perform this action.
You can, for example, press the _Build_ button (the one with the hammer), or you can press CTRL + B.

You should notice in the _Compilation Output_ that the compilation was completed successfully.

![Compile Output success](img/QtCreator/CompileOutput_Success.png)

By default, the project will be compiled in Debug. We can set a breakpoint in the source code and start debugging the game.

To do this, we can select the _Start Debugging of Startup Project_ entry under _Start Debugging_ in the _Debug_ menu, or press F5.

![Start Debugging of Startup Project](img/QtCreator/StartDebugging_Menu.png)

Or we can press the _Debug_ button that stays above the _Build_ one.

![Start Debugging button](img/QtCreator/StartDebugging_Button.png)

![Breakpoint Hit](img/QtCreator/Breakpoint_Hit.png)

To compile the game in Release, you just need to select a different kit from the _Kit selector_ button.

![Kit selector button](img/QtCreator/KitSelector_Button.png)

Once the kit has been selected, CMake will be invoked to reconfigure the project.
You can now build the project again to generate an executable compiled in release mode.

Now that you know how to configure and build the `ncPong` project, you can download the [ncTemplate](https://github.com/nCine/ncTemplate) and [ncTemplate-data](https://github.com/nCine/ncTemplate-data) repositories to start fresh with an empty template project.

For more information about the C++ nCine API, please read the [Doxygen documentation](https://ncine.github.io/docs/master/).
