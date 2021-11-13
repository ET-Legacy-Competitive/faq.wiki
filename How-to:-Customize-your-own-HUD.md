Besides the default HUD options and few settings for HUD elements ETLegacy also provides a way to change the location of all the HUD elements. Just like your normal config this is done through an extra file that can be loaded called `hud.dat`.

## Step 1
Create a file called `hud.dat` in your legacy mod folder. e.g. `C:\Users\PCUSER\Documents\ETLegacy\legacy`

## Step 2
Paste the text below into the file you just created `hud.dat`.
```
hudDef {
	hud {
		hudnumber 5 //          x       y       w       h       s       v
		popupmessages	        4	100	72	72	0	1
		staminabar		3	390	12	72	0	1
		healthbar		15	390	12	72	0	1
		compas			25	395	90	90	0	1
		breathbar		104	388	12	72	0	1
		spawntimer		290	300	99	99	0	1
		reinforcement	        310	300	0	0	0	1
		roundtimer		310	300	0	0	0	1
		healthtext		260	270	0	0	0	1
		cursorhints		222	260	48	48	0	1
		xptext			323	13	0	0	0	1
		fireteam		640	3	100	100	0	1
		localtime		607	150	0	0	0	1
		weaponammo		610	440	0	0	0	1
		weaponicon		580	445	54	28	0	1
		weaponchangebar	        620	388	12	72	0	1
		spectatortext	        8	188	0.22	0.22	1	1
		limbotext		8	164	0.22	0.22	1	1
		followtext		8	164	0.22	0.22	1	1
		weaponstability	        50	208	10	64	0	0
		livesleft		0	0	0	0	0	0
		hudhead			44	388	62	80	0	0
		statsdisplay	        90	390	0	0	1	0
		powerups		380	-5	72	72	1	1
    }
}
```
Let's go through what the text means step by step.
`hudDef {` is just a definition to tell the game that it knows it is reading a HUD definition.
`hud {` signifies the start of a HUD configuration. You can have multiple. As you can see the line `hudnumber 5` defines which number is related to this specific configuration. This number corresponds with the value of cvar `cg_althud`.
From here all text is a HUD element. The numbers after it mean the following:
- X: Amount of pixels from left to right on the screen. Depends on your resolution and can be relative.
- Y: Amount of pixels from top to bottom on the screen. Depends on your resolution and can be relative.
- Width: Amount of pixels in width.
- Height: Amount of pixels in height.
- Style: Presents the HUD element in a other style if available.
- Visible: Boolean value to toggle visibility. 0 = Hidden, 1 = Shown

## Step 3
Start the game and type in console the following commands.  
`readhuds`  
`cg_althud x` where 'x' is the hud number you set in the `hud.dat` file.  
`cg_althudflags x` where x depends if you want to move things like fireteam. 5 or above to have it in top right corner.  

