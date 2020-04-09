You code needs to be readable, and if it's not, the chances of someone helping you decreases, therefore you need to figure out what looks good to you and stick to it.

## Indentation

## Comments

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