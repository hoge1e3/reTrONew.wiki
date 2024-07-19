
# Map Chip (BG) Patterns 

## To select BG pattern 
- Open 'Window' -> 'Image List' menu
- 'Image List' dialog will shown
- Click the image named `$pat_font` on 'Image List' dialog
- Select the chip you what to use.
- Copy the value such as `$pat_font+1` shown in 'Chip No '
- In your program, set the argument to such as [map_set](map_set), for example:  
  - `map_set(10,10,$pat_font+1);`
  - `if (map_get(10,10)==$pat_spr+1) .... `
  - (In current version this is recommended to omit `$pat_font+` , for example `map_set(10, 10, 1);`)

<img width="631" alt="image" src="https://user-images.githubusercontent.com/702891/185858279-a15c7265-6903-48d9-8317-bedbfae2b0ad.png">

## To use your original BG pattern

- Create a png file named font.png, 
- Both width and height in pixels should be dividable by 8.
- The image will be separated to chips with 8x8 pixels. The number of chips shoud less than 256.
- You can use any color. But the actual color shown in MSX is limited to 15 colors pre-defined in MSX1 hardware
  - It is automatically convert into the nearest color in MSX1 color set.
  - It has also the limitations that there must not be 3 or more different colors in area separated by 8x1.  
- If old '$pat_font' image is remains, delete from 'Image List' dialog.
- Drag and drop the png file to the 'Image List' dialog.
- In current version, the name below the image on 'Image List' dialog should be `$pat_font` and put it at the next to `$pat_spr`, the [Sprite Patterns](SpritePatterns), (order can be changed by ← or →　button)

## Sample png file

![font](https://user-images.githubusercontent.com/702891/185859512-29b236c8-1ab0-4cc9-b0ff-c9d9294ff088.png)

 