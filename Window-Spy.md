Window Spy is a program included with the installation of Auto Hotkey. It displays over the top of all programs and gives you information based on the active windows details, mouse position, and other useful information.

## Opening Window Spy

Window Spy can be opened by:

1. Right-click on the tray icon of a running AHK script, and select Window Spy.

![Start Window Spy](https://i.imgur.com/h0KTz6I.png)

2. Search for the program in the windows search folder.

## Gathering x, y coordinates.

There are numerous ways to gather x, y coordinates, however I will be keeping this simple:

1. (With Window Spy) Hover your mouse over something, Hold Ctrl or Shift, click onto the Window Spy program and your mouse position will have been saved. Copy your coordinates from the Mouse Position: information box, remember to use the coordinates that correlate with your chosen CoordMode position. 

The scripting skeleton provided uses Client as the CoordMode, therefore the x, y coordinates are x = 83, y = 387.

![Coordinate get](https://i.imgur.com/zQUznXe.png)

2. (Without Window Spy) Use MouseGetPos to get the current mouse position and add it to the clipboard.

MouseGetPos, x, y
Clipboard = %x%, %y%