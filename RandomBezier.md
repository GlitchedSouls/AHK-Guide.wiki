RandomBezier is a function that moves the mouse from the starting x, y to the destination x, y along a Bezier path.

```
RandomBezier(X1, Y1, X2, Y2, "Tq RO RD OTq OBq OLq ORq Pq")
```

## Using RandomBezier in your script.

The RandomBezier() function is not apart of the normal installation, to use it inside of your scripts, you need to follow the steps:
1. Download the RandomBezier.ahk from here: [RandomBezier.ahk](https://github.com/MasterFocus/AutoHotkey/blob/master/Functions/RandomBezier/RandomBezier.ahk)
2. Save the RandomBezier.ahk into the folder where you keep your scripts.
3. Inside your script, place `#Include, RandomBezier.ahk` at the top of your script.

## Moving to a specific x, y coordinate from your current mouse position.

To move your mouse to the coordinates x= 200, y = 200, do:

```
RandomBezier(0, 0, 200, 200, "RO")
```

## Moving to a specific x, y coordinate from your current mouse position, and changing the default time it takes to complete the mouse movement.

To change the default time it takes to complete the mouse movement, do:

1. Specify the time directly.
```
RandomBezier(0, 0, 200, 200, "T1000 RO")
```

2. Using a variable.
```
BezierTime = 1000
RandomBezier(0, 0, 200, 200, "T"BezierTime "RO")
```

Note: Example 1 and 2 take the same amount of time.

## Moving to a specific x, y coordinate and changing the default size of the bezier curve.

To change the offset size (in pixels), do:

```
 RandomBezier(0, 0, 200, 200, "T"BezierTime "RO OT15 OB15 OL15 OR15")
```

* _OTq means offset top, which is the limit of how much higher the mouse could randomly move in pixels than the highest of the 2 given coordinates, Default is OT100_
* _OBq means offset bottom, which is the limit of how much lower the mouse could randomly move in pixels than the lowest of the 2 given coordinates, Default is OB100_
* _OLq means offset left, which is the limit of how far left the mouse could randomly move in pixels than the farthest left of the 2 given coordinates, Default is OL100_
* _ORq means offset right, which is the limit of how far right the mouse could randomly move in pixels than the farthest right of the 2 given coordinates, Default is OR100_

## Moving to a specific x, y coordinate and changing the amount of points on the curve.

To change the amount of curves used in the Bezier path, do:

```
RandomBezier(0, 0, 200, 200, "T"BezierTime "RO OT15 OB15 OL15 OR15 P2-5")
```

_If omitted, the amount of points will default to 2-5. Anything below 2 will default the minimum to 2, and anything above 19 will default the maximum to 19._

### Further information

[GitHub - RandomBezier](https://github.com/MasterFocus/AutoHotkey/tree/master/Functions/RandomBezier)