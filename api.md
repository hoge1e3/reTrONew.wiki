[Home](Home)

# List of Methods 

## update()
End current process of thread and yields to other thread(object)

## updateEx(n)
Repeat `update()` *n* times.

## crashTo(target)
Check collision with other object(s)

- If *target* is an object reference, check whether this object and *target* are collided.
  - returns true(other than 0) or false(0)
- If *target* is a class, check whether this object and any objects of *target* are collided. 
  - returns one of collided objects of *target*, if no objects are collided, return null(0)
- The size of collision is half size of the sprite. It can be changed by [Configurations](Configurations)
- Furture work: It will be possible to change the size of the collision depending on the object.

<a name="getkey"/>

## getkey(keyname)

- Check key states
- *keyname* is specified by string literal, currently only `"left"`, `"right"`, `"up"`, `"down"`,`"w"`,`"a"`,`"s"`,`"d"` and `"space"` are supported. 
- Returns 0 if the key is not pressed, 1 if the key is just pressed now, 2 if the key is pressed continuously.

## stickX(n,v)/stickY(n,v)

- returns X or Y direction of joystick with -v, 0, v
- n is joystick id. 1 or 2 is real joystick. 0 is arrow keys and 3 is WASD keys.

## die()

- Destroy the thread and erase sprite.
- You can also destroy other object *t* using `t.die()`

## loadPage(Class)

- destroy all objects and create an instance of the Class. This is mainly used for changing scenes.

## screenOut()

- Check whether this object is out of screen
- Retruns true(nonzero) or false(0)

## onUpdate 

- A callback when `update()` or `updateEx(n)` is called.

## map_set(column, row, p)
- Set MapChip(BG) at `column`,`row`, with character code `p`, 
 - See [Map Chip Patterns](Map-Chip(BG)-Patterns) to change graphics of BG.
## map_get(column, row)
- Get character code of MapChip(BG) at `column`,`row`
## map_setAt(x,y,p)
- Set MapChip(BG) at specified sprite corrdinates(`x`, `y`), with character code `p`
## map_getAt(x,y)
- Get character code of MapChip(BG) at specified sprite corrdinates(`x`, `y`)
## map_line(column, row, str, len);
- Set sequence of MapChip(BG)s from (`column`, `row`) on the BG. 
- The sequence is specifed by `str` (Set with `chars` in [Configurations](Configurations) ). 
- The length of sequence is specified `len`
## div(x,y)
- Returns x/y as integer, if the program is running in MSX, same as x/y. 
- Since in preview mode x/y may be float. It is recommended to use this to keep compatibility between preview mode and MSX
## rnd(n)
- returns integer random number between 0 to n-1
## abs(n)
- returns absolute value of n
## clamp(x,min,max)
- returns x if min<=x<=max, otherwise returns either min or max which is the nearest to x.

## print(values.... )
- print string or number specified in argument list. Each *value* can be either string literal or expression.
## printf(format, values.... )
- print values with specified format
- *format* should be a string literal.
- Currenty only %d, %s and %x are supported.
## locate(x,y)
- set cursor position of print  

## sound_vol(ch, vol)
- set PSG sound volume ch=0,1,2 vol=0...15
## sound_scale(ch, scale)
- set PSG sound frequency with musical scale ch=0,1,2 scale=0...95(0=o1c ... 95=o8b)
## sound_playBGM(sound_data)
- plays BGM
- See [sound_data](sound_data) for details
## sound_playSE(sound_data)
- plays SE
- See [sound_data](sound_data) for details

## peek(ad)
- get byte value of address *ad*
- In preview mode, the valid addresses are limited to addresses of strings(See `chars` of [Configurations](Configurations)  ). This limitation is same in `peekw` `poke`

## peekw(ad)
- get word value of address *ad*

## poke(ad,v)
- set byte value *v* of address *ad*

# List of built-in global variables

- `$frameCount` indicates elapsed time by frame since program startup.
- `$screenWidth` `$screenHeight` indicates screen width and height, that cannot be rewriteen.

# Method available only in MSX
The following methods cannot be used in preview mode.

- asm_inline(code): insert assemble code. The return value is the value of HL register after executing *code*.
  - Address of global variable for $`name` is labelled as gbl_`name`. You can access these variables in the assemble code.

