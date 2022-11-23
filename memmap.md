[Home](Home)

# Memory Map

- from 8000h : User Program
- from DA00h-th.count*256 to DA00h : Workarea for threads(=objects)
- from DA00h to DC00h : Stack Area
   - Stack area and size can be changed by setting values `sp.ini` and `stksize`in [Configurations](Configurations), It also changes workarea for threads.
- Assets (Sprite/BG Patterns and Sound Data) are initialized only once on boot. The initialize routines are placed in different areas depending on export types:
   - When the program is export to MSXPen, the program is stored in disk. The Assets initializer are placed at after User Program, which may be overlapped with Workarea for threads.
   - When the program is export to either 8bitworkshop or *.rom file, The Assets initializer are placed at 4000h-, ROM area.
