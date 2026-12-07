## IPConfiguration

> `/System/Library/SystemConfiguration/IPConfiguration.bundle/Contents/MacOS/IPConfiguration`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__const`
- `__DATA.__data`

```diff

 494.140.4.701.1
-  __TEXT.__text: 0x5b444
-  __TEXT.__auth_stubs: 0x1080
+  __TEXT.__text: 0x5b6a8
+  __TEXT.__auth_stubs: 0x10a0
   __TEXT.__const: 0x2f0
-  __TEXT.__cstring: 0x3dc8
-  __TEXT.__oslogstring: 0x6503
+  __TEXT.__cstring: 0x3dca
+  __TEXT.__oslogstring: 0x6569
   __TEXT.__unwind_info: 0xb90
-  __DATA_CONST.__auth_got: 0x840
+  __DATA_CONST.__auth_got: 0x850
   __DATA_CONST.__got: 0x3c8
   __DATA_CONST.__auth_ptr: 0xf8
   __DATA_CONST.__const: 0x1d90
-  __DATA_CONST.__cfstring: 0x2960
+  __DATA_CONST.__cfstring: 0x2980
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA.__data: 0x110
   __DATA.__bss: 0x1f8

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1006
-  Symbols:   500
-  CStrings:  1688
+  Functions: 1007
+  Symbols:   502
+  CStrings:  1691
 
Symbols:
+ _CFStringCreateWithSubstring
+ _CFStringFind
CStrings:
+ "%s: ignoring PvD ID '%@' that isn't a valid hostname"
+ "."
+ "Ignoring PvD ID '%@' that isn't a valid hostname"
```
