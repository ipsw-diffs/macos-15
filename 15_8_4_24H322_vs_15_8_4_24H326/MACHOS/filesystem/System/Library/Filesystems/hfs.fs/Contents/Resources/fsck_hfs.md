## fsck_hfs

> `/System/Library/Filesystems/hfs.fs/Contents/Resources/fsck_hfs`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

 683.120.3.707.7
-  __TEXT.__text: 0x2ffdc
+  __TEXT.__text: 0x30020
   __TEXT.__auth_stubs: 0x780
   __TEXT.__const: 0x112c
-  __TEXT.__cstring: 0x6fac
+  __TEXT.__cstring: 0x6ff9
   __TEXT.__unwind_info: 0x508
   __DATA_CONST.__auth_got: 0x3c0
   __DATA_CONST.__got: 0x50

   - /usr/lib/libSystem.B.dylib
   Functions: 470
   Symbols:   135
-  CStrings:  792
+  CStrings:  793
 
Functions:
~ sub_10000bfd0 : 1048 -> 1116
CStrings:
+ "\tfirst link EA attrData has an invalid attribute size of %u for dirinode=%u\n"
```
