# Bokeh effect for FLTK
* This little example made for all images to getting bokeh blurred effect as like in real world.

# Performance improves
* Testing environments
    - CPU : Intel Core i7-7700 @ 3.6GHz
    - GCC : MSYS2 gcc 8.2.0 target : x86_64-w64-mingw32
## version 0.1.5.28
* Using basic routines for OpenMP.
```
❯ bin/bokehtest.exe testimgs/dirty_night.jpg testimgs/omask.png
bokehtest.exe : libbokeh testing program with FLTK-1.3.4-2-ts, ver 0.1.5.28
(C)Copyrighted ~2018 Raphael Kim

- Loading images : testimgs/dirty_night.jpg -> JPEG | 1243x932x3 bytes
- Loading images : testimgs/omask.png -> PNG | 32x32x3 bytes
- Converting common images ... Ok.
- Processing bokeh effect ... done ( 1 ) in 16172 ms.
- Writing : testimgs/dirty_night_bokeh.png ... Done.
```
## version 0.1.7.31
* Using OpenMP tasking and shared with improved scheduling.
```
❯ bin/bokehtest.exe testimgs/dirty_night.jpg testimgs/omask.png
bokehtest.exe : libbokeh testing program with FLTK-1.3.4-2-ts, ver 0.1.7.31
(C)Copyrighted ~2018 Raphael Kim

- Loading images : testimgs/dirty_night.jpg -> JPEG | 1243x932x3 bytes
- Loading images : testimgs/omask.png -> PNG | 32x32x3 bytes
- Converting common images ... Ok.
- Processing bokeh effect ... done ( 1 ) in 8659 ms.
- Writing : testimgs/dirty_night_bokeh.png ... Done.
```
