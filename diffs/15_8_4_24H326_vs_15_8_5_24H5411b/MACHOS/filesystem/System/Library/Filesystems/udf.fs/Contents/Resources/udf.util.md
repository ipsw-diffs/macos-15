## udf.util

> `/System/Library/Filesystems/udf.fs/Contents/Resources/udf.util`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-319.0.0.703.8
-  __TEXT.__text: 0xa278
+319.0.0.704.7
+  __TEXT.__text: 0xa2e0
   __TEXT.__auth_stubs: 0x380
-  __TEXT.__cstring: 0x1107
-  __TEXT.__gcc_except_tab: 0x324
+  __TEXT.__cstring: 0x11ac
+  __TEXT.__gcc_except_tab: 0x328
   __TEXT.__const: 0x564
   __TEXT.__unwind_info: 0x3d0
   __DATA_CONST.__auth_got: 0x1c8

   - /usr/lib/libc++.1.dylib
   Functions: 242
   Symbols:   70
-  CStrings:  143
+  CStrings:  146
 
Functions:
~ sub_100002f0c : 108 -> 176
~ sub_1000047cc -> sub_100004810 : 136 -> 140
~ sub_100004e74 -> sub_100004ebc : 812 -> 816
~ sub_1000097d0 -> sub_10000981c : 936 -> 964
CStrings:
+ "The VAT entries start at a misaligned offset %hu"
+ "UDFCalcTagCkSum: CRC length %u exceeds buffer of %u bytes"
+ "UDFCalcTagCkSum: buffer of %u bytes is smaller than a tag"
```
