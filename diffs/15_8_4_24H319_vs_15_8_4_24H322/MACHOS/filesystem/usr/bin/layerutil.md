## layerutil

> `/usr/bin/layerutil`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

-918.9.1.0.0
-  __TEXT.__text: 0x83f70
+918.9.2.0.0
+  __TEXT.__text: 0x841a0
   __TEXT.__auth_stubs: 0x2040
   __TEXT.__objc_stubs: 0xa220
   __TEXT.__objc_methlist: 0x6890
   __TEXT.__const: 0x28d8
   __TEXT.__objc_methname: 0xfe1b
-  __TEXT.__cstring: 0xefed
+  __TEXT.__cstring: 0xf18d
   __TEXT.__objc_classname: 0xea8
   __TEXT.__objc_methtype: 0x3ee0
   __TEXT.__gcc_except_tab: 0xda0

   __TEXT.__swift5_builtin: 0x3c
   __TEXT.__swift5_proto: 0xc
   __TEXT.__swift5_types: 0x20
-  __TEXT.__unwind_info: 0x2590
+  __TEXT.__unwind_info: 0x2598
   __DATA_CONST.__auth_got: 0x1038
   __DATA_CONST.__got: 0x5b8
   __DATA_CONST.__auth_ptr: 0x68

   - /usr/lib/swift/libswift_time.dylib
   - /usr/lib/swift/libswiftsys_time.dylib
   - /usr/lib/swift/libswiftunistd.dylib
-  Functions: 3562
+  Functions: 3564
   Symbols:   717
-  CStrings:  4727
+  CStrings:  4732
 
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
