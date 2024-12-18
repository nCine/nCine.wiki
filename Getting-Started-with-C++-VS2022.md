Using C++ to develop your games with the nCine is pretty simple, as long as you already have an IDE that supports CMake installed on your machine.

For this guide let's suppose we are on Windows, we have Visual Studio 2022 installed (the Community version works just fine), and we have already downloaded the nCine.

## Contents
1. <a href="#setup_ide">Setting up the IDE</a>
2. <a href="#compile_run">Compile and run the game</a>

<a name="setup_ide" />

## Setting up the IDE

This guide will show you how to configure and build the `ncPong` game. For this purpose let's download the [ncPong](https://github.com/nCine/ncPong) and the [ncPong-data](https://github.com/nCine/ncPong-data) repositories.

At this point, you should have a situation similar to the next screenshot, where both the nCine, the Pong game, and its data, are stored somewhere in the same directory on your system.

![nCine and ncPong](img/nCine_and_ncPong.png)

Now it's time to open Visual Studio, select the _Open a local folder_ option, and navigate to the `ncPong` directory.

![Open Visual Studio 2022](img/VS2022/Open_VisualStudio2022.png)

The first thing that you will notice is that Visual Studio recognized `ncPong` being a CMake project, but that the CMake generation failed.

![CMake Generation Failed](img/VS2022/CMake_Generation_Failed.png)

This is completely expected and very easy to fix, we just need to provide to `ncPong` the path to the `nCine` directory that we have just extracted.

For this operation we need to access the _CMake Settings_, either from the _Project_ menu (1) or from the _Open CMake Settings editor_ link in the _Cmake Overview Pages_ tab (2) that will open automatically the first time you open the CMake project.

![CMake Settings in the Project menu](img/VS2022/CMake_Settings.png)

![CMake Settings editor in the Overview Pages](img/VS2022/CMake_Settings_editor.png)

The CMake Settings editor is an interface that allows you to easily apply modifications to the `CMakeSettings.json` file that Visual Studio uses to configure CMake.

To specify the directory where nCine resides, you need to set the `nCine_DIR` variable by specifying it as a command argument when running CMake. To be more precise, you need to set the variable to the `cmake` directory inside the `nCine` one.

![CMake Command argument](img/VS2022/CMake_command_arguments.png)

When you are done with the change you can save it by pressing `CTRL + s` or by selecting _Save CMakeSettings.json_ from the _File_ menu.

![Save CMakeSettings.json](img/VS2022/Save_CMakeSettings.png)

At this point, CMake should automatically restart and generate the project.

<a name="compile_run" />

## Compile and run the game

Press `F7` or select _Build All_ from the _Build_ menu to compile the ncPong game.

![Build All succedeed](img/VS2022/BuildAll_succeeded.png)

By default, the project will be compiled in Debug, so that we can set breakpoints and debug it by pressing `F5` or by selecting _Start Debugging_ from the _Debug_ menu.

![Breakpoint Hit](img/VS2022/Breakpoint_Hit.png)

To compile the game in Release you can add a new configuration in the CMake Settings editor. First press the green plus sign in the _Configurations_ list, then select the _x86_64-Release_ option from the window that will open.

![CMake Configurations](img/VS2022/CMake_Configurations.png)

![Select a new CMake configuration](img/VS2022/Select_new_configuration.png)

Now that you know how to configure and build the `ncPong` project, you can download the [ncTemplate](https://github.com/nCine/ncTemplate) and [ncTemplate-data](https://github.com/nCine/ncTemplate-data) repositories to start fresh with an empty template project.

For more information about the C++ nCine API, please read the [Doxygen documentation](https://ncine.github.io/docs/master/).
