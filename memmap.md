# Memory Map

- 8000h -       :  User Program
- DC00h - th.count*256 : Workarea for threads(=objects)
- DA00h - DC00h : Stack Area
   - Stack area and size can be changed by setting values `sp.ini` and `stksize`in [Configurations](Configurations), It also changes workarea for threads.

For debugging purpose, current version shows initial value of SP and end address of user program on boot.

<img width="389" alt="image" src="https://user-images.githubusercontent.com/702891/185017575-741f9d02-83f7-4282-a798-4f2a1d7df278.png">
