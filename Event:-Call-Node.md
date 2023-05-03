The ***Call Node*** Event allows to call a method in a node or autoload.

# Basic settings
You will have to fill the method and object fields.
- ***method*** takes the name of the function you want to call
- ***object*** takes either the autoloads name or the nodes path (at runtime, starting from root/)
    - *Using this can be tricky. If you need to find the nodes path at runtime, the remote tree will be very useful. You can right-click a node there to copy the path.*

# Advanced settings
- ***Wait for finish*** only affects asynchronous methods (functions that contain at least one await statement). If toggled on, the next event will only be started after the method finished.
- ***Use as Inline command*** will make the method available for activation by using the signal effect in a text event. ***Inline Signal Name*** specifies the argument given. For example if ***Use as Inline command*** is on and ***Inline Signal Name*** is "animate", the the method will be called when `[signal=animate]` is reached in a following text event. ***Single Use*** specifies whether the connection to this should be kept after the method has been called.
- ***Arguments*** is a list of string arguments that will be passed (as separate arguments, not as list) to the method. 