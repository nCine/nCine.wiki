Using C++ to develop your games with the nCine is pretty simple, as long as you already have an IDE that supports CMake installed on your machine.

For this guide let's suppose we are on Windows, we have Visual Studio Code and CMake installed, and we have already downloaded the nCine.

## Contents
1. <a href="#setup_ide">Setting up the IDE</a>
2. <a href="#compile_run">Compile and run the game</a>

<a name="setup_ide" />

## Setting up the IDE

This guide will show you how to configure and build the `ncPong` game. For this purpose let's download the [ncPong](https://github.com/nCine/ncPong) and the [ncPong-data](https://github.com/nCine/ncPong-data) repositories.

At this point, you should have a situation similar to the next screenshot, where both the nCine, the Pong game, and its data, are stored somewhere in the same directory on your system.

![nCine and ncPong](img/nCine_and_ncPong.png)

To use VS Code with C++ we need to first install the _C/C++ Extension Pack from_ the Extension Marketplace.

![C/C++ Extension Pack](img/VSCode/C++_ExtensionPack.png)

It will install a set of extensions needed to work with C++ and CMake.

![C++ Extensions](img/VSCode/C++_Extensions.png)

We can select the Explorer from the Activity Bar (Ctrl + Shift + E), click the _Open Folder_ button, and select the `ncPong` directory.

![Open Folder button](img/VSCode/OpenFolder_Button.png)

The same can be achieved with the _Open Folder…_ entry in the _File_ menu.

![Open Folder menu](img/VSCode/OpenFolder_Menu.png)

A new window requester will open now with the option to trust the authors of the files in the `ncPong` folder.
For the CMake support extensions to work you need the grant the permission by clicking the "_Yes, I trust the authors_" button.

![Trust the authors](img/VSCode/TrustAuthors.png)

At this point, the CMake Tools extension will pop up a bunch of notifications in the bottom right corner of the screen about setting a compiler and configuring the `ncPong` project.
We can ignore or decline the actions suggested by those notifications and proceed manually.

![CMake Tools notifications](img/VSCode/CMakeTools_Notifications.png)

You will notice a specific CMake button at the bottom of the Activity bar, select it and then click the small gear button to access the settings of the CMake Tools extension.

![CMake Tools settings button](img/VSCode/CMakeToolsSettings_Button.png)

We will now set a CMake variable used at configure time to tell the game where the nCine is located. To do that we need to look for the "_CMake: Configure Args_" section and click on the _Add Item_ button.

At this point, we will enter `-D nCine_DIR=` followed by the path to the `cmake` directory inside the nCine one that we extracted moments ago.

![CMake Configure Args](img/VSCode/CMake_ConfigureArgs.png)

As for other settings in Visual Studio Code, you can choose to apply the changes in the [User or Workspace](https://code.visualstudio.com/docs/getstarted/settings) scope.
In the first case, the settings will be applied for every CMake project you open, in the second case, the settings will only be applied for the `ncPong` workspace.

We can now select a kit (compiler and target platform) that will carry on the compilation. Click the edit button in the kit entry under the _Configure_ section to make your selection.

![Select a Kit](img/VSCode/ProjectStatus_SelectKit.png)

After pressing the button, a list of available kits will appear in the command palette. Depending on which compiler you have installed on your system, a different list will be presented.

In my case, as I have Visual Studio 2022 installed, the list shows different versions of MSVC. Let's select a kit that produces 64-bit executables.

![List of available kits](img/VSCode/Palette_AvailableKits.png)

Once the kit has been selected, CMake will be invoked to configure the project.
If the process does not end successfully, check again that you have set the `nCine_DIR` variable correctly and that you have selected a valid kit.

![CMake configure](img/VSCode/CMake_Configure.png)

<a name="compile_run" />

## Compile and run the game

At this point, you are ready to build the project. There are multiple ways to perform this action.
You can, for example, press the build button next to the `ncPong` target in the _Project Outline_ of the CMake Tools activity.

![Build button in the Project Outline](img/VSCode/ProjectOutline_BuildButton.png)

Another way is to press the build button in the status bar.

![Build button in the status bar](img/VSCode/StatusBar_BuildButton.png)

By default, the project will be compiled in Debug. We can set a breakpoint in the source code and then click the debug button in the status bar to launch the game with the debugger attached.

![Debug button in the status bar](img/VSCode/StatusBar_DebugButton.png)

![Breakpoint Hit](img/VSCode/Breakpoint_Hit.png)

To compile the game in Release, you just need to select a different build variant from the _Project Status_ view.

![Select a build variant](img/VSCode/ProjectStatus_SelectBuildVariant.png)

After pressing the button, a list of available build variants will appear in the command palette. Select the _Release_ one to compile in release mode.

![List of available build variants](img/VSCode/Palette_AvailableBuildVariants.png)

Once the build variant has been selected, CMake will be invoked to reconfigure the project.
You can now build the project again to generate an executable compiled in release mode.

Now that you know how to configure and build the `ncPong` project, you can download the [ncTemplate](https://github.com/nCine/ncTemplate) and [ncTemplate-data](https://github.com/nCine/ncTemplate-data) repositories to start fresh with an empty template project.

For more information about the C++ nCine API, please read the [Doxygen documentation](https://ncine.github.io/docs/master/).
