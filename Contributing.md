# Contributing to Intercept
We are always welcoming to new contributors to Intercept. If you wish to help, here are a few things we are looking to get help with:
- Writing wrapper functions
- Writing wrapper documentation

These are at the time of writing (May 16th 2017) the priority. Make sure you check the [Coding Standards](https://github.com/intercept/intercept/wiki/Coding-Standards). Some basic information before you can get started is below.

## Help building the project
On our wiki you will find a useful page that describes how to [build and install Intercept](https://github.com/intercept/intercept/wiki/Building-and-installing-Intercept-from-source).

## Slack Channel
We have a Slack Team available for Intercept. This team is open to anyone to join. Visit our [slackin](http://slackin-intercept.idi-systems.com/) to sign up. Here we discuss the progress and direction of Intercept, and assist anyone with contributing to the project or writing their own Intercept Plugin / clients.

## Tracking Progress
We automatically track our wrapper [conversion coverage](https://github.com/intercept/intercept/issues/13). This shows the wrapper methods we have yet to do, and the ones already completed. It also shows the percentage done.

## Wrapper Examples
Here is an example of a wrapper method: 
```c++ 
void add_curator_addons(const object curator_object_, const std::vector<std::string>& addons_) {
    std::vector<game_value> addons;
    for (std::string addon : addons_) {
        addons.push_back(game_value(addon));
    }
    host::functions.invoke_raw_binary(client::__sqf::binary__addcuratoraddons__object__array__ret__nothing, curator_object_, addons);
}
```

```c++
std::vector<object> curator_editable_objects(const object curator_module_) {
     return __helpers::__convert_to_objects_vector(host::functions.invoke_raw_unary(client::__sqf::unary__curatoreditableobjects__object__ret__array, curator_module_));
}
```

## Wrapper documentation
Wrapper documentation goes into the declaration file (`.hpp`). Here is an example:
```c++
/**
 * Returns list of intersections with surfaces from begPosASL to endPosASL.
 * If there is ground intersection, it is also included. Works on units. Works underwater.
 * Doesn't return intersection with sea surface. Hardcoded max distance: 5000m.
 * Biki: https://community.bistudio.com/wiki/lineIntersectsSurfaces
 *
 * @params begin_pos_asl_: PositionASL - virtual line start
 * @params end_pos_asl_: PositionASL - virtual line end
 * @params ignore_obj1_ (Optional) first object to ignore or objNull: Default: objNull
 * @params ignore_obj2_ (Optional) second object to ignore or objNull: Default: objNull
 * @params sort_mode_ (Optional): true: closest to furthest, false: furthest to closest. Default: true
 * @params max_results_ (Optional) Max results to return. -1 to return every result. Default: 1
 * @params lod1_ (Optional) Primary LOD to look for intersection. Default: "VIEW"
 * @params lod2_ (Optional) Secondary LOD to look for intersection. Default: "FIRE"
 *
 * @returns vector of intersections in format [[intersectPosASL, surfaceNormal, intersectObj, parentObject],...]
 */
intersect_surfaces_list line_intersects_surfaces(const vector3 &begin_pos_asl_, const vector3 &end_pos_asl_, const object& ignore_obj1_, const object& ignore_obj2_, bool sort_mode_, int max_results_, const std::string &lod1_, const std::string &lod2_);
```
This is then generated into html using [doxygen](https://www.stack.nl/~dimitri/doxygen/manual/docblocks.html).

## Notes
* Wrapper functions (and all other code in intercept) should follow the [Coding Standards](https://github.com/NouberNou/intercept/wiki/Coding-Standards)
* Use overloaded functions before default parameters if the SQF function can have optional parameters.
* Use the `.editorconfig`. You can often enable it as a plugin in your preferred text editor or IDE
* At the time of writing, new wrapper methods go into the `uncategorized.cpp` (implementation) and `.hpp` (declaration) files. We have a script to automatically sort them at a later date.
* You can find the SQF wrapper implementations in the [src/client/intercept/client/sqf](/intercept/intercept/blob/master/src/client/intercept/client/sqf/) directory

## Continuous Integration
We are running [Travis CI](https://travis-ci.org/intercept/intercept) to perform a number of tasks upon Pull Requests and pushes to the master branch. Among the earlier mentioned progress tracking, we also parse the wrapper implementation and check against small number of rules. To avoid Travis CI triggering a failed build, here is what to watch out for:
* Both the implementation and declaration exists within the correct space (implementation in .cpp, declaration in `.hpp`). Also, ensure the name of the file is the same (`a.cpp` and `a.hpp` is correct, while `a.cpp` and `b.hpp` is incorrect).
* Default parameters belong in the declaration. Travis-CI will output a warning for this instead of a build error.
* Duplicate implementations or declarations.
* Function contracts. They should match between implementation and declaration.

We are also compiling the source on [AppVeyor](https://ci.appveyor.com/project/Glowbal/intercept) on every push to master and pull requests. This will help us identify possible linker and/or compiler errors.