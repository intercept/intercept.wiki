## Writing SQF in your C++ code

Intercept supports the ability to call inline SQF scripting code in your C++ code via the special `__SQF()` macro.

### Basic

In the most basic use you just need to wrap your SQF in the `__SQF()` macro's parenthesis and it should be good to go as seen below.

```sqf
// C++ code above, now some SQF
__SQF(
    _pos = getPos player;
    player sideChat format["Player Pos: %1", _pos];
    // Don't be afraid to comment, Morty!
    for "_i" from 0 to 10 do {
        [] call some_fnc;
    };
);
// SQF is done, now more C++ code
```

### Capturing C++ Data

You can also "capture" data from the C++ side and send it to your SQF code as well, where it will be available in the scope of the embedded SQF as a traditional SQF `_this` variable. This can be done via special `capture` method after the end of the macro.

```sqf
game_value catch_phrases = std::vector<game_value>{ 
    "Wubba Lubba Dub Dub!", 
    "Grassssss..... tastes bad", 
    "WOOOAH, SOMERSAULT JUMP!", 
    "Aaaannndd that's the way the news goes." 
};

__SQF(
    //catch_phrases is now in _this
    _catchPhrases = _this;
    {
        player sideChat format["Rick Says: %1", _x];
    } forEach _catchPhrase;
).capture(catch_phrases); // pass catch_phrases to the inline SQF
```

### Capturing Returned Data to C++

Furthering this concept, is the ability to return data as well by treating the entire inline block like an SQF function, where either the last value is the return value, or using `breakOut` or `exitWith`. All you need to do is pass the `capture` method a reference to a `game_value` variable as the second parameter.

```sqf
game_value return_data; // define a return variable

__SQF(
    _str = _this + " & Morty Forver A Hundred Years!";
    _str;
).capture("Rick", return_data); // pass some data, and the return var by ref
```

### Using `sqf::call`

An alternative way of is using `sqf::call` directly.

```c++
game_value test = intercept::sqf::call(
    intercept::sqf::player(),
    intercept::sqf::compile("getPosASL _this")
);
```

### Conclusion & Caveats

That is all you need to do to execute SQF inline with your C++ code! It is very simple, and robust, but remember that it does have to compile and execute this code in the SQF interpreter. Also if you are doing this from another thread you will have to wrap the macro in a lock, otherwise it can (and probably will) crash the game.
