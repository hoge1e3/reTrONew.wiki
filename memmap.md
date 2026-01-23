[Home](Home)

# Memory Map

reTrO-New System and User program is provided with 32KB ROM(4000h-0BFFFh) and requires 32KB RAM(8000h-0FFFFh)
- from 4000h : reTrO-New System Program, Sprite/BG Patterms, Sound data. 
   - These program/data can be run in ROM. In MSXPen(has 64KB RAM), these are loaded to RAM from disk.
- from 8000h : Some part of reTrO-New System Program follwed by User Program.
   - These programs should be run in RAM since they contain self-rewriting codes.
   - In 8bitworkshop or *.rom file, This part is initially stored in ROM and copied to the RAM in same address on boot.
- from DA00h-th.count*256 to DA00h : Workarea for threads(=objects)
   - Each thread(=object) uses 256 bytes, aligned from xx00h to xxFFh
   - The last 4 bytes(xxFCh-xxFFh) is the code `31 sp_l sp_h C9`(Restore SP of the thread and RET) which is called when thread starts. When the thread is deactivated(died) xxFCh is set to `C9` instead of `31`.
   - The area -xxFBh contains field values of this object.
   - The area under field values is stack area for this thread.
- from DA00h to DC00h : Stack Area for main thread.
   - Stack area and size can be changed by setting values `sp.ini` and `stksize`in [Configurations](Configurations), It also changes workarea for threads.
