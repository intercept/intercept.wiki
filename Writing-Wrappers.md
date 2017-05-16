# Writing a wrapper

This guide will demonstrate writing one wrapper (SQF command bind to C++) to its full functionality in Intercept.
 
## Requirements:
* [Working development environment](https://github.com/intercept/intercept/wiki/Building-and-installing-Intercept-from-source)
 
## Choosing a command to implement a wrapper for
You can use the [conversion coverage](https://github.com/intercept/intercept/issues/13) list to check what (known) commands haven't been implemented yet. Another good resource is [BI Wiki Arma 3 Scripting Commands](https://community.bistudio.com/wiki/Category:Scripting_Commands_Arma_3) where you can filter commands introduced by Arma 3 versions using the version icons.
 
You should implement wrappers for commands that you need or find useful. Rarely used commands have a low priority and are less likely to be implemented organically.
 
To avoid duplicate work, communicate what you're planning to work on. A good place for this is the [Intercept slack team](http://slackin-intercept.idi-systems.com/) or the [conversion coverage](https://github.com/intercept/intercept/issues/13) issue.
 
For this guide we'll use the command [animationNames](https://community.bistudio.com/wiki/animationNames) which was introduced with [Arma 3 1.58](https://community.bistudio.com/wiki/Category:Introduced_with_Arma_3_version_1.58).
 
## Implementing the wrapper
 
### Declaration
The BI Wiki tells us that [animationNames](https://community.bistudio.com/wiki/animationNames) takes one `Object` parameter and returns an `Array` of `String`s. The Intercept equivalent for those are `const object&` (always prefer passing as `const` reference) and `std::vector<std::string>`. As per the [Coding Standards](https://github.com/intercept/intercept/wiki/Coding-Standards) the command name should be converted to `snake_case` and parameters should be suffixed with an underscore (`_`).
 
This gives us our final function signature
```
std::vector<std::string> animation_names(const object& object_);
```
which we add to `/src/client/headers/client/sqf/uncategorized.hpp`.
 
### Implementation
In order to implement our wrapper we have to figure out which internal function definition we should call.
 
There are 3 types of script commands:
```
nular  - takes 0 arguments (e.g. player)
unary  - takes 1 argument  (e.g. alive <Object>)
binary - takes 2 arguments (e.g. <Object> setDamage <Number>)
```
 
These types are called with the following functions:
```
nular  - host::functions.invoke_raw_nular(<internal function definition>)
unary  - host::functions.invoke_raw_unary(<internal function definition>, <right argument>)
binary - host::functions.invoke_raw_binary(<internal function definition>, <left argument>, <right argument>)
```
 
These types have the following internal signatures:
```
nular  - __sqf::nular__<function name>__ret__<return type>
unary  - __sqf::unary__<function name>__<rightArgType>__ret__<return type>
binary - __sqf::binary__<function name>__<leftArgType>__<rightArgType>__ret__<return type>
```
 
We know that [animationNames](https://community.bistudio.com/wiki/animationNames) is a unary command and that it takes an `Object` argument and returns an `Array`. This means the internal signature will look like `__sqf::unary__animationnames__object__ret__array` and that it will be called with `host::functions.invoke_raw_unary`.
 
[animationNames](https://community.bistudio.com/wiki/animationNames)' return type is an `Array` of `String`s. There are many functions that return an `Array` of `String`s so it's very likely there has been written a helper function for that. If we search for helpers that return a vector of strings in `/src/client/intercept/client/sqf/common_helpers.cpp` we find `std::vector<std::string> __convert_to_strings_vector(game_value input_)`. Our `invoke_raw_unary` call returns a `game_value` so this is exactly what we need.
 
Our final wrapper looks like:
```
std::vector<std::string> animation_names(const object& object_) {
    return __helpers::__convert_to_strings_vector(host::functions.invoke_raw_unary(__sqf::unary__animationnames__object__ret__array, object));
}
```
 
We add this to `/src/client/intercept/client/sqf/uncategorized.cpp` and we have succesfully implemented a wrapper for [animationNames](https://community.bistudio.com/wiki/animationNames).