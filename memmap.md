[Home](Home)

# Memory Map

reTrO-New System requires 32KB RAM from 8000h
- from 4000h : reTrO-New System Program, Sprite/BG Patterms, Sound data. 
   - These program/data can be stored in ROM. In MSXPen, these are loaded to RAM from disk.
- from 8000h : Some part of reTrO-New System Program follwed by User Program.
   - In 8bitworkshop or *.rom file, This part is initially stored in ROM and copied to the RAM in same address on boot.
- from DA00h-th.count*256 to DA00h : Workarea for threads(=objects)
- from DA00h to DC00h : Stack Area
   - Stack area and size can be changed by setting values `sp.ini` and `stksize`in [Configurations](Configurations), It also changes workarea for threads.
