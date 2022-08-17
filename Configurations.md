# Configurations

Open `MBoot` class located in `asm/` folder 
<img width="416" alt="2022-08-17_10h12_44" src="https://user-images.githubusercontent.com/702891/185012966-60283135-aac3-44a5-a4d3-f462d8f9d296.png">

- `spr.scale` : changes the ratio of the coordinates represented by the field `x` and `y` to the actual MSX sprite corrdinates.
   - The horizontal position(`x`) on right side of screen will be `256*(2^spr.scale)`
   - The vertical position(`y`) at bottom of screen will be `192*(2^spr.scale)`
- `th.count` : changes the max number of threads(=objects)
   - The value must be less or equal than 32. 
   - Larger values increase memory usage for threads(=objects) and reduce the space available for user programs.