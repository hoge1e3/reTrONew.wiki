To change configuration Open `Config` class 

<img width="416" alt="2022-08-17_10h12_44" src="https://user-images.githubusercontent.com/702891/185012966-60283135-aac3-44a5-a4d3-f462d8f9d296.png">

- `spr.scale` : sets the ratio of the coordinates represented by the field `x` and `y` to the actual MSX sprite corrdinates.
   - The horizontal position(`x`) on right side of screen will be `256 << spr.scale`
   - The vertical position(`y`) at bottom of screen will be `192 << spr.scale`
- `th.count` : limits the max number of threads(=objects)
   - The value must not exceed 32, the number of sprites that MSX can display.  
   - Larger values increase memory usage for threads(=objects) and reduce the space available for user programs. See [Memory maps](memmap) for details.
- `obj.limits` : optional. limits the max number of objects by classes.
   - This is plain JS object with the key is the class name, and the value is the max number of object for the class.
   - In addition to limiting the maximum number of objects, it also fixes the memory area for storing objects of a given class. 
      - This allows for more efficient collision detection, used in [crashTo](api#crashTotarget)
      - However, since the fixed memory area cannot be allocated to objects other than those of the specified class, memory usage efficiency may be reduced. 
          - For example, if 10 areas are reserved for player bullets and 10 for enemy bullets, these areas cannot be used for objects of other classes, even if the total number of player and enemy bullets is less than 20.
- `crashTo.size` : sets the size of collision. used in [crashTo](api#crashTotarget)
   - Default values is `8 << spr.scale `
   - Two objects `a` and `b` are collided if `|a.x-b.x| <= crashTo.size && |a.y-b.y| <= crashTo.size `
- `intArrays` : optional. Allocates global static int16 arrays. Length cannot be changed.
  - The value shoule be a plain JS object 
     - the key is the global variable name(begins with `$`)
     - The value is either single number which indicate size of array or array literal with initialized values.
     - A declared global variable treats as a constant which cannot be re-assigned. (But of cource, each element referred by the variable can be re-assigned)
  - example:
     - If configure as `"intArrays": {  "$colors": [9,7,3,11]  }`, You can read/write like `c=$colors[0];` or `$color[i]=15;` in your program, if the index is negative or bigger than 3, the result is undefined. You cannot re-assign like `$colors=$other_colors;`.
- `consts` : optional. Defines constants with int16 value. The variable of constants cannot be re-assigned but it makes the program a little bit faster and saves memory space.
  - The value shoule be a plain JS object 
     - The key is the name of constant(should begin with `$`)
     - The value is the number which is assigned to the constant.
- `chars` : optional. Defines strings, null-terminated char array(char*) or array of them(char**). ReTrO-new does not support normal JavaScript strings. All strings should be defined in this section even in preview mode. (String literals can be used in some parts of [Built-in functions ](api). )
  - The value shoule be a plain JS object 
     - The key is the name of global variable(should begin with `$`) 
     - The value is either the string or array of strings 
     - If the value is a string, the variable specified by the key points the address of first character of the string.
     - If the value is an array of strings, the variable points the array. Each element of the array points the each address of first character of the string.