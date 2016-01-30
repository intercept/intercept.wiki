### Requirements:
* CMAKE >=v3.x https://cmake.org/
* Visual Studio (or NMAKE)
* Some knowledge of building software from source.

## Build Intercept
1. Navigate to the location you have downloaded the Intercept source to.
2. Navigate to and run cmake-gui.exe (in the place where you downloaded cmake to.) The rest of this guide assumes you're using the GUI.
3. Click Browse Source... and locate the root folder where Intercept's source is located. 
4. Click Browse Build... and select a folder for the makefiles to be created. **(`/vcproj` folder recommended)**​
5. Select the version of Visual Studio you have installed ensuring you use the x86 version. (MinGW makefiles should also work, assuming you force it to use CPP 11 standard.)
6. Click Generate.
7. Navigate to the location you specified in Browse Build... and open Intercept.sln
8. Right click the solution and click Build, the generated dlls will be in the original source location, in a folder named  build/win32.
9. Pack the pbo structure in the rv folder in the original source location.

### Problems building Intercept
* Make sure you're using C++ 11. Intercept WILL NOT WORK with anything prior to C++11 and might also use C++14 features as well.

## Installing Intercept

1. Create an addon folder for intercept (i.e. @intercept/addons in the arma root folder) and place the pbo and dlls in the appropriate locations. (dlls in @intercept, pbo in addons.)
2. Intercept will load and hook the game engine when the game loads, but you need to tell Intercept to load your client dll.
3. Load into a mission and execute `"intercept" callExtension "load_extension:the\relative\path\to\your.dll"` to load your dll. In the case of the default example dll this would be `"intercept" callExtension "load_extension:example_dll.dll"`