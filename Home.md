# How to create/edit program

- Open [Preview Page](https://run.tonyu.jp/?hoge_ship/reTrONew) (press Ctrl to open new tab)
- Press "Edit Page" at the bottom
   - if you have already Edited once, confirmation dialog is shown.
- The editor page(https://edit.tonyu.jp/) will be opened: 
 
<img width="494" alt="2022-08-16_15h25_30" src="https://user-images.githubusercontent.com/702891/184812003-1fb7ab40-ca45-4d67-ad76-a9d7678b5fb1.png">

- Select files you want to edit from filelist at left
   - The folders(ends with /) is system files, leave it. (If you mistakenly selected, return to top by select [Up]) 
- Select Menu "Run" and select starting class. Then, the program runs in "Preview mode".
   - Preview mode is executed by Tonyu2(Run program in Javascript, NOT in MSX)
- While running in preview mode, press the button "to MSXPen" or "to 8bitworkshop" to generate the assembler code (will assembled by [z80asm](https://github.com/hoge1e3/trs80)). The assembler source code is automatically copied to clipboard.
- The assemble code can be run follwing sites:
   - [MSXPen](https://msxpen.com/codes/-N8klu22ZKY0trVaYX66): Paste the assembler code at the 'Asm' tab.
   - [8bitworkshop](https://8bitworkshop.com/v3.10.0/?platform=msx): Paste the assembler code at the editor.
- Press the button "Download ROM" to generate *.rom file, available on various MSX emulators. (MSX1 with 32KB+ RAM or later, original BASIC ROM or [cbios](https://cbios.sourceforge.net/) ROM)
- You can also [share your program with source code](export)

## Programming Guide

- Language 'Tonyu2' is Alt-JS. Almost grammer is similar to JavaScript
- There are some difference from JS
   - A file represents a 'class' in which 'main' method is written as top level statements.
   - Variables declared in 'main' methods are 'fields'
      - field declaration can be omitted
   - A `function` declaration is defined as a method
      - variables declared inside function using 'var' is local variables
      - You can use `\` instead of `function`
   - Variable starts with `$` is a global variable. It is shared between all classes.
- Supports pseud-parallel processing
   - Each object has its own 'thread'.
   - Objects are created using `new Class{field: value, .... };`.
      - The max number of objects is changed by [Configurations](Configurations).
   - When a object is created, the thread is attached and it run main methods automatically
   - When `update();` method is called, the thread yields processing to other threads
   - When main methods are finished, Object stops their processing but Object is still alive.
   - Object is destoryed when `die();` method is called
- Automatic sprite rendering
   - When a object is created, it is shown as a 'sprite' to the gamescreen.
   - In, reTrO-New, the following fields(integers) are reserved to represend sprite attributes
      - `x`: Horizontal Position, 0 for left side, 512 the right side, the range can change by [Configurations](Configurations) 
      - `y`: Vertical Position, 0 for the top, 384 for the bottom, the range can change by [Configurations](Configurations) 
      - `p`: The number represents [Sprite patterns](SpritePatterns)
      - `c`: The number represents sprite color, corresponding to MSX1 Color Code(0-15)
- Variables and types
   - Basically, all types of values should be 16-bit signed integer(int16).
   - The object references are also represented as int16, which refer the address of [Objects](memmap)
   - The program running in preview mode can handle any types which JavaScript can handle, But it should NOT use any variables other than integer and object reference.
      - You cannot use floating point numbers, or integer values that exceeds -0x8000 to 0x7fff. 
      - Object reference is limited to refer objects which is instantiated from classes defined in the user program. For example, JavaScript arrays or plain objects cannot not be referred.
      - You cannot write string literals except specific methods (for example, [print](api#print) can display strings and [getkey](api#getkeykeyname) method can specify key name by string literal)
   - Arrays should be set up in [Configurations](Configurations). The array literal cannot be used.
   - As a future work, library for float values, strings will be prepared. But the usage will be different from that of JavaScript.
- See also [List of methods](api) and [Optimization Tips](opt)
