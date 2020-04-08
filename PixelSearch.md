If you're wanting to find a colour, or a variance of that colour, PixelSearch is the function you need to be using.

```
PixelSearch, OutputVarX, OutputVarY, X1, Y1, X2, Y2, ColorID , Variation, Mode
```

## How do I know what my X1, Y1, X2, Y2 coordinates are?

1. X1, Y1 refers to the top left corner of the area.
1. X2, Y2 refers to the bottom right corner of the area.

If X1 = 100, Y1 = 100, X2 = 200, Y2 = 200, then you are searching for a colour you specify in a 100x100 area. In total, that is 10,000 individual pixels that the PixelSearch function will check for. A large area with a high variation will work, however it might not work as fast as you expect. Stick to a reasonable area and find a variation that works well for your use case.

## Retrieving the ColourID.

Take a look at the [Window Spy Wiki Guide](https://github.com/GlitchedSouls/AHK-Guide/wiki/Window-Spy). it shows you how to retrieve the ColourID.

### Further information

[AHK Documentation - PixelSearch](https://www.autohotkey.com/docs/PixelSearch.htm)