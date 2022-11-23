[sound_data](sound_data)

# List of MML

## Note on / Rest

- `cdefgab` scale
- `+#-` sharp/flat
- `r` rest

Example
~~~
1[cc+re-]
~~~

## channel

`1[ ]` means "play inside [ ] using channel 1". Channel Number is either 1,2 or 3.

Example
~~~
1[ceg]
2[egd]
~~~


~~~
1-3[ceg]; play ceg for channel 1,2 and 3
~~~

~~~
1,3[ceg]; play ceg for channel 1 and 3 
~~~


## Length [l]

To change length, add a number after each note.
~~~
1[ce8a]
~~~
The default length is 4 (stands for 1/4 note). 
Default length can be changed using `l`

~~~
1[l8ce4g+]; length of c,g+ is 1/8. e is 1/4.
~~~


`.` (Add half the original length)

~~~
1[l4c.e8.];  c is (1/4+1/8), e is (1/8+1/16)
~~~


## Octave change/shift [o,>,<]

number following `o` changes octave. The number is from 1 to 8.

~~~
1[o4cdeo5cdeo3cde]
~~~

The previous MLL can also be written using `>`(shift current octave up),`<`(down)

~~~
1[o4cde>cde<<cde]
~~~

##  Volume[v]

Number following `v` changes volume. The number is 0 to 15.


## Tempo[t]

Number following `t` changes the tempo. The number is 32 to 1023.
Only one tempo can be specified for all channels.
~~~
1[t120cdt150efg]
2[gfedc]; also changes tempo of channel 2
~~~


## Repeat [()]

~~~
1[(cde)4];repeat cde 4 times
~~~

~~~
1[((cd)2ef)4];nested
~~~

## Label and jumps [@label,@jump] 

Number following `@label` defines label. Number is a label number.
Number following `@jump` jumps to label corresponding to the number

~~~
1[fga]
1[@label1]
1[cde]; repeat this infinitely
1[@jump1]
~~~






# List of unimplemeted
## Tie/slur [&] 
## Length add [^]
## Envelop select  [pa]

## Comment [;] [/* .... */]

~~~
1[l4cdef]     ;Vocal
2[o3l8(cege)2]  ;Base
/*
This is comment
*/
~~~

