[Home](Home)

# Memory Map

- from 8000h : User Program
- from DA00h-th.count*256 to DA00h : Workarea for threads(=objects)
- from DA00h to DC00h : Stack Area
   - Stack area and size can be changed by setting values `sp.ini` and `stksize`in [Configurations](Configurations), It also changes workarea for threads.
- Sprite/BG Patterns are initialized only once on boot. The initialize routine is placed in different areas depending on export types:
   - When the program is export to MSXPen, the program is stored in disk. The Sprite/BG Patterns initializer are placed in the area which may be overlapped with Workarea for threads.
   - When the program is export to either 8bitworkshop or *.rom file, The Sprite/BG Patterns initializer is placed at 4000h-, ROM area.
- Sound data is also placed in different areas depending on export types:
   - When the program is export to MSXPen the data is included in User Program 
   - When the program is export to either 8bitworkshop or *.rom file, the data is placed at 4000h-, ROM area.