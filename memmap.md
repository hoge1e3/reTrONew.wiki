# Memory Map

- 8000h -       :  User Program
- DC00h - th.count*256 : DC00h Workarea for threads(=objects)
- DA00h - DC00h : Stack Area
   - Stack area and size can be changed by setting values `sp.ini` and `stksize`in [Configurations](Configurations), It also changes workarea for threads.
