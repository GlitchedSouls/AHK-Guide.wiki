You code needs to be readable, and if it's not, the chances of someone helping you decreases, therefore you need to figure out what looks good to you and stick to it.

## Indentation

Indentation is important, and it's important to different people for different reasons. For me, I indent code when enclosed into an if statement, or loop etc... and I stick to these code formatting processes in order to keep my script readable.

For an example, I will be posting part of the RandomBezier.ahk code made by MasterFocus.

Without indentation:
```
If ( RO )
X0 += XM, Y0 += YM
If ( RD )
Xf += XM, Yf += YM
If ( X0 < Xf )
sX := X0-OfL, bX := Xf+OfR
else
sX := Xf-OfL, bX := X0+OfR
If ( Y0 < Yf )
sY := Y0-OfT, bY := Yf+OfB
Else
sY := Yf-OfT, bY := Y0+OfB
Loop, % (--N)-1 {
Random, X%A_Index%, %sX%, %bX%
Random, Y%A_Index%, %sY%, %bY%
}
X%N% := Xf, Y%N% := Yf, E := ( I := A_TickCount ) + Time
While ( A_TickCount < E ) {
U := 1 - (T := (A_TickCount-I)/Time)
Loop, % N + 1 + (X := Y := 0) {
Loop, % Idx := A_Index - (F1 := F2 := F3 := 1)
F2 *= A_Index, F1 *= A_Index
Loop, % D := N-Idx
F3 *= A_Index, F1 *= A_Index+Idx
M:=(F1/(F2*F3))*((T+0.000001)**Idx)*((U-0.000001)**D), X+=M*X%Idx%, Y+=M*Y%Idx%
}
MouseMove, %X%, %Y%, 0
Sleep, 1
}
```

With indentation:
```
If ( RO )
    X0 += XM, Y0 += YM
If ( RD )
    Xf += XM, Yf += YM
If ( X0 < Xf )
    sX := X0-OfL, bX := Xf+OfR
Else
    sX := Xf-OfL, bX := X0+OfR
If ( Y0 < Yf )
    sY := Y0-OfT, bY := Yf+OfB
Else
    sY := Yf-OfT, bY := Y0+OfB
Loop, % (--N)-1 {
    Random, X%A_Index%, %sX%, %bX%
    Random, Y%A_Index%, %sY%, %bY%
}
X%N% := Xf, Y%N% := Yf, E := ( I := A_TickCount ) + Time
While ( A_TickCount < E ) {
    U := 1 - (T := (A_TickCount-I)/Time)
    Loop, % N + 1 + (X := Y := 0) {
        Loop, % Idx := A_Index - (F1 := F2 := F3 := 1)
            F2 *= A_Index, F1 *= A_Index
        Loop, % D := N-Idx
            F3 *= A_Index, F1 *= A_Index+Idx
        M:=(F1/(F2*F3))*((T+0.000001)**Idx)*((U-0.000001)**D), X+=M*X%Idx%, Y+=M*Y%Idx%
    }
    MouseMove, %X%, %Y%, 0
    Sleep, 1
}
```

So you can see, every time an if statement is used, the following code is indented to visibly show the reader that it belongs to the previous if statement. Don't get me wrong, if there was no indentation, the code would run perfectly fine, but it wouldn't be as readable if it were using indentation.

## Comments

Commenting code can explain to the reader, and yourself, what your code is doing or should be doing. If you want to comment in your script, use the semi-colon ```;``` symbol to type a message. If you use ```;``` before a line of code, it will cause problems if your script relies on it.

```
F1::
	Loop 8 { ; Loop 8 times to find the colour red.
		PixelSearch, PX, PY, ClickableArea[1], ClickableArea[2], ClickableArea[3], ClickableArea[4], Colour, ColourVariation, RGB Fast
		if (ErrorLevel) ; Error
			Sleep(100, 500) ; Randomly sleep between 1/10 and 1/2 of a second.
			; SuperDuperCode() This function is not ready yet.
		}
		else if (!ErrorLevel) ; No Error
			break ; Break out of the loop if the colour is found.
	}
	return
```


## Efficient Coding

There are numerous ways to an outcome, not just in AHK, but in most programming languages. It's important that you try to keep your code as clean as efficient as possible, even if it takes the same amount of time.

Here are 4 different ways that you can perform the following actions:
1. Sleep randomly between 100 and 200 milliseconds.
2. MouseMove to the x, y coordinate
3. Repeat 8 times.

Example 1
```
F1::
	random, s1, 100, 200
	random, s2, 100, 200
	random, s3, 100, 200
	random, s4, 100, 200
	random, s5, 100, 200
	random, s6, 100, 200
	random, s7, 100, 200
	random, s8, 100, 200

	Sleep s1
	MouseMove, 50, 50
	Sleep s2
	MouseMove, 60, 60
	Sleep s3
	MouseMove, 70, 70
	Sleep s4
	MouseMove, 80, 80
	Sleep s5
	MouseMove, 90, 90
	Sleep s6
	MouseMove, 100, 100
	Sleep s7
	MouseMove, 110, 110
	Sleep s8
	MouseMove, 120, 120
	return
```

Example 2
```
F2::
	Random, Time, 100, 200
	Sleep, Time
	MouseMove, 50, 50
	Random, Time, 100, 200
	Sleep, Time
	MouseMove, 60, 60
	Random, Time, 100, 200
	Sleep, Time
	MouseMove, 70, 70
	Random, Time, 100, 200
	Sleep, Time
	MouseMove, 80, 80
	Random, Time, 100, 200
	Sleep, Time
	MouseMove, 90, 90
	Random, Time, 100, 200
	Sleep, Time
	MouseMove, 100, 100
	Random, Time, 100, 200
	Sleep, Time
	MouseMove, 110, 110
	Random, Time, 100, 200
	Sleep, Time
	MouseMove, 120, 120
	return
```	

Example 3
```	
F3::
	Sleep1(100, 200)
	MouseMove, 50, 50
	Sleep1(100, 200)
	MouseMove, 60, 60
	Sleep1(100, 200)
	MouseMove, 70, 70
	Sleep1(100, 200)
	MouseMove, 80, 80
	Sleep1(100, 200)
	MouseMove, 90, 90
	Sleep1(100, 200)
	MouseMove, 100, 100
	Sleep1(100, 200)
	MouseMove, 110, 110
	Sleep1(100, 200)
	MouseMove, 120, 120
	return
	
Sleep1(Min, Max) { ; For use with F3.
	Random, RSleep, Min, Max
	Sleep, RSleep
	return
}
```

Example 4
```
F4::
	x = 50
	y = 50
	Loop 8 {
		Sleep2(100, 200)
		x := x+10, y := y+10
		MouseMove, x, y
	}
	return
		
Sleep2(Min, Max) { ; For use with F4.
	Random, RSleep, Min, Max
	Sleep, RSleep
	return
}
```

All 4 examples produce the same outcomes, which one do you think is the easiest to read?