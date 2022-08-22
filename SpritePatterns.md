
# Sprite Patterns 

## To select sprite pattern 
- Open 'Window' -> 'Image List' menu
- 'Image List' dialog will shown
- Click the first image (named `$pat_spr` on 'Image List' dialog)
- Select the chip you what to use.
- Copy the value such as `$pat_spr+1` shown in 'Chip No '
- In your program, set the value p, for example:  
  - `new Player{x:100,y:100, p:$pat_spr+1};`
  - `p=$pat_spr+1;`
  - (In current version this is recommended to omit `$pat_spr+` , for example `p=1;`)

<img width="616" alt="image" src="https://user-images.githubusercontent.com/702891/185019986-21a8b8ad-8830-4fbb-a9d0-d76d7ae0132a.png">

## To use your original sprite pattern

- Create a png file named spr.png, 256x64 with alpha channels
- The dots of a sprite are represented by the value of alpha channels. Color(R,G,B) does not matter.
- If old '$pat_spr' image is remains, delete from 'Image List' dialog.
- Drag and drop the png file to the 'Image List' dialog.
- In current version, the name below the image on 'Image List' dialog should be `$pat_spr` and put it to the first of the list, (order can be changed by ← or →　button)

## Sample png file

![spr](https://user-images.githubusercontent.com/702891/185021142-c894e681-1155-40b4-9bd4-d7ed795a7e6a.png)
 