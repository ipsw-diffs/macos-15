## tcsh

> `/bin/tcsh`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__const`
- `__DATA.__data`

```diff

 75.0.0.0.0
-  __TEXT.__text: 0x4d320
-  __TEXT.__auth_stubs: 0x980
-  __TEXT.__cstring: 0x4ad5
+  __TEXT.__text: 0x4d170
+  __TEXT.__auth_stubs: 0x940
+  __TEXT.__cstring: 0x4acf
   __TEXT.__const: 0x240
   __TEXT.__unwind_info: 0x9d0
-  __DATA_CONST.__auth_got: 0x4c0
+  __DATA_CONST.__auth_got: 0x4a0
   __DATA_CONST.__got: 0x20
   __DATA_CONST.__auth_ptr: 0x48
   __DATA_CONST.__const: 0xfc8
   __DATA.__data: 0x3026
-  __DATA.__bss: 0x1e60
+  __DATA.__bss: 0x1e48
   __DATA.__common: 0x136b8
   - /usr/lib/libSystem.B.dylib
-  - /usr/lib/libiconv.2.dylib
   - /usr/lib/libncurses.5.4.dylib
-  Functions: 834
-  Symbols:   1790
-  CStrings:  1130
+  Functions: 833
+  Symbols:   1782
+  CStrings:  1129
 
Symbols:
- _catgets_iconv
- _iconv
- _iconv_catgets
- _iconv_catgets.buf
- _iconv_catgets.buf_size
- _iconv_close
- _iconv_open
- _nl_langinfo
Functions:
~ _nlsclose : 176 -> 148
~ _nlsinit : 316 -> 252
- _iconv_catgets
CStrings:
- "UTF-8"
```
