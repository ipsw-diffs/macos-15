## mount_udf

> `/System/Library/Filesystems/udf.fs/Contents/Resources/mount_udf`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-319.0.0.704.7
-  __TEXT.__text: 0xa1b8
+319.0.0.703.8
+  __TEXT.__text: 0xa150
   __TEXT.__auth_stubs: 0x3d0
-  __TEXT.__cstring: 0x1298
-  __TEXT.__gcc_except_tab: 0x304
+  __TEXT.__cstring: 0x11f3
+  __TEXT.__gcc_except_tab: 0x300
   __TEXT.__const: 0x564
   __TEXT.__unwind_info: 0x3c8
   __DATA_CONST.__auth_got: 0x1f0

   - /usr/lib/libutil.dylib
   Functions: 246
   Symbols:   78
-  CStrings:  159
+  CStrings:  156
 
Functions:
~ sub_100002d18 : 176 -> 108
~ sub_10000461c -> sub_1000045d8 : 140 -> 136
~ sub_100004cc8 -> sub_100004c80 : 816 -> 812
~ sub_100009628 -> sub_1000095dc : 964 -> 936
CStrings:
- "The VAT entries start at a misaligned offset %hu"
- "UDFCalcTagCkSum: CRC length %u exceeds buffer of %u bytes"
- "UDFCalcTagCkSum: buffer of %u bytes is smaller than a tag"
```
