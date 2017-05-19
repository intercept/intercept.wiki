## Object Values

Objects in Arma, such as players, vehicles and static objects have certain values which are commonly needed. For example, you need to do certain calculations and only need the position of a player.

For performance reasons it would be nice not to have to invoke the script engine for those simple tasks.

In order to achieve that there are **Object Values**. These are read only values a certain object has, such as position.

To fetch them:
```c++
((game_data_object*) sqf::player().data.getRef())->get_position_matrix();
```

This will return a `visualState` `struct` containing:
```c++
bool valid; // false if nullObj
vector3 _aside;
vector3 _up;
vector3 _dir;

vector3 _position;
float _scale;
float _maxScale;

float _deltaT;
vector3 _speed; // speed in world coordinates
vector3 _modelSpeed; // speed in model coordinates (updated in Move())
vector3 _acceleration;
```