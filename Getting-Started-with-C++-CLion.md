Using C++ to develop your games with the nCine is pretty simple, as long as you already have an IDE that supports CMake installed on your machine.

For this guide, let's suppose we are on Linux, we have CLion installed (the non-Commercial version works just fine), and we have already downloaded the nCine.

## Contents
1. <a href="#setup_ide">Setting up the IDE</a>
2. <a href="#compile_run">Compile and run the game</a>

<a name="setup_ide" />

## Setting up the IDE

This guide will show you how to configure and build the `ncPong` game. For this purpose, let's download the [ncPong](https://github.com/nCine/ncPong) and the [ncPong-data](https://github.com/nCine/ncPong-data) repositories.

At this point, you should have a situation similar to the screenshot below, where both the nCine, the Pong game, and its data are stored somewhere in the same directory on your system.

If you want to use the GCC MinGW toolchain included with CLion, you should download the nCine from the corresponding [branch](https://github.com/nCine/nCine-artifacts/tree/nCine-master-mingw64-gcc) (as shown in the screenshot). If you have Visual Studio 2022 installed, you can use its toolchain with CLion and download the nCine from the [VS2022](https://github.com/nCine/nCine-artifacts/tree/nCine-master-windows-vs2022) branch.

![nCine and ncPong](img/CLion/nCine_and_ncPong.png)

You can now open the CLion IDE, press the _Open_ button in the _Welcome to CLion_ area of the main window, and navigate to the `ncPong` directory.

![Welcome to CLion](img/CLion/Welcome_CLion.png)

After selecting the `ncPong` directory, a new window will open, asking you to trust and open the project. You can safely press the _Trust Project_ button to proceed.

![Trust and Open the Project](img/CLion/Trust_Open_Project.png)

You will now be greeted by the _Open Project_Wizard_. In its first section, the _Toolchains_ tab, you can select which toolchain to use to compile the program. You can see both MinGW and Visual Studio in the screenshot, but you might not have the latter if the Microsoft IDE and compiler are not installed.

By selecting a toolchain, CLion will start looking for a compiler and a debugger. You can leave the default settings and press the _Next_ button.

![Open Project Wizard > Toolchains](img/CLion/Open_Project_Wizard_Toolchains.png)

You should now see the second section of the wizard, the CMake tab. Here it is very important that you set the correct `nCine_DIR` variable in the _CMake options_ text field. If you are using the MinGW toolchain and downloaded the corresponding version of the nCine, set this variable to `path/to/nCine/lib/cmake/nCine`. In my case, I could have written `-D nCine_DIR=C:\Users\encelo\Desktop\nCine_C++\nCine-2025.04.r498-889d3ff-MinGW-GCC\lib\cmake\nCine`.

If instead you decided to use the Visual Studio toolchain, you should set the variable to `path/to/nCine/cmake`. In both cases, the variable points to a directory containing the `nCineConfig*.cmake` files.

![Open Project Wizard > CMake](img/CLion/Open_Project_Wizard_CMake.png)

<a name="compile_run" />

You should now be ready to build the game. On the top right part of the IDE window, there is a set of buttons dedicated to some basic tasks. In the screenshot below, you can see that I am hovering over the build button, which is just on the left of the run and debug buttons.

![Build Project](img/CLion/Build_Project.png)

By pressing the build button, the build process for the game should start and complete successfully.

![Build Messages](img/CLion/Build_Messages.png)

Before being able to run the game, you need to change its working directory to the one containing the nCine and its dependency libraries, usually at `path/to/nCine/bin`. To do this, you should first edit the `ncPong` run/debug configuration by finding the entry in the three-dots menu beside the green debug button.

![Edit Configuration](img/CLion/Edit_Configuration.png)

In the _Run/Debug Configurations_ window that just opened, write the nCine libraries directory in the _Working directory_ text field and confirm the changes by pressing the _OK_ button.

![Run/Debug Configurations](img/CLion/Run_Debug_Configurations.png)

You can now put a breakpoint somewhere in the `pong.cpp` source code and debug the game by pressing the green debug button after the build and run buttons.

![Debug Project](img/CLion/Debug_Project.png)

![Breakpoint Hit](img/CLion/Breakpoint_Hit.png)

Now that you know how to configure and build the `ncPong` project, you can download the [ncTemplate](https://github.com/nCine/ncTemplate) and [ncTemplate-data](https://github.com/nCine/ncTemplate-data) repositories to start fresh with an empty template project.

For more information about the C++ nCine API, please read the [Doxygen documentation](https://ncine.github.io/docs/master/).
