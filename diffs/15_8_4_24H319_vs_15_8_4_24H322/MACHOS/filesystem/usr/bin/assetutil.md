## assetutil

> `/usr/bin/assetutil`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

-918.9.1.0.0
-  __TEXT.__text: 0xc9154
+918.9.2.0.0
+  __TEXT.__text: 0xc9394
   __TEXT.__auth_stubs: 0x2250
   __TEXT.__objc_stubs: 0x9720
   __TEXT.__objc_methlist: 0x5a58
   __TEXT.__const: 0x77cc8
   __TEXT.__gcc_except_tab: 0x638
-  __TEXT.__cstring: 0x13a5e
+  __TEXT.__cstring: 0x13bfe
   __TEXT.__objc_methname: 0xe87a
   __TEXT.__objc_classname: 0xd26
   __TEXT.__objc_methtype: 0x3b4e

   __TEXT.__swift5_builtin: 0x3c
   __TEXT.__swift5_proto: 0xc
   __TEXT.__swift5_types: 0x20
-  __TEXT.__unwind_info: 0x21b0
+  __TEXT.__unwind_info: 0x21b8
   __TEXT.__eh_frame: 0x38c
   __DATA_CONST.__auth_got: 0x1138
   __DATA_CONST.__got: 0x548

   - /usr/lib/swift/libswift_time.dylib
   - /usr/lib/swift/libswiftsys_time.dylib
   - /usr/lib/swift/libswiftunistd.dylib
-  Functions: 3220
+  Functions: 3222
   Symbols:   736
-  CStrings:  5117
+  CStrings:  5122
 
CStrings:
+ "CFDataRef CUIATECompressedDataFromBuffer(const u_int8_t *, int, uint32_t *, uint32_t *, uint32_t *, uint32_t *, uint32_t *, CFBooleanRef *, u_int32_t)"
+ "CoreUI: %s buffer (%u bytes) is too small for the ATE data header"
+ "CoreUI: %s declared sizes (compressed %u, uncompressed %u) do not fit in the buffer (%zu bytes)"
+ "CoreUI: %s embedded image width (%u) exceeds allocated buffer (%zu rowbytes)"
+ "CoreUI: CSI image index %u (offset %u) or its data is outside the rendition data: '%@'"
+ "CoreUI: CSI image index %u or its data is outside the rendition data: '%@'"
+ "_Bool CUIExpandATECompressedDataIntoBuffer(const u_int8_t *, _Bool, u_int8_t *, enum CSIPixelFormat, size_t, u_int32_t, u_int32_t)"
- "CFDataRef CUIATECompressedDataFromBuffer(const u_int8_t *, int, uint32_t *, uint32_t *, uint32_t *, uint32_t *, uint32_t *, CFBooleanRef *)"
- "_Bool CUIExpandATECompressedDataIntoBuffer(const u_int8_t *, _Bool, u_int8_t *, enum CSIPixelFormat, size_t, u_int32_t)"
```
