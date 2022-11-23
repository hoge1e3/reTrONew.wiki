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





List of unimplemeted
## Tie/slur [&] 
## Length add [^]
## Envelop select  [pa]

※現実装では次の制限があります．

- @labelの後に対応する@jumpを書いてください（後ろから前へのジャンプのみ対応）．
- チャンネルごとに独立したジャンプはできません

<!-- @jumpに対応するラベルがない場合、曲の最初に飛びます -->

## マクロ機能 [ $xx$ ]

~~~
$x$[cde]
~~~

は、マクロ変数xに cde を代入します
マクロ変数は、アルファベットの列を$で囲んだものです

~~~
1[ o4 $x$ o5 $x$ ]
~~~

のようにすると、$x$は全てcdeに置き換わり

~~~
1[ o4 cde o5 cde ]
~~~

と同じ音が演奏されます

~~~
$b$[v15ps5]
$a$[$b$cde]
1[$a$]
~~~

のようにマクロ定義の中にマクロが使用できます（最大１５階層ネスト可）

## 待機 [']

`'`は、指定したチャンネルを待機状態にします。
待機状態から演奏を再開するのは、全てのチャンネルが
「待機状態になる、または演奏が終了する」までです。

~~~
1[l4 cde'  fga]
2[l4 fgab' cde]
~~~

この例では、チャンネル１が`cde`を演奏後、待機します。そのとき
チャンネル２はまだ`b`を演奏していないので、それを演奏したあと
待機状態になります。このとき1と2両方が待機状態になったので
演奏が再開され、`fga`,`cde`が同時に演奏されます。

## タイトル[@com] （未実装）

@comの後に文字列("で囲む)を書くと、エディタのタイトルバーにその文字列
を表示します

1[@com"Sample Music"]

## 注釈 [;]

;をつけた場所から行の終わりまで注釈とみなされます

~~~
1[l4cdef]     ;ヴォーカル
2[o3l8(cege)2]  ;ベース
~~~


## 注釈2 [/* .. */]

C言語ライクな注釈が使えます。`/*` から行に関係なく
`*/`までが注釈になります

~~~
/*
2[edc]  この2行は演奏されません
1[cde]    
*/
~~~
