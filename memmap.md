[Home](Home)

# Memory Map

- from 8000h : User Program
- from DA00h-th.count*256 to DA00h : Workarea for threads(=objects)
- from DA00h to DC00h : Stack Area
   - Stack area and size can be changed by setting values `sp.ini` and `stksize`in [Configurations](Configurations), It also changes workarea for threads.

For debugging purpose, current version shows initial value of SP and end address of user program on boot.
- The actual end address of the user program is larger than this, but since the program stored after that is executed only once at startup (currently, initialization of the [sprite pattern](SpritePatterns)), it may overlap with the work area.

<img width="389" alt="image" src="https://user-images.githubusercontent.com/702891/185017575-741f9d02-83f7-4282-a798-4f2a1d7df278.png">
