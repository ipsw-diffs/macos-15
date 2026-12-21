## zsh

> `/bin/zsh`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__const`
- `__DATA.__data`

```diff

 108.0.0.701.1
-  __TEXT.__text: 0x7761c
-  __TEXT.__auth_stubs: 0xb60
+  __TEXT.__text: 0x77a88
+  __TEXT.__auth_stubs: 0xb80
   __TEXT.__const: 0x4fa0
-  __TEXT.__cstring: 0x63ee
+  __TEXT.__cstring: 0x640e
   __TEXT.__unwind_info: 0xd00
-  __DATA_CONST.__auth_got: 0x5b0
+  __DATA_CONST.__auth_got: 0x5c0
   __DATA_CONST.__got: 0x48
   __DATA_CONST.__auth_ptr: 0x10
   __DATA_CONST.__const: 0xe70
   __DATA.__data: 0x57e8
   __DATA.__common: 0x188c
-  __DATA.__bss: 0x3509
+  __DATA.__bss: 0x3521
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libiconv.2.dylib
   - /usr/lib/libncurses.5.4.dylib
   - /usr/lib/libpcre.0.dylib
-  Functions: 1094
-  Symbols:   1250
-  CStrings:  1694
+  Functions: 1096
+  Symbols:   1252
+  CStrings:  1695
 
Symbols:
+ _mmap
+ _munmap
CStrings:
+ "fatal error: out of heap memory"
```
