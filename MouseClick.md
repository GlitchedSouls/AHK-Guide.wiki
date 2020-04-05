MouseClick is similar to MouseMove, with the addition of clicking the mouse after moving to the destination x, y coordinates.

```
MouseClick, WhichButton, X, Y, ClickCount, Speed, DownOrUp, Relative
```

## Moving to a specific x, y coordinate and click.

To move your mouse to the coordinates x= 200, y = 200 and click the left mouse button, do:

```
MouseClick, Left, 200, 200
```

## Moving to a specific x, y and click multiple times.

To move your mouse to the coordinates x= 200, y = 200 and click the left mouse button twice, do:

```
MouseClick, Left, 200, 200, 2
```

## Moving to a specific x, y and hold down the left mouse button.

To move your mouse to the coordinates x= 200, y = 200, click left and hold it down, do:

```
MouseClick, Left, 200, 200, , , Down
```

### Further information

[AHK Documentation - MouseClick](https://www.autohotkey.com/docs/commands/MouseClick.htm)

In the previous [MouseMove Wiki Page](https://github.com/GlitchedSouls/AHK-Guide/wiki/MouseMove) tutorial, it explains how to use the Speed and Relative parameters.
