## ImageIO

> `/System/Library/Frameworks/ImageIO.framework/Versions/A/ImageIO`

```diff

-2661.101.6.0.0
-  __TEXT.__text: 0x2f4480
-  __TEXT.__auth_stubs: 0x48c0
+2661.101.7.0.0
+  __TEXT.__text: 0x2f4678
+  __TEXT.__auth_stubs: 0x48d0
   __TEXT.__objc_methlist: 0xb90
   __TEXT.__const: 0x14408
-  __TEXT.__gcc_except_tab: 0x1a198
-  __TEXT.__cstring: 0x4cf68
+  __TEXT.__gcc_except_tab: 0x1a1a4
+  __TEXT.__cstring: 0x4d002
   __TEXT.__oslogstring: 0x17
   __TEXT.__ustring: 0x30
-  __TEXT.__unwind_info: 0xaba0
+  __TEXT.__unwind_info: 0xaba8
   __TEXT.__eh_frame: 0x218
   __TEXT.__objc_classname: 0xdf
   __TEXT.__objc_methname: 0x288e

   __DATA_CONST.__objc_selrefs: 0xa10
   __DATA_CONST.__objc_superrefs: 0x38
   __DATA_CONST.__objc_arraydata: 0x20
-  __AUTH_CONST.__auth_got: 0x2478
+  __AUTH_CONST.__auth_got: 0x2480
   __AUTH_CONST.__const: 0x3c4c8
   __AUTH_CONST.__cfstring: 0xdde0
   __AUTH_CONST.__objc_const: 0xf28

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
   Functions: 9962
-  Symbols:   14670
-  CStrings:  9506
+  Symbols:   14671
+  CStrings:  9510
 
Symbols:
+ _IOSurfaceGetBytesPerElement
Functions:
~ __ZN12IIOImageRead23setCachedImageBlockDataEP11imageio_keyPvm : 520 -> 592
~ __ZN16IIOImageAnimator5startEv : 1432 -> 1464
~ ____ZN16IIOImageAnimator5startEv_block_invoke : 1228 -> 1248
~ __ZL26_copyImageBlockSetCallbackPvP15CGImageProvider6CGRect6CGSizePK14__CFDictionary : 644 -> 692
~ __ZN7GPSCopy13readInputFileEPK10__CFString : 296 -> 304
~ __ZN7GPSCopy11processDataEv : 996 -> 1044
~ __ZN13ATXReadPlugin10initializeEP13IIODictionary : 2072 -> 2204
~ __ZN15PSIR_FileWriter20ParseMemoryResourcesEPKvjb : 912 -> 920
~ __Z18ReadCompositeTimesP15CGImageMetadataP19IIOImageReadSessionPK10__CFStringS5_S5_P21CGImageMetadataTagKeyP9tag_entrymb : 808 -> 944
CStrings:
+ "*** ERROR: tag data [%zu + %u] extends past the end of the data [%zu]"
+ "*** bad ATX 'ASTC' data: %llu bytes at %llu, expected %llu bytes\n"
+ "+++ setCachedImageBlockData %s new key: %p:   data: %12p key: %s  (size=%ld) \n"
+ "adding"
+ "replacing with"
- "+++ setCachedImageBlockData adding new key: %p:   data: %12p key: %s  (size=%ld) \n"
```
