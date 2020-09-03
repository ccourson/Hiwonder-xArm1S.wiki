Supported by `xArm`/`LeArm`

```cpp
void actionSpeed(int group, unsigned percent);
```

Sets the speed of all actions for the given action group. If the group is currently running, sets the speed of all actions of that group after the currently running action has completed.

Parameters:

* `group`: The action group number.
* `percent`: an integer value prepresenting a percentage, e.g. 100 = 100%, 50 = 50%, 200 = 200%.

Returns:

* Nothing.