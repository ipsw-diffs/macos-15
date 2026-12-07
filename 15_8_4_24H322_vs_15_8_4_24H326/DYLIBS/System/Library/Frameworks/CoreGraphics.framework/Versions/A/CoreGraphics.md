## CoreGraphics

> `/System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics`

```diff

-1889.101.2.0.0
-  __TEXT.__text: 0x4f1fe0
+1889.101.4.0.0
+  __TEXT.__text: 0x4f2118
   __TEXT.__stubs: 0x18
   __TEXT.__auth_stubs: 0x3c30
   __TEXT.__resolver_help: 0xd8
   __TEXT.__objc_methlist: 0x4490
   __TEXT.__const: 0x1ce3e0
-  __TEXT.__cstring: 0x43f5a
+  __TEXT.__cstring: 0x44058
   __TEXT.__dlopen_cstrs: 0x131
   __TEXT.__constg_swiftt: 0xf30
   __TEXT.__swift5_typeref: 0xd94

   - /usr/lib/swift/libswiftunistd.dylib
   Functions: 13001
   Symbols:   18861
-  CStrings:  13624
+  CStrings:  13630
 
Functions:
~ _convert_indexed : 5712 -> 5624
~ _CGPDFImageCreate : 1564 -> 1572
~ _create_mask : 484 -> 492
~ _create_smask : 816 -> 824
~ _CGPDFImageCreateInline : 1916 -> 1964
~ _get_pixel_ptr : 24 -> 16
~ _CGImageCreateCopyByApplyingSoftMask : 1176 -> 1432
~ _scan : 464 -> 480
~ _CGPDFShadingType6Init : 824 -> 888
CStrings:
+ "%s: vImageConvert_Planar1toPlanar8 failed"
+ "%s: vImagePermuteChannels_ARGB8888 failed"
+ "%s: vImageScale_Planar8 failed"
+ "CG-SEC-185803178: invalid function for type 6/7 shading (range dimension does not match color space)."
+ "Invalid image size"
+ "Invalid mask size"
```
