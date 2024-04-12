# Contributing to Intercept
We are always welcoming to new contributors to Intercept. If you wish to help, here are a few things we are looking to get help with:
- [Writing wrapper functions](Writing-Wrappers)
- Writing wrapper documentation

These are at the time of writing (May 16th 2017) the priority. Make sure you check the [Coding Standards](Coding-Standards). Some basic information before you can get started is below.

## Help building the project
On our wiki you will find a useful page that describes how to [build and install Intercept](Building-and-installing-Intercept-from-source).

## Slack Channel
We have a Slack Team available for Intercept. This team is open to anyone to join. Visit our [slackin](http://slackin-intercept.idi-systems.com/) to sign up. Here we discuss the progress and direction of Intercept, and assist anyone with contributing to the project or writing their own Intercept Plugin / clients.

## Tracking Progress
We automatically track our wrapper [conversion coverage](/intercept/intercept/issues/13). This shows the wrapper methods we have yet to do, and the ones already completed. It also shows the percentage done.

## Wrapper Examples
Here is an example of a wrapper method: 
```c++ 
void add_curator_addons(const object curator_object_, const std::vector<std::string>& addons_) {
    auto_array<game_value> addons(addons_.begin(), addons_.end());
    host::functions.invoke_raw_binary(__sqf::binary__addcuratoraddons__object__array__ret__nothing, curator_object_, std::move(addons));
}
```

```c++
std::vector<object> curator_editable_objects(const object curator_module_) {
     return __helpers::__convert_to_objects_vector(host::functions.invoke_raw_unary(__sqf::unary__curatoreditableobjects__object__ret__array, curator_module_));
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
* Wrapper functions (and all other code in intercept) should follow the [Coding Standards](Coding-Standards)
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

## Converting Bohemia Interactive Wiki Texts to Struct
When the return value of a script command is an array in a specific format, we commonly use structs to make the return value more user friendly to use. You can use the Bohemia Interactive wiki to see if the return value of a command uses a pattern.
To make it easier to convert the wiki text to a struct, you can use the following Python script (requires Python 3.7+). Please note that this script is not foolproof, so double check that the struct is correct.
The following example creates a struct for the return value of the [getEntityInfo](https://community.bistudio.com/wiki/getEntityInfo) command:
```py
import re
# Replace with wiki text with similar pattern
wiki = r"""
0 - isMan Boolean - true if the entity is a man
1 - isAnimal: Boolean - true if the entity is an animal
2 - isDeadSet: Boolean - true if the entity has dead flag set. Often has the same value as !alive, but is not the same, as alive checks the total damage.
3 - deadSetTime: Number - for how long the entity was dead
4 - lastEntityCausingDamage: Object - objNull or the entity that last caused damage to this entity. Is not the same as the killer but could be the same. Killed entity might not have this set either. The entity does not have to be dead in order to have last entity that caused damage assigned.
5 - lastDamageTime: Number - how long ago was lastEntityCausingDamage assigned
6 - isUpsideDown: Boolean - true if the entity is upside down. The engine considers this to be vectorUp ent select 2 < 0.3
7 - upsideDownTime: Number - how long the entity was upside down.
8 - isStopped: Boolean - true when the entity does not need to be actively simulated.
9 - canFloat: Boolean - true if the entity is able to float on water.
10 - hasTerminalOpened: Boolean - true if the UAV terminal is opened for the given entity.
11 - isWeaponholder: Boolean - true if the entity is weaponholder.
12 - isWreck: Boolean - true if the entity is wreck.
13 - isSmoking: Boolean - true if the entity has smoke and fire destruction effect active.
"""

# [game types, equivalent C++ type, alignment]
types = [
    [["Hashmap"], "rv_hashmap", 8],
    [["Array"], "auto_array<game_value>", 8],
    [["String"], "sqf_string", 8],
    [["Position3D", "Vector3D", "PositionAGL", "PositionASL", "PositionAGLS", "PositionATL"], "vector3", 4],
    [["Position2D"], "vector2", 4],
    [["Number", "Scalar"], "float", 4],
    [["Boolean", "Bool"], "bool", 1],
]

typesconcat = []

for type in types:
    typesconcat += type[0]

typesconcat = '|'.join(typesconcat)

lines = re.findall(r"^.+?(?=\r?\n)", wiki, flags = re.MULTILINE)

struct = []

line : str
for lineidx, line in enumerate(lines):
    res = re.search(fr'(^.*?)(\w+?)\W*?({typesconcat}|(?<=\: )\w+)(.*)', line)
    if res is not None:
        (before, name, type, after) = res.groups()
        found = False
        align = 8
        for eq in types:
            if type in eq[0]:
                type = eq[1]
                found = True
                align = eq[2]
                break
        if not found:
            type = str.lower(type)

        name = re.sub(r'([a-z]+?)([A-Z])', lambda pat: pat.group(1) + '_' + pat.group(2).lower(), name)

        if re.match('\d+', name):
            name = f"_{name}"

        struct.append([f"{type} {name}; // {before} {after}", align, name, lineidx, type])

struct.sort(key = lambda x : -x[1])

constructor = []
items = []
for x in struct:
    gv = f"gv_[{x[3]}].to_array()" if x[4] == "auto_array<game_value>" else f"gv_[{x[3]}].to_hashmap()" if x[4] == "rv_hashmap" else f"gv_[{x[3]}]"
    items.append(x[0])
    constructor.append(f"{x[2]}{{{gv}}}")

items = ';\r\n\t'.join(items)
constructor = ',\r\n\t\t'.join(constructor)

struct = f"""struct Struct {{
\t{items}
\texplicit Struct(const game_value &gv_) :
\t\t{constructor} {{}}
}};
"""

print(struct)
```

The above example prints:
```c++
struct Struct {
        object last_entity_causing_damage; // 4 -   - objNull or the entity that last caused damage to this entity. Is not the same as the killer but could be the same. Killed entity might not have this set either. The entity does not have to be dead in order to have last entity that caused damage assigned.;
        float dead_set_time; // 3 -   - for how long the entity was dead;
        float last_damage_time; // 5 -   - how long ago was lastEntityCausingDamage assigned;
        float upside_down_time; // 7 -   - how long the entity was upside down.;
        bool is_man; // 0 -   - true if the entity is a man;
        bool is_animal; // 1 -   - true if the entity is an animal;
        bool is_dead_set; // 2 -   - true if the entity has dead flag set. Often has the same value as !alive, but is not the same, as alive checks the total damage.;
        bool is_upside_down; // 6 -   - true if the entity is upside down. The engine considers this to be vectorUp ent select 2 < 0.3;
        bool is_stopped; // 8 -   - true when the entity does not need to be actively simulated.;
        bool can_float; // 9 -   - true if the entity is able to float on water.;
        bool has_terminal_opened; // 10 -   - true if the UAV terminal is opened for the given entity.;
        bool is_weaponholder; // 11 -   - true if the entity is weaponholder.;
        bool is_wreck; // 12 -   - true if the entity is wreck.;
        bool is_smoking; // 13 -   - true if the entity has smoke and fire destruction effect active.
        explicit Struct(const game_value &gv_) :
                last_entity_causing_damage{gv_[4]},
                dead_set_time{gv_[3]},
                last_damage_time{gv_[5]},
                upside_down_time{gv_[7]},
                is_man{gv_[0]},
                is_animal{gv_[1]},
                is_dead_set{gv_[2]},
                is_upside_down{gv_[6]},
                is_stopped{gv_[8]},
                can_float{gv_[9]},
                has_terminal_opened{gv_[10]},
                is_weaponholder{gv_[11]},
                is_wreck{gv_[12]},
                is_smoking{gv_[13]} {}
};
```