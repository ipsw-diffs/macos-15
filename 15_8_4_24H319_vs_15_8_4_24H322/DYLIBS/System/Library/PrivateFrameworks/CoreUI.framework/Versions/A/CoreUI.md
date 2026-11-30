## CoreUI

> `/System/Library/PrivateFrameworks/CoreUI.framework/Versions/A/CoreUI`

```diff

-918.9.1.0.0
-  __TEXT.__text: 0xe7508
+918.9.2.0.0
+  __TEXT.__text: 0xe7738
   __TEXT.__auth_stubs: 0x2b50
   __TEXT.__objc_methlist: 0x9b18
   __TEXT.__const: 0x8c88
-  __TEXT.__cstring: 0x2a420
+  __TEXT.__cstring: 0x2a5c0
   __TEXT.__gcc_except_tab: 0x1864
   __TEXT.__oslogstring: 0x52
   __TEXT.__dlopen_cstrs: 0xac

   - /usr/lib/swift/libswiftsimd.dylib
   - /usr/lib/swift/libswiftsys_time.dylib
   - /usr/lib/swift/libswiftunistd.dylib
-  Functions: 5280
-  Symbols:   11807
-  CStrings:  10229
+  Functions: 5282
+  Symbols:   11810
+  CStrings:  10234
 
Symbols:
+ GCC_except_table104
+ GCC_except_table155
+ ___CSIBitmapIsInsideData
+ ___blockFormatForASTCBlockSize
- GCC_except_table100
Functions:
~ -[_CSIRenditionBlockData expandCSIBitmapData:fromSlice:makeReadOnly:] : 1636 -> 1640
~ ___csiCopyImageTextureDataWithOptions : 560 -> 572
~ _CUIExpandATECompressedDataIntoBuffer : 1196 -> 1112
+ ___blockFormatForASTCBlockSize
~ _CUIATECompressedDataFromBuffer : 1212 -> 1320
~ -[_CUIThemeTextureImageRendition _initWithCSIHeader:version:] : 792 -> 880
+ ___CSIBitmapIsInsideData
~ -[_CUIThemePixelRendition _initWithCSIHeader:version:] : 3308 -> 3388
~ ___csiTextureDataLockData : 68 -> 92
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
