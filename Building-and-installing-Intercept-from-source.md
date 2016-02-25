## Requirements:
* CMAKE >=v3.x https://cmake.org/
* Visual Studio 2015 (or NMAKE)
* Some knowledge of building software from source.

## Build Intercept Core Project (Windows)
1. Open a command prompt and navigate to the folder in which you downloaded or Git cloned out the Intercept source.
1. Navigate to the `vcproj` dir.
1. Run `cmake ..`.
1. Visual Studio Project should be by default, if not use the `-G` option and choose the right CMake generator.
1. Compile projects (Host and Client library)

### Build Options

#### Build with Examples
1. Clone or download the Intercept examples.
1. Navigate to the Intercept core files, and then into the `vcproj` folder as above.
1. Run `cmake` but provide it with the option `-DINTERCEPT_EXAMPLE_SRC=path/to/examples` where `path/to/examples` is a full path to the directory in which the examples are located.

#### Build Intercept DLL to the `rv` folder.

For ease of development on the host you can switch the normal compiled binary directory from the standard `build\win32` dir to the `rv` folder, which can be used when launching Arma to load the project PBO files. To do this run CMake with the `-DINTERCEPT_BUILD2RV=ON` and it will compile the host DLL into the rv folder, no matter the build type.


## Problems building Intercept
* Make sure you're using C++ 11. Intercept WILL NOT WORK with anything prior to C++11 and might also use C++14 features as well.