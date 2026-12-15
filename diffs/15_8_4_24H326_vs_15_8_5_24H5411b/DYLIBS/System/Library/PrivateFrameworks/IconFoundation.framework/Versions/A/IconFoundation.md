## IconFoundation

> `/System/Library/PrivateFrameworks/IconFoundation.framework/Versions/A/IconFoundation`

```diff

-657.12.0.0.0
-  __TEXT.__text: 0x34a3c
+657.13.0.0.0
+  __TEXT.__text: 0x34ed8
   __TEXT.__auth_stubs: 0xe70
-  __TEXT.__objc_methlist: 0x2d6c
+  __TEXT.__objc_methlist: 0x2da4
   __TEXT.__const: 0x7d0
   __TEXT.__cstring: 0x58aa
-  __TEXT.__oslogstring: 0x950
+  __TEXT.__oslogstring: 0x9dd
   __TEXT.__gcc_except_tab: 0x40
-  __TEXT.__unwind_info: 0xcd0
+  __TEXT.__unwind_info: 0xcd8
   __TEXT.__objc_classname: 0x540
-  __TEXT.__objc_methname: 0x60e2
+  __TEXT.__objc_methname: 0x621a
   __TEXT.__objc_methtype: 0x1599
-  __TEXT.__objc_stubs: 0x4500
+  __TEXT.__objc_stubs: 0x45c0
   __DATA_CONST.__got: 0x390
   __DATA_CONST.__const: 0xa90
   __DATA_CONST.__objc_classlist: 0x180
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1ca8
+  __DATA_CONST.__objc_selrefs: 0x1ce8
   __DATA_CONST.__objc_superrefs: 0x108
   __DATA_CONST.__objc_arraydata: 0x18
   __AUTH_CONST.__auth_got: 0x748
   __AUTH_CONST.__const: 0x8f8
   __AUTH_CONST.__cfstring: 0x19e0
-  __AUTH_CONST.__objc_const: 0x4830
+  __AUTH_CONST.__objc_const: 0x4860
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH.__objc_data: 0xf00
-  __DATA.__objc_ivar: 0x304
+  __DATA.__objc_ivar: 0x308
   __DATA.__data: 0x2e8
   __DATA.__bss: 0x16f0
   __DATA.__common: 0x8

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1343
-  Symbols:   2835
-  CStrings:  2336
+  Functions: 1347
+  Symbols:   2847
+  CStrings:  2346
 
Symbols:
+ +[IFBundle containedBundleWithURL:]
+ -[IFBundle initWithURL:restrictingResourcesToBundle:]
+ -[IFBundle restrictsResourcesToBundle]
+ -[IFBundle setRestrictsResourcesToBundle:]
+ -[NSURL(IconFoundationAdditions) _IF_isContainedInDirectory:]
+ _OBJC_IVAR_$_IFBundle._restrictsResourcesToBundle
+ _objc_msgSend$URLByResolvingSymlinksInPath
+ _objc_msgSend$_IF_isContainedInDirectory:
+ _objc_msgSend$arrayWithCapacity:
+ _objc_msgSend$getRelationship:ofDirectoryAtURL:toItemAtURL:error:
+ _objc_msgSend$initWithURL:restrictingResourcesToBundle:
+ _objc_msgSend$restrictsResourcesToBundle
Functions:
+ +[IFBundle containedBundleWithURL:]
+ -[IFBundle initWithURL:restrictingResourcesToBundle:]
~ -[IFBundle URLForResource:withExtension:subdirectory:] : 60 -> 240
~ -[IFBundle URLsForResourcesWithExtension:subdirectory:] : 56 -> 488
+ -[IFBundle restrictsResourcesToBundle]
+ -[IFBundle setBundle:]
~ +[IFImage createCGImageWithIFImageData:] : 352 -> 612
+ -[NSURL(IconFoundationAdditions) _IF_isContainedInDirectory:]
- +[IFImage createCGImageWithIFImageData:].cold.1
CStrings:
+ "Failed to create cgImage from bitmap data. Data size: %lu, header size: %zu, expected bitmap size: %u, expected layer size: %u, store version: %u (expected %u), pixel size: %.0fx%.0f"
+ "TB,V_restrictsResourcesToBundle"
+ "URLByResolvingSymlinksInPath"
+ "_IF_isContainedInDirectory:"
+ "_restrictsResourcesToBundle"
+ "arrayWithCapacity:"
+ "containedBundleWithURL:"
+ "getRelationship:ofDirectoryAtURL:toItemAtURL:error:"
+ "initWithURL:restrictingResourcesToBundle:"
+ "restrictsResourcesToBundle"
+ "setRestrictsResourcesToBundle:"
- "Failed to create cgImage from bitmap data"
```
