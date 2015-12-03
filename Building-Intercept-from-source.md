### Requirements:
* CMAKE >=v3.x https://cmake.org/
* MS Research Detours Express V3.0 http://research.microsoft.com/en-us/projects/detours/
* Windows SDK (To build Detours) https://dev.windows.com/en-us/downloads/windows-10-sdk
* Visual Studio (or NMAKE, to build Detours)
* Some knowledge of building software from source.

## Build Detours
Detours is the library upon which Intercept works, when you download Detours from the above link it will be in source form and must be built.

1. Run the Developer Command Prompt for VS (Alternatively set up your environment for NMAKE.) 
2. Change directory to the location of the Detours source.
3. Run "nmake"

### Problems building Detours
* There's plenty of solutions for many problems out there on the internet, Google it.

## Build Intercept
1. Navigate to the location you have downloaded the Intercept source to.
2. Find ./src/host/loader/CMakeLists.txt and verify line 17 and line 19 point to the correct folder where the built Detours library and header is.
3. Navigate to and run cmake-gui.exe (in the place where you downloaded cmake to.) The rest of this guide assumes you're using the GUI.
4. Click Browse Source... and locate the root folder where Intercept's source is located.
5. Click Browse Build... and select a folder for the makefiles to be created.
6. Select the version of Visual Studio you have installed ensuring you use the x86 version. (MinGW makefiles should also work, assuming you force it to use CPP 11 standard.)
7. Click Generate.
8. Navigate to the location you specified in Browse Build... and open Intercept.sln
9. Right click the solution and click Build, the generated dlls will be in the original source location, in a folder named  build/win32.
10. Pack the pbo structure in the rv folder in the original source location.

### Problems building Intercept
* Make sure you're using C++ 11.
* Ensure Detours is built and the CMakeFiles point to the correct location.