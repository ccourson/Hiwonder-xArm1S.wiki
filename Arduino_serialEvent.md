Supported by `xArm`

`serialEvent()` must be used within an [Arduino *serialEvent()* function](https://www.arduino.cc/reference/en/language/functions/communication/serial/serialevent/). Returns stopped condition of action group. If `actionStop()` is issued, `serialEvent()` will return `true` but the currently running action within the group will continue until finished. 

```cpp
bool serialEvent();
```

Parameters:

* None.

Returns:

* `true` if the Action Group has stopped.