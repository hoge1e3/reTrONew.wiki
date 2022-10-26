[Home](Home)

# Memory Map

- from 8000h : User Program
- from DA00h-th.count*256 to DA00h : Workarea for threads(=objects)
- from DA00h to DC00h : Stack Area
   - Stack area and size can be changed by setting values `sp.ini` and `stksize`in [Configurations](Configurations), It also changes workarea for threads.

