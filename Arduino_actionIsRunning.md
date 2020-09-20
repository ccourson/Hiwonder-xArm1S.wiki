Supported by `xArm`

Returns running condition of action group. If `actionStop()` is issued, `actionIsRunning()` will return `false` but the currently running action within the group will continue until finished. 

> Requires `serialEvent()` to detect status from xArm.

> Must be run within the Arduino `loop()` function.

```cpp
bool actionIsRunning();
```

Parameters:

* None.

Returns:

* `true` if the Action Group is running.