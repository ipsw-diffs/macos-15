## mapfile.so

> `/usr/lib/zsh/5.9/zsh/mapfile.so`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA.__data`

```diff

 108.0.0.701.1
-  __TEXT.__text: 0x4dc
-  __TEXT.__auth_stubs: 0x190
-  __TEXT.__cstring: 0x20
+  __TEXT.__text: 0x3d8
+  __TEXT.__auth_stubs: 0x130
+  __TEXT.__cstring: 0xd
   __TEXT.__unwind_info: 0x78
-  __DATA_CONST.__auth_got: 0xc8
+  __DATA_CONST.__auth_got: 0x98
   __DATA_CONST.__const: 0x30
   __DATA.__data: 0x78
   - /usr/lib/libSystem.B.dylib

   - /usr/lib/libncurses.5.4.dylib
   - /usr/lib/libpcre.0.dylib
   Functions: 11
-  Symbols:   35
+  Symbols:   29
   CStrings:  3
 
Symbols:
+ _fclose
+ _fopen
+ _putc
+ _readoutput
- ___error
- _close
- _fstat
- _ftruncate
- _memcpy
- _metafy
- _mmap
- _msync
- _munmap
- _zwarn
Functions:
~ sub_5e4 : 336 -> 228
~ sub_8c0 -> sub_854 : 316 -> 164
CStrings:
+ "w"
- "ftruncate failed: %e"
```
