## newfs_udf

> `/System/Library/Filesystems/udf.fs/Contents/Resources/newfs_udf`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-319.0.0.703.8
-  __TEXT.__text: 0x1260c
+319.0.0.704.7
+  __TEXT.__text: 0x12674
   __TEXT.__auth_stubs: 0x5d0
   __TEXT.__init_offsets: 0x4
   __TEXT.__const: 0x658
-  __TEXT.__gcc_except_tab: 0x37c
-  __TEXT.__cstring: 0x3aa3
+  __TEXT.__gcc_except_tab: 0x380
+  __TEXT.__cstring: 0x3b48
   __TEXT.__unwind_info: 0x530
   __DATA_CONST.__auth_got: 0x2f0
   __DATA_CONST.__got: 0x78

   - /usr/lib/libutil.dylib
   Functions: 337
   Symbols:   116
-  CStrings:  337
+  CStrings:  340
 
Functions:
~ sub_100002c7c : 936 -> 964
~ sub_10000b4f8 -> sub_10000b514 : 108 -> 176
~ sub_10000cdb8 -> sub_10000ce18 : 136 -> 140
~ sub_10000d460 -> sub_10000d4c4 : 812 -> 816
CStrings:
+ "The VAT entries start at a misaligned offset %hu"
+ "UDFCalcTagCkSum: CRC length %u exceeds buffer of %u bytes"
+ "UDFCalcTagCkSum: buffer of %u bytes is smaller than a tag"
```
